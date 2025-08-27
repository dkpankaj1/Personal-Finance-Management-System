# User Interface Design - Personal Finance Management System

## 🎨 UI/UX Design Strategy

### Design Philosophy
- **Clarity First:** Clean, uncluttered interface focusing on essential financial data
- **Progressive Disclosure:** Show basic info first, detailed data on demand
- **Data-Driven Decisions:** Visual insights that guide financial choices
- **Mobile-First:** Responsive design optimized for smartphones and tablets
- **Accessibility:** WCAG 2.1 AA compliance for inclusive design

## 🏗️ Laravel Frontend Architecture Options

### Option 1: Laravel Blade + Alpine.js + Tailwind CSS
**Best for:** Rapid development, SEO optimization, traditional Laravel approach
```php
// resources/views/layouts/app.blade.php
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
    <script defer src="https://unpkg.com/alpinejs@3.x.x/dist/cdn.min.js"></script>
</head>
<body class="bg-gray-50">
    @include('components.navigation')
    
    <main class="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
        @yield('content')
    </main>
    
    @include('components.footer')
</body>
</html>
```

### Option 2: Laravel API + Vue.js 3 SPA
**Best for:** Rich interactions, real-time updates, mobile app preparation
```javascript
// resources/js/app.js
import { createApp } from 'vue'
import { createRouter, createWebHistory } from 'vue-router'
import Dashboard from './pages/Dashboard.vue'
import Expenses from './pages/Expenses.vue'

const router = createRouter({
    history: createWebHistory(),
    routes: [
        { path: '/', component: Dashboard },
        { path: '/expenses', component: Expenses },
        { path: '/income', component: () => import('./pages/Income.vue') },
        { path: '/assets', component: () => import('./pages/Assets.vue') },
        { path: '/goals', component: () => import('./pages/Goals.vue') },
    ]
})

createApp().use(router).mount('#app')
```

### Option 3: Laravel Inertia.js + Vue.js
**Best for:** Modern monolith approach, best of both worlds
```php
// app/Http/Controllers/DashboardController.php
use Inertia\Inertia;

class DashboardController extends Controller
{
    public function index()
    {
        return Inertia::render('Dashboard', [
            'netWorth' => $this->calculateNetWorth(),
            'monthlyIncome' => $this->getMonthlyIncome(),
            'monthlyExpenses' => $this->getMonthlyExpenses(),
            'goals' => $this->getActiveGoals(),
        ]);
    }
}
```

## 📱 Page Structure & Components

### 1. Dashboard Layout
```php
{{-- resources/views/dashboard/index.blade.php --}}
@extends('layouts.app')

@section('content')
<div class="space-y-6" x-data="dashboard()">
    {{-- Financial Overview Cards --}}
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        @include('components.metric-card', [
            'title' => 'Net Worth',
            'value' => $netWorth,
            'trend' => $netWorthTrend,
            'icon' => 'chart-line'
        ])
        
        @include('components.metric-card', [
            'title' => 'Monthly Income',
            'value' => $monthlyIncome,
            'trend' => $incomeTrend,
            'icon' => 'arrow-up'
        ])
        
        @include('components.metric-card', [
            'title' => 'Monthly Expenses',
            'value' => $monthlyExpenses,
            'trend' => $expenseTrend,
            'icon' => 'arrow-down'
        ])
        
        @include('components.metric-card', [
            'title' => 'Savings Rate',
            'value' => $savingsRate . '%',
            'trend' => $savingsTrend,
            'icon' => 'piggy-bank'
        ])
    </div>

    {{-- Charts Section --}}
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {{-- Net Worth Trend --}}
        <div class="bg-white rounded-lg shadow p-6">
            <h3 class="text-lg font-semibold mb-4">Net Worth Trend</h3>
            @include('components.charts.net-worth-chart')
        </div>

        {{-- Expense Breakdown --}}
        <div class="bg-white rounded-lg shadow p-6">
            <h3 class="text-lg font-semibold mb-4">Expense Breakdown</h3>
            @include('components.charts.expense-pie-chart')
        </div>
    </div>

    {{-- Quick Actions & Recent Transactions --}}
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        {{-- Quick Actions --}}
        <div class="bg-white rounded-lg shadow p-6">
            <h3 class="text-lg font-semibold mb-4">Quick Actions</h3>
            @include('components.quick-actions')
        </div>

        {{-- Recent Transactions --}}
        <div class="lg:col-span-2 bg-white rounded-lg shadow p-6">
            <h3 class="text-lg font-semibold mb-4">Recent Transactions</h3>
            @include('components.recent-transactions', ['transactions' => $recentTransactions])
        </div>
    </div>

    {{-- Goals Progress --}}
    <div class="bg-white rounded-lg shadow p-6">
        <h3 class="text-lg font-semibold mb-4">Goal Progress</h3>
        @include('components.goals-progress', ['goals' => $activeGoals])
    </div>
</div>
@endsection
```

### 2. Expense Management Interface
```php
{{-- resources/views/expenses/index.blade.php --}}
@extends('layouts.app')

@section('content')
<div x-data="expenseManager()" class="space-y-6">
    {{-- Header with Add Button --}}
    <div class="flex justify-between items-center">
        <h1 class="text-2xl font-bold text-gray-900">Expense Management</h1>
        <button @click="openAddModal" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">
            Add Expense
        </button>
    </div>

    {{-- Filters and Search --}}
    <div class="bg-white rounded-lg shadow p-6">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
            {{-- Search --}}
            <div>
                <label class="block text-sm font-medium text-gray-700">Search</label>
                <input type="text" x-model="search" placeholder="Search expenses..."
                       class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
            </div>

            {{-- Category Filter --}}
            <div>
                <label class="block text-sm font-medium text-gray-700">Category</label>
                <select x-model="selectedCategory" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                    <option value="">All Categories</option>
                    @foreach($categories as $category)
                        <option value="{{ $category->id }}">{{ $category->name }}</option>
                    @endforeach
                </select>
            </div>

            {{-- Date Range --}}
            <div>
                <label class="block text-sm font-medium text-gray-700">From Date</label>
                <input type="date" x-model="dateFrom" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
            </div>

            <div>
                <label class="block text-sm font-medium text-gray-700">To Date</label>
                <input type="date" x-model="dateTo" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
            </div>
        </div>
    </div>

    {{-- Expense Summary Cards --}}
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        @include('components.summary-card', [
            'title' => 'This Month',
            'amount' => $monthlyTotal,
            'comparison' => $monthlyComparison,
            'color' => 'blue'
        ])
        
        @include('components.summary-card', [
            'title' => 'This Year',
            'amount' => $yearlyTotal,
            'comparison' => $yearlyComparison,
            'color' => 'green'
        ])
        
        @include('components.summary-card', [
            'title' => 'Average Monthly',
            'amount' => $averageMonthly,
            'comparison' => $averageComparison,
            'color' => 'purple'
        ])
    </div>

    {{-- Expense List Table --}}
    <div class="bg-white rounded-lg shadow overflow-hidden">
        <div class="overflow-x-auto">
            <table class="min-w-full divide-y divide-gray-200">
                <thead class="bg-gray-50">
                    <tr>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                            Date
                        </th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                            Description
                        </th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                            Category
                        </th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                            Amount
                        </th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
                            Actions
                        </th>
                    </tr>
                </thead>
                <tbody class="bg-white divide-y divide-gray-200">
                    @foreach($expenses as $expense)
                    <tr class="hover:bg-gray-50">
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                            {{ $expense->expense_date->format('M j, Y') }}
                        </td>
                        <td class="px-6 py-4 text-sm text-gray-900">
                            <div>
                                <div class="font-medium">{{ $expense->description }}</div>
                                @if($expense->merchant)
                                    <div class="text-gray-500">{{ $expense->merchant }}</div>
                                @endif
                            </div>
                        </td>
                        <td class="px-6 py-4 whitespace-nowrap">
                            <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium"
                                  style="background-color: {{ $expense->category->color }}20; color: {{ $expense->category->color }}">
                                {{ $expense->category->name }}
                            </span>
                        </td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
                            ${{ number_format($expense->amount, 2) }}
                        </td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
                            <div class="flex space-x-2">
                                <button @click="editExpense({{ $expense->id }})" class="text-blue-600 hover:text-blue-900">
                                    Edit
                                </button>
                                <button @click="deleteExpense({{ $expense->id }})" class="text-red-600 hover:text-red-900">
                                    Delete
                                </button>
                            </div>
                        </td>
                    </tr>
                    @endforeach
                </tbody>
            </table>
        </div>
        
        {{-- Pagination --}}
        <div class="bg-white px-4 py-3 border-t border-gray-200 sm:px-6">
            {{ $expenses->links() }}
        </div>
    </div>

    {{-- Add/Edit Modal --}}
    @include('components.modals.expense-form-modal')
</div>

<script>
function expenseManager() {
    return {
        search: '',
        selectedCategory: '',
        dateFrom: '',
        dateTo: '',
        showModal: false,
        editingExpense: null,
        
        openAddModal() {
            this.editingExpense = null;
            this.showModal = true;
        },
        
        editExpense(id) {
            // Load expense data and open modal
            this.editingExpense = id;
            this.showModal = true;
        },
        
        deleteExpense(id) {
            if (confirm('Are you sure you want to delete this expense?')) {
                // Send delete request
                fetch(`/expenses/${id}`, {
                    method: 'DELETE',
                    headers: {
                        'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]').content
                    }
                }).then(() => location.reload());
            }
        }
    }
}
</script>
@endsection
```

### 3. Goal Tracking Interface
```php
{{-- resources/views/goals/index.blade.php --}}
@extends('layouts.app')

@section('content')
<div x-data="goalManager()" class="space-y-6">
    {{-- Header --}}
    <div class="flex justify-between items-center">
        <h1 class="text-2xl font-bold text-gray-900">Financial Goals</h1>
        <button @click="openAddModal" class="bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700">
            Add New Goal
        </button>
    </div>

    {{-- Goal Cards Grid --}}
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        @foreach($goals as $goal)
        <div class="bg-white rounded-lg shadow-md p-6 border-l-4" style="border-color: {{ $goal->priority_color }}">
            {{-- Goal Header --}}
            <div class="flex justify-between items-start mb-4">
                <div>
                    <h3 class="text-lg font-semibold text-gray-900">{{ $goal->name }}</h3>
                    <p class="text-sm text-gray-600">{{ $goal->type_label }}</p>
                </div>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium"
                      style="background-color: {{ $goal->status_color }}20; color: {{ $goal->status_color }}">
                    {{ $goal->status_label }}
                </span>
            </div>

            {{-- Progress Bar --}}
            <div class="mb-4">
                <div class="flex justify-between text-sm text-gray-600 mb-1">
                    <span>${{ number_format($goal->current_amount, 0) }}</span>
                    <span>${{ number_format($goal->target_amount, 0) }}</span>
                </div>
                <div class="w-full bg-gray-200 rounded-full h-2">
                    <div class="bg-green-600 h-2 rounded-full transition-all duration-300"
                         style="width: {{ $goal->progress_percentage }}%"></div>
                </div>
                <div class="text-center text-sm text-gray-600 mt-1">
                    {{ $goal->progress_percentage }}% Complete
                </div>
            </div>

            {{-- Goal Details --}}
            <div class="space-y-2 text-sm text-gray-600">
                <div class="flex justify-between">
                    <span>Target Date:</span>
                    <span>{{ $goal->target_date->format('M j, Y') }}</span>
                </div>
                <div class="flex justify-between">
                    <span>Days Remaining:</span>
                    <span>{{ $goal->days_remaining }}</span>
                </div>
                @if($goal->monthly_contribution)
                <div class="flex justify-between">
                    <span>Monthly Goal:</span>
                    <span>${{ number_format($goal->monthly_contribution, 0) }}</span>
                </div>
                @endif
            </div>

            {{-- Action Buttons --}}
            <div class="flex space-x-2 mt-4 pt-4 border-t">
                <button @click="addContribution({{ $goal->id }})" 
                        class="flex-1 bg-blue-600 text-white px-3 py-2 rounded text-sm hover:bg-blue-700">
                    Add Progress
                </button>
                <button @click="editGoal({{ $goal->id }})" 
                        class="flex-1 bg-gray-600 text-white px-3 py-2 rounded text-sm hover:bg-gray-700">
                    Edit
                </button>
            </div>
        </div>
        @endforeach
    </div>

    {{-- Goal Analytics --}}
    <div class="bg-white rounded-lg shadow p-6">
        <h3 class="text-lg font-semibold mb-4">Goal Analytics</h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="text-center">
                <div class="text-3xl font-bold text-green-600">{{ $totalGoals }}</div>
                <div class="text-sm text-gray-600">Total Goals</div>
            </div>
            <div class="text-center">
                <div class="text-3xl font-bold text-blue-600">{{ $completedGoals }}</div>
                <div class="text-sm text-gray-600">Completed</div>
            </div>
            <div class="text-center">
                <div class="text-3xl font-bold text-purple-600">${{ number_format($totalTargetAmount, 0) }}</div>
                <div class="text-sm text-gray-600">Total Target Amount</div>
            </div>
        </div>
    </div>

    {{-- Modals --}}
    @include('components.modals.goal-form-modal')
    @include('components.modals.contribution-modal')
</div>
@endsection
```

## 🎯 Reusable Components

### 1. Metric Card Component
```php
{{-- resources/views/components/metric-card.blade.php --}}
<div class="bg-white rounded-lg shadow p-6">
    <div class="flex items-center justify-between">
        <div>
            <p class="text-sm font-medium text-gray-600">{{ $title }}</p>
            <p class="text-2xl font-bold text-gray-900">{{ $value }}</p>
        </div>
        <div class="flex-shrink-0">
            <div class="w-8 h-8 bg-blue-100 rounded-full flex items-center justify-center">
                <i class="fas fa-{{ $icon }} text-blue-600"></i>
            </div>
        </div>
    </div>
    
    @if(isset($trend))
    <div class="mt-4">
        <div class="flex items-center">
            @if($trend['direction'] === 'up')
                <i class="fas fa-arrow-up text-green-500 text-sm mr-1"></i>
                <span class="text-green-600 text-sm font-medium">{{ $trend['percentage'] }}%</span>
            @else
                <i class="fas fa-arrow-down text-red-500 text-sm mr-1"></i>
                <span class="text-red-600 text-sm font-medium">{{ $trend['percentage'] }}%</span>
            @endif
            <span class="text-gray-500 text-sm ml-2">{{ $trend['period'] }}</span>
        </div>
    </div>
    @endif
</div>
```

### 2. Chart Component
```php
{{-- resources/views/components/charts/net-worth-chart.blade.php --}}
<div class="relative h-64">
    <canvas id="netWorthChart"></canvas>
</div>

<script>
document.addEventListener('DOMContentLoaded', function() {
    const ctx = document.getElementById('netWorthChart').getContext('2d');
    
    new Chart(ctx, {
        type: 'line',
        data: {
            labels: @json($chartData['labels']),
            datasets: [{
                label: 'Net Worth',
                data: @json($chartData['values']),
                borderColor: '#3B82F6',
                backgroundColor: 'rgba(59, 130, 246, 0.1)',
                borderWidth: 2,
                fill: true,
                tension: 0.4
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
                y: {
                    beginAtZero: false,
                    ticks: {
                        callback: function(value) {
                            return '$' + value.toLocaleString();
                        }
                    }
                }
            },
            plugins: {
                legend: {
                    display: false
                },
                tooltip: {
                    callbacks: {
                        label: function(context) {
                            return 'Net Worth: $' + context.parsed.y.toLocaleString();
                        }
                    }
                }
            }
        }
    });
});
</script>
```

### 3. Form Modal Component
```php
{{-- resources/views/components/modals/expense-form-modal.blade.php --}}
<div x-show="showModal" 
     x-transition:enter="ease-out duration-300"
     x-transition:enter-start="opacity-0"
     x-transition:enter-end="opacity-100"
     x-transition:leave="ease-in duration-200"
     x-transition:leave-start="opacity-100"
     x-transition:leave-end="opacity-0"
     class="fixed inset-0 z-50 overflow-y-auto" 
     style="display: none;">
    
    <div class="flex items-center justify-center min-h-screen px-4 text-center">
        <div class="fixed inset-0 bg-gray-500 bg-opacity-75 transition-opacity" @click="showModal = false"></div>
        
        <div class="relative bg-white rounded-lg max-w-lg w-full p-6">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-lg font-semibold">
                    <span x-text="editingExpense ? 'Edit Expense' : 'Add New Expense'"></span>
                </h3>
                <button @click="showModal = false" class="text-gray-400 hover:text-gray-600">
                    <i class="fas fa-times"></i>
                </button>
            </div>

            <form @submit.prevent="submitExpense" class="space-y-4">
                {{-- Amount --}}
                <div>
                    <label class="block text-sm font-medium text-gray-700">Amount</label>
                    <input type="number" 
                           step="0.01" 
                           required 
                           class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500">
                </div>

                {{-- Description --}}
                <div>
                    <label class="block text-sm font-medium text-gray-700">Description</label>
                    <input type="text" 
                           required 
                           class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500">
                </div>

                {{-- Category --}}
                <div>
                    <label class="block text-sm font-medium text-gray-700">Category</label>
                    <select required class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500">
                        <option value="">Select a category</option>
                        @foreach($expenseCategories as $category)
                            <option value="{{ $category->id }}">{{ $category->name }}</option>
                        @endforeach
                    </select>
                </div>

                {{-- Date --}}
                <div>
                    <label class="block text-sm font-medium text-gray-700">Date</label>
                    <input type="date" 
                           required 
                           class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500">
                </div>

                {{-- Submit Buttons --}}
                <div class="flex justify-end space-x-3 pt-4">
                    <button type="button" 
                            @click="showModal = false"
                            class="px-4 py-2 border border-gray-300 rounded-md text-gray-700 hover:bg-gray-50">
                        Cancel
                    </button>
                    <button type="submit"
                            class="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700">
                        <span x-text="editingExpense ? 'Update' : 'Create'"></span> Expense
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>
```

## 📱 Mobile-First Responsive Design

### Tailwind CSS Configuration
```javascript
// tailwind.config.js
module.exports = {
    content: [
        "./resources/**/*.blade.php",
        "./resources/**/*.js",
        "./resources/**/*.vue",
    ],
    theme: {
        extend: {
            colors: {
                primary: {
                    50: '#eff6ff',
                    500: '#3b82f6',
                    600: '#2563eb',
                    700: '#1d4ed8',
                },
                success: {
                    500: '#10b981',
                    600: '#059669',
                },
                danger: {
                    500: '#ef4444',
                    600: '#dc2626',
                }
            },
            fontFamily: {
                'sans': ['Inter', 'system-ui', 'sans-serif'],
            }
        },
    },
    plugins: [
        require('@tailwindcss/forms'),
        require('@tailwindcss/typography'),
    ],
}
```

### Mobile Navigation Component
```php
{{-- resources/views/components/mobile-navigation.blade.php --}}
<nav x-data="{ open: false }" class="bg-white shadow-lg">
    <div class="max-w-7xl mx-auto px-4">
        <div class="flex justify-between items-center py-4">
            {{-- Logo --}}
            <div class="flex-shrink-0">
                <a href="{{ route('dashboard') }}" class="text-xl font-bold text-blue-600">
                    FinanceTracker
                </a>
            </div>

            {{-- Mobile menu button --}}
            <div class="md:hidden">
                <button @click="open = !open" class="text-gray-500 hover:text-gray-600">
                    <i class="fas fa-bars" x-show="!open"></i>
                    <i class="fas fa-times" x-show="open" style="display: none;"></i>
                </button>
            </div>

            {{-- Desktop Navigation --}}
            <div class="hidden md:flex md:items-center md:space-x-6">
                <a href="{{ route('dashboard') }}" class="text-gray-700 hover:text-blue-600">Dashboard</a>
                <a href="{{ route('income.index') }}" class="text-gray-700 hover:text-blue-600">Income</a>
                <a href="{{ route('expenses.index') }}" class="text-gray-700 hover:text-blue-600">Expenses</a>
                <a href="{{ route('assets.index') }}" class="text-gray-700 hover:text-blue-600">Assets</a>
                <a href="{{ route('goals.index') }}" class="text-gray-700 hover:text-blue-600">Goals</a>
                <a href="{{ route('reports.index') }}" class="text-gray-700 hover:text-blue-600">Reports</a>
            </div>
        </div>

        {{-- Mobile Navigation Menu --}}
        <div x-show="open" x-transition class="md:hidden" style="display: none;">
            <div class="px-2 pt-2 pb-3 space-y-1 border-t border-gray-200">
                <a href="{{ route('dashboard') }}" class="block px-3 py-2 text-gray-700 hover:bg-gray-50 rounded-md">
                    <i class="fas fa-chart-line mr-2"></i> Dashboard
                </a>
                <a href="{{ route('income.index') }}" class="block px-3 py-2 text-gray-700 hover:bg-gray-50 rounded-md">
                    <i class="fas fa-arrow-up mr-2"></i> Income
                </a>
                <a href="{{ route('expenses.index') }}" class="block px-3 py-2 text-gray-700 hover:bg-gray-50 rounded-md">
                    <i class="fas fa-arrow-down mr-2"></i> Expenses
                </a>
                <a href="{{ route('assets.index') }}" class="block px-3 py-2 text-gray-700 hover:bg-gray-50 rounded-md">
                    <i class="fas fa-chart-pie mr-2"></i> Assets
                </a>
                <a href="{{ route('goals.index') }}" class="block px-3 py-2 text-gray-700 hover:bg-gray-50 rounded-md">
                    <i class="fas fa-bullseye mr-2"></i> Goals
                </a>
                <a href="{{ route('reports.index') }}" class="block px-3 py-2 text-gray-700 hover:bg-gray-50 rounded-md">
                    <i class="fas fa-file-alt mr-2"></i> Reports
                </a>
            </div>
        </div>
    </div>
</nav>
```

## 🎨 Design System

### Color Palette
```css
/* Custom CSS Variables */
:root {
    --color-primary: #3B82F6;
    --color-primary-dark: #2563EB;
    --color-success: #10B981;
    --color-warning: #F59E0B;
    --color-danger: #EF4444;
    --color-info: #8B5CF6;
    
    --color-income: #10B981;
    --color-expense: #EF4444;
    --color-asset: #3B82F6;
    --color-liability: #F59E0B;
}
```

### Typography Scale
```css
.text-financial-large { @apply text-3xl font-bold; }
.text-financial-medium { @apply text-xl font-semibold; }
.text-financial-small { @apply text-lg font-medium; }
.text-financial-caption { @apply text-sm text-gray-600; }
```

This comprehensive UI design provides a modern, accessible, and mobile-first interface for the Laravel-based personal finance management system, focusing on clear data visualization and intuitive user interactions.