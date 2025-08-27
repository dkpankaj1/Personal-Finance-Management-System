# Laravel Project Structure - Personal Finance Management System

## 📁 Project Directory Structure

```
personal-finance-laravel/
├── app/
│   ├── Console/
│   │   ├── Commands/
│   │   │   ├── GenerateFinancialReport.php
│   │   │   ├── ProcessRecurringIncome.php
│   │   │   └── UpdateAssetValues.php
│   │   └── Kernel.php
│   ├── Events/
│   │   ├── GoalAchieved.php
│   │   ├── BudgetExceeded.php
│   │   └── PaymentDue.php
│   ├── Exceptions/
│   │   ├── InsufficientFundsException.php
│   │   └── InvalidTransactionException.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/
│   │   │   │   ├── AssetController.php
│   │   │   │   ├── BudgetController.php
│   │   │   │   ├── DashboardController.php
│   │   │   │   ├── ExpenseController.php
│   │   │   │   ├── GoalController.php
│   │   │   │   ├── IncomeController.php
│   │   │   │   ├── LiabilityController.php
│   │   │   │   └── ReportController.php
│   │   │   ├── Auth/
│   │   │   │   ├── LoginController.php
│   │   │   │   ├── RegisterController.php
│   │   │   │   └── ProfileController.php
│   │   │   └── Web/
│   │   │       ├── DashboardController.php
│   │   │       ├── FinanceController.php
│   │   │       └── SettingsController.php
│   │   ├── Middleware/
│   │   │   ├── EnsureFinancialDataOwnership.php
│   │   │   ├── ValidateFinancialTransaction.php
│   │   │   └── RateLimitFinancialAPI.php
│   │   ├── Requests/
│   │   │   ├── StoreExpenseRequest.php
│   │   │   ├── StoreIncomeRequest.php
│   │   │   ├── StoreAssetRequest.php
│   │   │   ├── StoreBudgetRequest.php
│   │   │   └── StoreGoalRequest.php
│   │   └── Resources/
│   │       ├── AssetResource.php
│   │       ├── ExpenseResource.php
│   │       ├── IncomeResource.php
│   │       └── TransactionResource.php
│   ├── Jobs/
│   │   ├── ProcessBankTransaction.php
│   │   ├── GenerateMonthlyReport.php
│   │   ├── UpdatePortfolioValues.php
│   │   └── SendPaymentReminders.php
│   ├── Listeners/
│   │   ├── SendGoalAchievedNotification.php
│   │   ├── LogBudgetExceeded.php
│   │   └── UpdateFinancialMetrics.php
│   ├── Mail/
│   │   ├── MonthlyFinancialReport.php
│   │   ├── GoalAchievedMail.php
│   │   └── PaymentReminderMail.php
│   ├── Models/
│   │   ├── User.php
│   │   ├── Account.php
│   │   ├── Asset.php
│   │   ├── Budget.php
│   │   ├── BudgetCategory.php
│   │   ├── Category.php
│   │   ├── Expense.php
│   │   ├── Goal.php
│   │   ├── Income.php
│   │   ├── Liability.php
│   │   ├── Transaction.php
│   │   └── FinancialMetric.php
│   ├── Notifications/
│   │   ├── BudgetAlert.php
│   │   ├── GoalMilestone.php
│   │   └── PaymentDueNotification.php
│   ├── Observers/
│   │   ├── ExpenseObserver.php
│   │   ├── IncomeObserver.php
│   │   └── AssetObserver.php
│   ├── Policies/
│   │   ├── AssetPolicy.php
│   │   ├── ExpensePolicy.php
│   │   ├── IncomePolicy.php
│   │   └── GoalPolicy.php
│   ├── Providers/
│   │   ├── AppServiceProvider.php
│   │   ├── AuthServiceProvider.php
│   │   ├── EventServiceProvider.php
│   │   └── RouteServiceProvider.php
│   ├── Rules/
│   │   ├── ValidCurrency.php
│   │   ├── FutureDate.php
│   │   └── PositiveAmount.php
│   └── Services/
│       ├── FinancialCalculatorService.php
│       ├── BudgetAnalysisService.php
│       ├── AssetValuationService.php
│       ├── GoalTrackingService.php
│       ├── ReportGenerationService.php
│       └── NotificationService.php
├── bootstrap/
├── config/
│   ├── finance.php (custom config)
│   ├── sanctum.php
│   └── queue.php
├── database/
│   ├── factories/
│   │   ├── AssetFactory.php
│   │   ├── ExpenseFactory.php
│   │   ├── IncomeFactory.php
│   │   └── GoalFactory.php
│   ├── migrations/
│   │   ├── 2024_01_01_000000_create_categories_table.php
│   │   ├── 2024_01_02_000000_create_accounts_table.php
│   │   ├── 2024_01_03_000000_create_incomes_table.php
│   │   ├── 2024_01_04_000000_create_expenses_table.php
│   │   ├── 2024_01_05_000000_create_assets_table.php
│   │   ├── 2024_01_06_000000_create_liabilities_table.php
│   │   ├── 2024_01_07_000000_create_goals_table.php
│   │   ├── 2024_01_08_000000_create_budgets_table.php
│   │   ├── 2024_01_09_000000_create_budget_categories_table.php
│   │   └── 2024_01_10_000000_create_transactions_table.php
│   └── seeders/
│       ├── DatabaseSeeder.php
│       ├── CategorySeeder.php
│       ├── UserSeeder.php
│       └── SampleDataSeeder.php
├── public/
│   ├── css/
│   ├── js/
│   └── uploads/
│       └── receipts/
├── resources/
│   ├── css/
│   │   └── app.css
│   ├── js/
│   │   ├── app.js
│   │   ├── components/
│   │   │   ├── Dashboard.vue
│   │   │   ├── ExpenseForm.vue
│   │   │   ├── IncomeForm.vue
│   │   │   ├── AssetPortfolio.vue
│   │   │   └── GoalTracker.vue
│   │   └── pages/
│   │       ├── Dashboard.vue
│   │       ├── Expenses.vue
│   │       ├── Income.vue
│   │       └── Reports.vue
│   ├── lang/
│   │   └── en/
│   │       ├── finance.php
│   │       └── validation.php
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php
│       │   └── guest.blade.php
│       ├── auth/
│       │   ├── login.blade.php
│       │   └── register.blade.php
│       ├── dashboard/
│       │   ├── index.blade.php
│       │   ├── income.blade.php
│       │   ├── expenses.blade.php
│       │   ├── assets.blade.php
│       │   └── goals.blade.php
│       └── components/
│           ├── charts/
│           │   ├── income-chart.blade.php
│           │   ├── expense-chart.blade.php
│           │   └── net-worth-chart.blade.php
│           └── forms/
│               ├── expense-form.blade.php
│               ├── income-form.blade.php
│               └── goal-form.blade.php
├── routes/
│   ├── api.php
│   ├── web.php
│   └── console.php
├── storage/
│   ├── app/
│   │   ├── public/
│   │   │   └── receipts/
│   │   └── private/
│   │       └── reports/
│   ├── framework/
│   └── logs/
├── tests/
│   ├── Feature/
│   │   ├── Api/
│   │   │   ├── AssetControllerTest.php
│   │   │   ├── ExpenseControllerTest.php
│   │   │   ├── IncomeControllerTest.php
│   │   │   └── GoalControllerTest.php
│   │   ├── Auth/
│   │   │   └── AuthenticationTest.php
│   │   └── FinancialCalculationTest.php
│   ├── Unit/
│   │   ├── Models/
│   │   │   ├── AssetTest.php
│   │   │   ├── ExpenseTest.php
│   │   │   └── IncomeTest.php
│   │   └── Services/
│   │       ├── FinancialCalculatorServiceTest.php
│   │       └── BudgetAnalysisServiceTest.php
│   └── TestCase.php
├── vendor/
├── .env
├── .env.example
├── artisan
├── composer.json
├── composer.lock
├── package.json
├── vite.config.js
└── README.md
```

## 🔧 Key Laravel Components

### Models & Relationships
```php
// User.php - Central user model
class User extends Authenticatable
{
    public function incomes() { return $this->hasMany(Income::class); }
    public function expenses() { return $this->hasMany(Expense::class); }
    public function assets() { return $this->hasMany(Asset::class); }
    public function liabilities() { return $this->hasMany(Liability::class); }
    public function goals() { return $this->hasMany(Goal::class); }
    public function budgets() { return $this->hasMany(Budget::class); }
}

// Transaction.php - Polymorphic model
class Transaction extends Model
{
    public function transactionable() { 
        return $this->morphTo(); 
    }
    public function category() { 
        return $this->belongsTo(Category::class); 
    }
}
```

### Controllers Structure
- **API Controllers:** RESTful endpoints for SPA/mobile apps
- **Web Controllers:** Traditional Laravel MVC for blade views
- **Resource Controllers:** Standardized CRUD operations
- **Form Request Validation:** Centralized validation logic

### Services Layer
- **FinancialCalculatorService:** Net worth, ROI, projections
- **BudgetAnalysisService:** Budget tracking and alerts
- **AssetValuationService:** Asset value calculations
- **ReportGenerationService:** PDF/Excel report generation

### Background Processing
- **Jobs:** Heavy calculations, report generation, data import
- **Events & Listeners:** Real-time notifications and logging
- **Scheduled Tasks:** Recurring income, portfolio updates, reminders

### Frontend Integration Options

#### Option 1: Laravel Blade + Alpine.js
```php
// Traditional server-side rendering with reactive components
// Best for: Simple, fast development, SEO-friendly
```

#### Option 2: Laravel API + Vue.js SPA
```php
// Separate frontend application consuming Laravel API
// Best for: Rich user interactions, mobile app preparation
```

#### Option 3: Laravel Inertia.js
```php
// Modern monolith with Vue.js components
// Best for: Balance between SPA and traditional Laravel
```

## 📦 Required Laravel Packages

### Core Packages
- **laravel/sanctum:** API authentication
- **laravel/horizon:** Queue monitoring
- **laravel/telescope:** Debug and monitoring
- **spatie/laravel-permission:** Role-based permissions

### Financial Packages
- **maatwebsite/excel:** Excel import/export
- **barryvdh/laravel-dompdf:** PDF generation
- **consoletvs/charts:** Chart generation
- **spatie/laravel-backup:** Database backups

### Development Packages
- **laravel/breeze:** Authentication scaffolding
- **laravel/pint:** Code style fixing
- **pestphp/pest:** Modern testing framework
- **nunomaduro/larastan:** Static analysis

## 🗄️ Database Design

### Primary Tables
- `users` - User accounts and profiles
- `categories` - Hierarchical expense/income categories
- `accounts` - Bank accounts, investment accounts
- `transactions` - Universal transaction table (polymorphic)
- `budgets` - Monthly/yearly budgets
- `goals` - Financial goals and milestones

### Financial Tables
- `incomes` - Income sources and records
- `expenses` - Expense transactions
- `assets` - Asset holdings and valuations
- `liabilities` - Debts and loan information
- `financial_metrics` - Calculated KPIs and trends

### Supporting Tables
- `budget_categories` - Budget allocations per category
- `goal_milestones` - Goal progress tracking
- `notifications` - System notifications
- `audit_logs` - Financial data change tracking

## 🚀 Laravel Artisan Commands

### Custom Commands
```bash
# Financial data processing
php artisan finance:process-recurring-income
php artisan finance:update-asset-values
php artisan finance:generate-monthly-reports

# Data management
php artisan finance:import-bank-data
php artisan finance:calculate-metrics
php artisan finance:send-reminders

# Maintenance
php artisan finance:cleanup-old-data
php artisan finance:backup-financial-data
```

## 🔐 Security Implementation

### Laravel Security Features
- **Sanctum Token Authentication:** Secure API access
- **Policy-based Authorization:** Fine-grained permissions
- **Encrypted Model Attributes:** Sensitive data protection
- **Rate Limiting:** API abuse prevention
- **CSRF Protection:** Form security
- **SQL Injection Prevention:** Eloquent ORM protection

### Custom Security Middleware
- **Financial Data Ownership:** Ensure users can only access their data
- **Transaction Validation:** Validate financial transaction integrity
- **API Rate Limiting:** Prevent abuse of financial endpoints

## 💼 Detailed App Classes Implementation

### 📁 Console/Commands

#### `GenerateFinancialReport.php`
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Services\ReportGenerationService;
use App\Models\User;

class GenerateFinancialReport extends Command
{
    protected $signature = 'finance:generate-report {--user=} {--type=monthly} {--email}';
    protected $description = 'Generate financial reports for users';

    public function handle(ReportGenerationService $reportService)
    {
        $userId = $this->option('user');
        $type = $this->option('type');
        $sendEmail = $this->option('email');

        if ($userId) {
            $user = User::findOrFail($userId);
            $this->generateForUser($user, $type, $sendEmail, $reportService);
        } else {
            User::chunk(100, function ($users) use ($type, $sendEmail, $reportService) {
                foreach ($users as $user) {
                    $this->generateForUser($user, $type, $sendEmail, $reportService);
                }
            });
        }

        $this->info('Financial reports generated successfully!');
    }

    private function generateForUser($user, $type, $sendEmail, $reportService)
    {
        $report = $reportService->generateReport($user, $type);
        
        if ($sendEmail) {
            $reportService->emailReport($user, $report);
        }
        
        $this->line("Generated {$type} report for user: {$user->name}");
    }
}
```

#### `ProcessRecurringIncome.php`
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\Income;
use App\Models\Expense;
use Carbon\Carbon;

class ProcessRecurringIncome extends Command
{
    protected $signature = 'finance:process-recurring';
    protected $description = 'Process recurring income and expenses';

    public function handle()
    {
        $this->processRecurringIncome();
        $this->processRecurringExpenses();
        $this->info('Recurring transactions processed successfully!');
    }

    private function processRecurringIncome()
    {
        Income::where('is_recurring', true)
            ->where('next_occurrence', '<=', Carbon::today())
            ->chunk(50, function ($incomes) {
                foreach ($incomes as $income) {
                    $this->createRecurringIncome($income);
                }
            });
    }

    private function processRecurringExpenses()
    {
        Expense::where('is_recurring', true)
            ->where('next_occurrence', '<=', Carbon::today())
            ->chunk(50, function ($expenses) {
                foreach ($expenses as $expense) {
                    $this->createRecurringExpense($expense);
                }
            });
    }

    private function createRecurringIncome($originalIncome)
    {
        $newIncome = $originalIncome->replicate();
        $newIncome->received_date = $originalIncome->next_occurrence;
        $newIncome->is_recurring = false;
        $newIncome->save();

        // Update next occurrence
        $originalIncome->next_occurrence = $this->calculateNextOccurrence(
            $originalIncome->next_occurrence, 
            $originalIncome->frequency
        );
        $originalIncome->save();

        $this->line("Created recurring income: {$newIncome->source} - ${$newIncome->amount}");
    }

    private function createRecurringExpense($originalExpense)
    {
        $newExpense = $originalExpense->replicate();
        $newExpense->expense_date = $originalExpense->next_occurrence;
        $newExpense->is_recurring = false;
        $newExpense->save();

        // Update next occurrence
        $originalExpense->next_occurrence = $this->calculateNextOccurrence(
            $originalExpense->next_occurrence,
            $originalExpense->frequency
        );
        $originalExpense->save();

        $this->line("Created recurring expense: {$newExpense->description} - ${$newExpense->amount}");
    }

    private function calculateNextOccurrence($currentDate, $frequency)
    {
        $date = Carbon::parse($currentDate);
        
        return match($frequency) {
            'daily' => $date->addDay(),
            'weekly' => $date->addWeek(),
            'monthly' => $date->addMonth(),
            'yearly' => $date->addYear(),
            default => $date->addMonth()
        };
    }
}
```

#### `UpdateAssetValues.php`
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\Asset;
use App\Services\AssetValuationService;

class UpdateAssetValues extends Command
{
    protected $signature = 'finance:update-assets {--force}';
    protected $description = 'Update asset values from external APIs';

    public function handle(AssetValuationService $valuationService)
    {
        $force = $this->option('force');
        
        Asset::where('auto_update_value', true)
            ->when(!$force, function ($query) {
                return $query->where('last_valuation_date', '<', now()->subDay());
            })
            ->chunk(50, function ($assets) use ($valuationService) {
                foreach ($assets as $asset) {
                    try {
                        $newValue = $valuationService->updateAssetValue($asset);
                        $this->line("Updated {$asset->name}: ${$newValue}");
                    } catch (\Exception $e) {
                        $this->error("Failed to update {$asset->name}: {$e->getMessage()}");
                    }
                }
            });

        $this->info('Asset values updated successfully!');
    }
}
```

### 📁 Events

#### `GoalAchieved.php`
```php
<?php

namespace App\Events;

use App\Models\Goal;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class GoalAchieved implements ShouldBroadcast
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public Goal $goal;

    public function __construct(Goal $goal)
    {
        $this->goal = $goal;
    }

    public function broadcastOn()
    {
        return new PrivateChannel('user.' . $this->goal->user_id);
    }

    public function broadcastAs()
    {
        return 'goal.achieved';
    }

    public function broadcastWith()
    {
        return [
            'goal_id' => $this->goal->id,
            'goal_name' => $this->goal->name,
            'target_amount' => $this->goal->target_amount,
            'current_amount' => $this->goal->current_amount,
            'achieved_at' => now()->toISOString(),
        ];
    }
}
```

#### `BudgetExceeded.php`
```php
<?php

namespace App\Events;

use App\Models\Budget;
use App\Models\Category;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class BudgetExceeded implements ShouldBroadcast
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public Budget $budget;
    public Category $category;
    public float $exceededAmount;
    public float $percentage;

    public function __construct(Budget $budget, Category $category, float $exceededAmount, float $percentage)
    {
        $this->budget = $budget;
        $this->category = $category;
        $this->exceededAmount = $exceededAmount;
        $this->percentage = $percentage;
    }

    public function broadcastOn()
    {
        return new PrivateChannel('user.' . $this->budget->user_id);
    }

    public function broadcastAs()
    {
        return 'budget.exceeded';
    }

    public function broadcastWith()
    {
        return [
            'budget_id' => $this->budget->id,
            'category_id' => $this->category->id,
            'category_name' => $this->category->name,
            'exceeded_amount' => $this->exceededAmount,
            'percentage' => $this->percentage,
            'severity' => $this->percentage > 150 ? 'critical' : 'warning',
        ];
    }
}
```

#### `PaymentDue.php`
```php
<?php

namespace App\Events;

use App\Models\Liability;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class PaymentDue
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public Liability $liability;
    public int $daysUntilDue;

    public function __construct(Liability $liability, int $daysUntilDue)
    {
        $this->liability = $liability;
        $this->daysUntilDue = $daysUntilDue;
    }
}
```

### 📁 Exceptions

#### `InsufficientFundsException.php`
```php
<?php

namespace App\Exceptions;

use Exception;

class InsufficientFundsException extends Exception
{
    protected $availableBalance;
    protected $requestedAmount;

    public function __construct($availableBalance, $requestedAmount, $message = null)
    {
        $this->availableBalance = $availableBalance;
        $this->requestedAmount = $requestedAmount;
        
        $message = $message ?: "Insufficient funds. Available: {$availableBalance}, Requested: {$requestedAmount}";
        
        parent::__construct($message);
    }

    public function getAvailableBalance()
    {
        return $this->availableBalance;
    }

    public function getRequestedAmount()
    {
        return $this->requestedAmount;
    }

    public function render($request)
    {
        return response()->json([
            'error' => 'Insufficient funds',
            'message' => $this->getMessage(),
            'available_balance' => $this->availableBalance,
            'requested_amount' => $this->requestedAmount,
        ], 400);
    }
}
```

#### `InvalidTransactionException.php`
```php
<?php

namespace App\Exceptions;

use Exception;

class InvalidTransactionException extends Exception
{
    protected $transactionData;
    protected $validationErrors;

    public function __construct($transactionData, $validationErrors = [], $message = null)
    {
        $this->transactionData = $transactionData;
        $this->validationErrors = $validationErrors;
        
        $message = $message ?: 'Invalid transaction data provided';
        
        parent::__construct($message);
    }

    public function getTransactionData()
    {
        return $this->transactionData;
    }

    public function getValidationErrors()
    {
        return $this->validationErrors;
    }

    public function render($request)
    {
        return response()->json([
            'error' => 'Invalid transaction',
            'message' => $this->getMessage(),
            'validation_errors' => $this->validationErrors,
            'transaction_data' => $this->transactionData,
        ], 422);
    }
}
```

### 📁 Http/Controllers/Api

#### `AssetController.php`
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreAssetRequest;
use App\Http\Resources\AssetResource;
use App\Models\Asset;
use App\Services\AssetValuationService;
use Illuminate\Http\Request;

class AssetController extends Controller
{
    public function __construct()
    {
        $this->authorizeResource(Asset::class, 'asset');
    }

    public function index(Request $request)
    {
        $assets = Asset::where('user_id', auth()->id())
            ->with(['category'])
            ->when($request->type, function ($query, $type) {
                return $query->where('type', $type);
            })
            ->when($request->search, function ($query, $search) {
                return $query->where('name', 'like', "%{$search}%");
            })
            ->orderBy('current_value', 'desc')
            ->paginate(15);

        return AssetResource::collection($assets);
    }

    public function store(StoreAssetRequest $request, AssetValuationService $valuationService)
    {
        $asset = Asset::create([
            ...$request->validated(),
            'user_id' => auth()->id(),
            'last_valuation_date' => now(),
        ]);

        // Calculate initial value if needed
        if ($request->auto_update_value && $asset->symbol) {
            try {
                $valuationService->updateAssetValue($asset);
            } catch (\Exception $e) {
                // Log error but don't fail the creation
                logger()->error('Failed to get initial asset value', [
                    'asset_id' => $asset->id,
                    'error' => $e->getMessage()
                ]);
            }
        }

        return new AssetResource($asset->load('category'));
    }

    public function show(Asset $asset)
    {
        return new AssetResource($asset->load(['category', 'transactions']));
    }

    public function update(StoreAssetRequest $request, Asset $asset, AssetValuationService $valuationService)
    {
        $asset->update($request->validated());

        // Update value if auto-update is enabled
        if ($asset->auto_update_value && $asset->symbol) {
            try {
                $valuationService->updateAssetValue($asset);
            } catch (\Exception $e) {
                logger()->error('Failed to update asset value', [
                    'asset_id' => $asset->id,
                    'error' => $e->getMessage()
                ]);
            }
        }

        return new AssetResource($asset->load('category'));
    }

    public function destroy(Asset $asset)
    {
        $asset->delete();
        
        return response()->json(['message' => 'Asset deleted successfully']);
    }

    public function portfolio(Request $request)
    {
        $userId = auth()->id();
        
        $portfolio = Asset::selectRaw('
            type,
            COUNT(*) as count,
            SUM(current_value) as total_value,
            SUM(purchase_price) as total_cost,
            (SUM(current_value) - SUM(purchase_price)) as total_gain_loss
        ')
        ->where('user_id', $userId)
        ->groupBy('type')
        ->get();

        $totalValue = $portfolio->sum('total_value');
        
        $portfolioWithPercentages = $portfolio->map(function ($item) use ($totalValue) {
            return [
                'type' => $item->type,
                'count' => $item->count,
                'total_value' => $item->total_value,
                'total_cost' => $item->total_cost,
                'total_gain_loss' => $item->total_gain_loss,
                'percentage' => $totalValue > 0 ? round(($item->total_value / $totalValue) * 100, 2) : 0,
                'return_percentage' => $item->total_cost > 0 ? round((($item->total_value - $item->total_cost) / $item->total_cost) * 100, 2) : 0,
            ];
        });

        return response()->json([
            'portfolio' => $portfolioWithPercentages,
            'total_value' => $totalValue,
            'total_assets' => $portfolio->sum('count'),
        ]);
    }

    public function performance(Request $request, Asset $asset)
    {
        $months = $request->input('months', 12);
        
        // Get historical performance data
        $performance = $asset->transactions()
            ->selectRaw('DATE_FORMAT(transaction_date, "%Y-%m") as month, AVG(amount) as avg_value')
            ->where('transaction_date', '>=', now()->subMonths($months))
            ->groupBy('month')
            ->orderBy('month')
            ->get();

        return response()->json([
            'asset' => new AssetResource($asset),
            'performance' => $performance,
            'current_return' => $asset->purchase_price > 0 ? 
                round((($asset->current_value - $asset->purchase_price) / $asset->purchase_price) * 100, 2) : 0,
        ]);
    }
}
```

#### `ExpenseController.php`
```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreExpenseRequest;
use App\Http\Resources\ExpenseResource;
use App\Models\Expense;
use App\Events\BudgetExceeded;
use App\Services\BudgetAnalysisService;
use Illuminate\Http\Request;
use Carbon\Carbon;

class ExpenseController extends Controller
{
    public function __construct()
    {
        $this->authorizeResource(Expense::class, 'expense');
    }

    public function index(Request $request)
    {
        $expenses = Expense::where('user_id', auth()->id())
            ->with(['category', 'account'])
            ->when($request->category_id, function ($query, $categoryId) {
                return $query->where('category_id', $categoryId);
            })
            ->when($request->date_from, function ($query, $dateFrom) {
                return $query->where('expense_date', '>=', $dateFrom);
            })
            ->when($request->date_to, function ($query, $dateTo) {
                return $query->where('expense_date', '<=', $dateTo);
            })
            ->when($request->search, function ($query, $search) {
                return $query->where(function ($q) use ($search) {
                    $q->where('description', 'like', "%{$search}%")
                      ->orWhere('merchant', 'like', "%{$search}%");
                });
            })
            ->orderBy('expense_date', 'desc')
            ->paginate(20);

        return ExpenseResource::collection($expenses);
    }

    public function store(StoreExpenseRequest $request, BudgetAnalysisService $budgetService)
    {
        $expense = Expense::create([
            ...$request->validated(),
            'user_id' => auth()->id(),
        ]);

        // Check budget impact
        $budgetService->checkBudgetImpact($expense);

        return new ExpenseResource($expense->load(['category', 'account']));
    }

    public function show(Expense $expense)
    {
        return new ExpenseResource($expense->load(['category', 'account']));
    }

    public function update(StoreExpenseRequest $request, Expense $expense, BudgetAnalysisService $budgetService)
    {
        $originalAmount = $expense->amount;
        $expense->update($request->validated());

        // Re-check budget if amount changed
        if ($originalAmount !== $expense->amount) {
            $budgetService->checkBudgetImpact($expense);
        }

        return new ExpenseResource($expense->load(['category', 'account']));
    }

    public function destroy(Expense $expense)
    {
        $expense->delete();
        
        return response()->json(['message' => 'Expense deleted successfully']);
    }

    public function summary(Request $request)
    {
        $userId = auth()->id();
        $year = $request->input('year', now()->year);
        $month = $request->input('month');

        $query = Expense::where('user_id', $userId)
            ->whereYear('expense_date', $year);

        if ($month) {
            $query->whereMonth('expense_date', $month);
        }

        $summary = $query->selectRaw('
            category_id,
            COUNT(*) as count,
            SUM(amount) as total,
            AVG(amount) as average
        ')
        ->with('category:id,name,color')
        ->groupBy('category_id')
        ->orderBy('total', 'desc')
        ->get();

        $totalExpenses = $summary->sum('total');
        $totalTransactions = $summary->sum('count');

        return response()->json([
            'summary' => $summary,
            'total_expenses' => $totalExpenses,
            'total_transactions' => $totalTransactions,
            'average_per_transaction' => $totalTransactions > 0 ? $totalExpenses / $totalTransactions : 0,
            'period' => [
                'year' => $year,
                'month' => $month,
            ],
        ]);
    }

    public function trends(Request $request)
    {
        $userId = auth()->id();
        $months = $request->input('months', 12);

        $trends = Expense::where('user_id', $userId)
            ->where('expense_date', '>=', now()->subMonths($months))
            ->selectRaw('
                DATE_FORMAT(expense_date, "%Y-%m") as month,
                SUM(amount) as total,
                COUNT(*) as count,
                AVG(amount) as average
            ')
            ->groupBy('month')
            ->orderBy('month')
            ->get();

        return response()->json([
            'trends' => $trends,
            'period_months' => $months,
        ]);
    }

    public function categoryBreakdown(Request $request)
    {
        $userId = auth()->id();
        $startDate = $request->input('start_date', now()->startOfMonth());
        $endDate = $request->input('end_date', now()->endOfMonth());

        $breakdown = Expense::where('user_id', $userId)
            ->whereBetween('expense_date', [$startDate, $endDate])
            ->join('categories', 'expenses.category_id', '=', 'categories.id')
            ->selectRaw('
                categories.id,
                categories.name,
                categories.color,
                SUM(expenses.amount) as total,
                COUNT(expenses.id) as count,
                AVG(expenses.amount) as average
            ')
            ->groupBy('categories.id', 'categories.name', 'categories.color')
            ->orderBy('total', 'desc')
            ->get();

        $totalAmount = $breakdown->sum('total');

        $breakdownWithPercentages = $breakdown->map(function ($item) use ($totalAmount) {
            return [
                'id' => $item->id,
                'name' => $item->name,
                'color' => $item->color,
                'total' => $item->total,
                'count' => $item->count,
                'average' => $item->average,
                'percentage' => $totalAmount > 0 ? round(($item->total / $totalAmount) * 100, 2) : 0,
            ];
        });

        return response()->json([
            'breakdown' => $breakdownWithPercentages,
            'total_amount' => $totalAmount,
            'period' => [
                'start_date' => $startDate,
                'end_date' => $endDate,
            ],
        ]);
    }
}
```

### 📁 Http/Middleware

#### `EnsureFinancialDataOwnership.php`
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Database\Eloquent\Model;

class EnsureFinancialDataOwnership
{
    public function handle(Request $request, Closure $next)
    {
        $user = auth()->user();
        
        if (!$user) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }

        // Get the route parameter that represents the model
        $routeParams = $request->route()->parameters();
        
        foreach ($routeParams as $param) {
            if ($param instanceof Model && method_exists($param, 'user_id')) {
                if ($param->user_id !== $user->id) {
                    return response()->json(['error' => 'Access denied to this resource'], 403);
                }
            }
        }

        return $next($request);
    }
}
```

#### `ValidateFinancialTransaction.php`
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use App\Exceptions\InvalidTransactionException;

class ValidateFinancialTransaction
{
    public function handle(Request $request, Closure $next)
    {
        // Only validate POST, PUT, PATCH requests with financial data
        if (!in_array($request->method(), ['POST', 'PUT', 'PATCH'])) {
            return $next($request);
        }

        $amount = $request->input('amount');
        $transactionDate = $request->input('expense_date') ?? $request->input('received_date') ?? $request->input('transaction_date');

        $errors = [];

        // Validate amount
        if ($amount !== null) {
            if (!is_numeric($amount) || $amount <= 0) {
                $errors['amount'] = 'Amount must be a positive number';
            }
            if ($amount > 999999.99) {
                $errors['amount'] = 'Amount cannot exceed $999,999.99';
            }
        }

        // Validate transaction date
        if ($transactionDate) {
            if (strtotime($transactionDate) === false) {
                $errors['date'] = 'Invalid date format';
            } elseif (strtotime($transactionDate) > time()) {
                $errors['date'] = 'Transaction date cannot be in the future';
            }
        }

        // Validate currency if provided
        $currency = $request->input('currency');
        if ($currency && !in_array($currency, ['USD', 'EUR', 'GBP', 'CAD', 'AUD'])) {
            $errors['currency'] = 'Unsupported currency';
        }

        if (!empty($errors)) {
            throw new InvalidTransactionException($request->all(), $errors);
        }

        return $next($request);
    }
}
```

#### `RateLimitFinancialAPI.php`
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Http\Exceptions\ThrottleRequestsException;

class RateLimitFinancialAPI
{
    public function handle(Request $request, Closure $next, $maxAttempts = 60, $decayMinutes = 1)
    {
        $key = $this->resolveRequestSignature($request);

        if (RateLimiter::tooManyAttempts($key, $maxAttempts)) {
            $retryAfter = RateLimiter::availableIn($key);
            
            return response()->json([
                'error' => 'Too many financial API requests',
                'message' => 'Please slow down your requests to protect your financial data',
                'retry_after' => $retryAfter,
            ], 429)->header('Retry-After', $retryAfter);
        }

        RateLimiter::hit($key, $decayMinutes * 60);

        return $next($request);
    }

    protected function resolveRequestSignature(Request $request)
    {
        return sha1(
            $request->method() .
            '|' . $request->server('SERVER_NAME') .
            '|' . $request->path() .
            '|' . $request->ip() .
            '|' . ($request->user()->id ?? 'guest')
        );
    }
}
```

### 📁 Http/Requests

#### `StoreExpenseRequest.php`
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use App\Rules\ValidCurrency;
use App\Rules\PositiveAmount;

class StoreExpenseRequest extends FormRequest
{
    public function authorize()
    {
        return auth()->check();
    }

    public function rules()
    {
        return [
            'amount' => ['required', 'numeric', new PositiveAmount, 'max:999999.99'],
            'currency' => ['sometimes', new ValidCurrency],
            'expense_date' => ['required', 'date', 'before_or_equal:today'],
            'description' => ['required', 'string', 'max:255'],
            'merchant' => ['nullable', 'string', 'max:255'],
            'category_id' => ['required', 'exists:categories,id'],
            'account_id' => ['nullable', 'exists:accounts,id'],
            'payment_method' => ['nullable', 'in:cash,card,transfer,check'],
            'is_recurring' => ['boolean'],
            'frequency' => ['required_if:is_recurring,true', 'in:daily,weekly,monthly,yearly'],
            'next_occurrence' => ['required_if:is_recurring,true', 'date', 'after:expense_date'],
            'is_business_expense' => ['boolean'],
            'tax_deductible_amount' => ['nullable', 'numeric', 'min:0', 'lte:amount'],
            'receipt_path' => ['nullable', 'string'],
            'metadata' => ['nullable', 'array'],
        ];
    }

    public function messages()
    {
        return [
            'amount.required' => 'Please enter the expense amount',
            'amount.positive' => 'Expense amount must be positive',
            'expense_date.required' => 'Please select the expense date',
            'expense_date.before_or_equal' => 'Expense date cannot be in the future',
            'description.required' => 'Please describe the expense',
            'category_id.required' => 'Please select a category',
            'category_id.exists' => 'Selected category does not exist',
            'frequency.required_if' => 'Frequency is required for recurring expenses',
            'next_occurrence.required_if' => 'Next occurrence date is required for recurring expenses',
            'next_occurrence.after' => 'Next occurrence must be after the expense date',
        ];
    }

    protected function prepareForValidation()
    {
        // Ensure boolean fields are properly cast
        $this->merge([
            'is_recurring' => $this->boolean('is_recurring'),
            'is_business_expense' => $this->boolean('is_business_expense'),
        ]);

        // Set default currency if not provided
        if (!$this->has('currency')) {
            $this->merge(['currency' => 'USD']);
        }
    }
}
```

#### `StoreIncomeRequest.php`
```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use App\Rules\ValidCurrency;
use App\Rules\PositiveAmount;

class StoreIncomeRequest extends FormRequest
{
    public function authorize()
    {
        return auth()->check();
    }

    public function rules()
    {
        return [
            'amount' => ['required', 'numeric', new PositiveAmount, 'max:999999.99'],
            'currency' => ['sometimes', new ValidCurrency],
            'received_date' => ['required', 'date', 'before_or_equal:today'],
            'source' => ['required', 'string', 'max:255'],
            'description' => ['nullable', 'string', 'max:500'],
            'category_id' => ['required', 'exists:categories,id'],
            'account_id' => ['nullable', 'exists:accounts,id'],
            'is_recurring' => ['boolean'],
            'frequency' => ['required_if:is_recurring,true', 'in:daily,weekly,monthly,yearly'],
            'next_occurrence' => ['required_if:is_recurring,true', 'date', 'after:received_date'],
            'is_taxable' => ['boolean'],
            'tax_amount' => ['nullable', 'numeric', 'min:0'],
            'metadata' => ['nullable', 'array'],
        ];
    }
}
```

### 📁 Jobs

#### `ProcessBankTransaction.php`
```php
<?php

namespace App\Jobs;

use App\Models\Transaction;
use App\Models\Expense;
use App\Models\Income;
use App\Services\FinancialCalculatorService;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class ProcessBankTransaction implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    protected $transactionData;
    protected $userId;

    public function __construct(array $transactionData, int $userId)
    {
        $this->transactionData = $transactionData;
        $this->userId = $userId;
    }

    public function handle(FinancialCalculatorService $calculator)
    {
        try {
            // Categorize transaction based on description and amount
            $category = $calculator->categorizeTransaction($this->transactionData);
            
            if ($this->transactionData['amount'] > 0) {
                // Create income record
                $income = Income::create([
                    'user_id' => $this->userId,
                    'source' => $this->transactionData['description'] ?? 'Bank Transfer',
                    'amount' => $this->transactionData['amount'],
                    'received_date' => $this->transactionData['date'],
                    'category_id' => $category->id,
                    'account_id' => $this->transactionData['account_id'] ?? null,
                    'description' => $this->transactionData['description'],
                ]);
                
                // Create transaction record
                $income->transactions()->create([
                    'user_id' => $this->userId,
                    'account_id' => $this->transactionData['account_id'] ?? null,
                    'type' => 'income',
                    'amount' => $this->transactionData['amount'],
                    'transaction_date' => $this->transactionData['date'],
                    'description' => $this->transactionData['description'],
                    'reference' => $this->transactionData['reference'] ?? null,
                ]);
            } else {
                // Create expense record
                $expense = Expense::create([
                    'user_id' => $this->userId,
                    'amount' => abs($this->transactionData['amount']),
                    'expense_date' => $this->transactionData['date'],
                    'category_id' => $category->id,
                    'account_id' => $this->transactionData['account_id'] ?? null,
                    'description' => $this->transactionData['description'],
                    'merchant' => $this->transactionData['merchant'] ?? null,
                    'payment_method' => 'card',
                ]);
                
                // Create transaction record
                $expense->transactions()->create([
                    'user_id' => $this->userId,
                    'account_id' => $this->transactionData['account_id'] ?? null,
                    'type' => 'expense',
                    'amount' => abs($this->transactionData['amount']),
                    'transaction_date' => $this->transactionData['date'],
                    'description' => $this->transactionData['description'],
                    'reference' => $this->transactionData['reference'] ?? null,
                ]);
            }
            
            // Update account balance if account is specified
            if (isset($this->transactionData['account_id'])) {
                $calculator->updateAccountBalance($this->transactionData['account_id']);
            }
            
        } catch (\Exception $e) {
            // Log error and potentially retry
            logger()->error('Failed to process bank transaction', [
                'transaction_data' => $this->transactionData,
                'user_id' => $this->userId,
                'error' => $e->getMessage()
            ]);
            
            throw $e; // Re-throw to trigger job failure
        }
    }
}
```

#### `GenerateMonthlyReport.php`
```php
<?php

namespace App\Jobs;

use App\Models\User;
use App\Services\ReportGenerationService;
use App\Mail\MonthlyFinancialReport;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use Illuminate\Support\Facades\Mail;
use Carbon\Carbon;

class GenerateMonthlyReport implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    protected $user;
    protected $month;
    protected $year;

    public function __construct(User $user, int $month = null, int $year = null)
    {
        $this->user = $user;
        $this->month = $month ?? Carbon::now()->subMonth()->month;
        $this->year = $year ?? Carbon::now()->subMonth()->year;
    }

    public function handle(ReportGenerationService $reportService)
    {
        try {
            // Generate comprehensive monthly report
            $reportData = $reportService->generateMonthlyReport($this->user, $this->month, $this->year);
            
            // Create PDF report
            $pdfPath = $reportService->createPDFReport($this->user, $reportData, 'monthly');
            
            // Send email with report
            Mail::to($this->user->email)->send(
                new MonthlyFinancialReport($this->user, $reportData, $pdfPath)
            );
            
            // Store report in user's private storage
            $reportService->storeUserReport($this->user, $pdfPath, 'monthly', $this->month, $this->year);
            
        } catch (\Exception $e) {
            logger()->error('Failed to generate monthly report', [
                'user_id' => $this->user->id,
                'month' => $this->month,
                'year' => $this->year,
                'error' => $e->getMessage()
            ]);
            
            throw $e;
        }
    }
}
```

### 📁 Models

#### `User.php`
```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable implements MustVerifyEmail
{
    use HasApiTokens, HasFactory, Notifiable;

    protected $fillable = [
        'name',
        'email',
        'password',
        'timezone',
        'currency',
        'date_format',
        'notifications_enabled',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    protected $casts = [
        'email_verified_at' => 'datetime',
        'notifications_enabled' => 'boolean',
    ];

    // Relationships
    public function incomes()
    {
        return $this->hasMany(Income::class);
    }

    public function expenses()
    {
        return $this->hasMany(Expense::class);
    }

    public function assets()
    {
        return $this->hasMany(Asset::class);
    }

    public function liabilities()
    {
        return $this->hasMany(Liability::class);
    }

    public function goals()
    {
        return $this->hasMany(Goal::class);
    }

    public function budgets()
    {
        return $this->hasMany(Budget::class);
    }

    public function accounts()
    {
        return $this->hasMany(Account::class);
    }

    public function transactions()
    {
        return $this->hasMany(Transaction::class);
    }

    public function financialMetrics()
    {
        return $this->hasMany(FinancialMetric::class);
    }

    // Calculated Properties
    public function getNetWorthAttribute()
    {
        $totalAssets = $this->assets()->sum('current_value');
        $totalLiabilities = $this->liabilities()->sum('current_balance');
        
        return $totalAssets - $totalLiabilities;
    }

    public function getMonthlyIncomeAttribute()
    {
        return $this->incomes()
            ->whereMonth('received_date', now()->month)
            ->whereYear('received_date', now()->year)
            ->sum('amount');
    }

    public function getMonthlyExpensesAttribute()
    {
        return $this->expenses()
            ->whereMonth('expense_date', now()->month)
            ->whereYear('expense_date', now()->year)
            ->sum('amount');
    }

    public function getSavingsRateAttribute()
    {
        $income = $this->monthly_income;
        $expenses = $this->monthly_expenses;
        
        if ($income <= 0) {
            return 0;
        }
        
        return round((($income - $expenses) / $income) * 100, 2);
    }
}
```

#### `Asset.php`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Asset extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'user_id',
        'category_id',
        'name',
        'type',
        'purchase_price',
        'current_value',
        'currency',
        'purchase_date',
        'quantity',
        'symbol',
        'description',
        'annual_return',
        'last_valuation_date',
        'auto_update_value',
        'metadata',
    ];

    protected $casts = [
        'purchase_date' => 'date',
        'last_valuation_date' => 'date',
        'auto_update_value' => 'boolean',
        'metadata' => 'array',
        'purchase_price' => 'decimal:2',
        'current_value' => 'decimal:2',
        'quantity' => 'decimal:6',
        'annual_return' => 'decimal:4',
    ];

    // Relationships
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function transactions()
    {
        return $this->morphMany(Transaction::class, 'transactionable');
    }

    // Accessors
    public function getTotalReturnAttribute()
    {
        return $this->current_value - $this->purchase_price;
    }

    public function getReturnPercentageAttribute()
    {
        if ($this->purchase_price <= 0) {
            return 0;
        }
        
        return round((($this->current_value - $this->purchase_price) / $this->purchase_price) * 100, 2);
    }

    public function getDaysHeldAttribute()
    {
        return $this->purchase_date->diffInDays(now());
    }

    public function getAnnualizedReturnAttribute()
    {
        $daysHeld = $this->days_held;
        if ($daysHeld < 1 || $this->purchase_price <= 0) {
            return 0;
        }

        $totalReturn = $this->total_return / $this->purchase_price;
        $yearsHeld = $daysHeld / 365;
        
        return round((pow(1 + $totalReturn, 1 / $yearsHeld) - 1) * 100, 2);
    }

    // Scopes
    public function scopeByType($query, $type)
    {
        return $query->where('type', $type);
    }

    public function scopeAutoUpdate($query)
    {
        return $query->where('auto_update_value', true);
    }

    public function scopeNeedsValuation($query)
    {
        return $query->where('last_valuation_date', '<', now()->subDay());
    }
}
```

This Laravel-specific structure provides a robust foundation for building a comprehensive personal finance management system with modern PHP practices and Laravel's powerful features.
```

This Laravel-specific structure provides a robust foundation for building a comprehensive personal finance management system with modern PHP practices and Laravel's powerful features.