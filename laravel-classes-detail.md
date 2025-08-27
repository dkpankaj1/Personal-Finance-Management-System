# Laravel Classes - Personal Finance Management System (Single User)

## 🎯 Single User Application Overview

#### `BudgetService.php`
```php
<?php

namespace App\Services;

use App\Models\{Budget, BudgetCategory, Category, Expense};
use Carbon\Carbon;

class BudgetService
{
    public function createMonthlyBudget(array $categories, float $totalIncome): Budget
    {
        $startDate = Carbon::now()->startOfMonth();
        $endDate = Carbon::now()->endOfMonth();
        
        $budget = Budget::create([
            'name' => 'Monthly Budget - ' . $startDate->format('M Y'),
            'period' => 'monthly',
            'start_date' => $startDate,
            'end_date' => $endDate,
            'total_income' => $totalIncome,
            'total_budgeted' => array_sum(array_column($categories, 'amount')),
            'is_active' => true,
        ]);

        foreach ($categories as $categoryData) {
            BudgetCategory::create([
                'budget_id' => $budget->id,
                'category_id' => $categoryData['category_id'],
                'budgeted_amount' => $categoryData['amount'],
                'alert_threshold_percentage' => $categoryData['alert_threshold'] ?? 80,
                'alert_when_exceeded' => $categoryData['alert_enabled'] ?? true,
            ]);
        }

        return $budget->fresh(['budgetCategories']);
    }

    public function updateBudgetProgress()
    {
        $activeBudgets = Budget::active()->with('budgetCategories')->get();
        
        foreach ($activeBudgets as $budget) {
            $budget->updateSpentAmounts();
            $budget->checkBudgetAlerts();
        }
    }

    public function getBudgetVarianceReport(Budget $budget): array
    {
        $report = [];
        
        foreach ($budget->budgetCategories as $budgetCategory) {
            $variance = $budgetCategory->budgeted_amount - $budgetCategory->spent_amount;
            $variancePercentage = $budgetCategory->budgeted_amount > 0 
                ? ($variance / $budgetCategory->budgeted_amount) * 100 
                : 0;

            $report[] = [
                'category' => $budgetCategory->category->name,
                'budgeted' => $budgetCategory->budgeted_amount,
                'spent' => $budgetCategory->spent_amount,
                'variance' => $variance,
                'variance_percentage' => round($variancePercentage, 2),
                'status' => $variance >= 0 ? 'under' : 'over',
            ];
        }

        return $report;
    }
}
```

#### `NotificationService.php`
```php
<?php

namespace App\Services;

use App\Models\{Bill, Goal, Budget, Account, Liability};
use Carbon\Carbon;

class NotificationService
{
    public function getUpcomingBills(int $days = 7): array
    {
        return Bill::where('due_date', '<=', Carbon::now()->addDays($days))
                  ->where('status', 'pending')
                  ->orderBy('due_date')
                  ->get()
                  ->map(function ($bill) {
                      return [
                          'type' => 'bill_due',
                          'title' => "Bill Due: {$bill->name}",
                          'message' => "Amount: {$bill->formatted_amount}, Due: {$bill->due_date->format('M j, Y')}",
                          'priority' => $bill->due_date->isPast() ? 'high' : 'medium',
                          'data' => $bill,
                      ];
                  })
                  ->toArray();
    }

    public function getGoalMilestones(): array
    {
        return Goal::active()
                  ->get()
                  ->filter(function ($goal) {
                      return $goal->progress_percentage >= 25 && 
                             $goal->progress_percentage % 25 == 0;
                  })
                  ->map(function ($goal) {
                      return [
                          'type' => 'goal_milestone',
                          'title' => "Goal Milestone Reached",
                          'message' => "{$goal->name} is {$goal->progress_percentage}% complete!",
                          'priority' => 'medium',
                          'data' => $goal,
                      ];
                  })
                  ->toArray();
    }

    public function getBudgetAlerts(): array
    {
        $alerts = [];
        $currentBudget = Budget::current()->first();
        
        if ($currentBudget && $currentBudget->budget_utilization > 80) {
            $alerts[] = [
                'type' => 'budget_warning',
                'title' => 'Budget Alert',
                'message' => "You've spent {$currentBudget->budget_utilization}% of your monthly budget",
                'priority' => $currentBudget->budget_utilization > 100 ? 'high' : 'medium',
                'data' => $currentBudget,
            ];
        }

        return $alerts;
    }

    public function getLowBalanceAlerts(float $threshold = 100): array
    {
        return Account::where('current_balance', '<', $threshold)
                     ->where('type', '!=', 'credit_card')
                     ->get()
                     ->map(function ($account) {
                         return [
                             'type' => 'low_balance',
                             'title' => 'Low Account Balance',
                             'message' => "{$account->name} balance is {$account->formatted_balance}",
                             'priority' => 'high',
                             'data' => $account,
                         ];
                     })
                     ->toArray();
    }
}
```

---

## 🔧 Jobs

#### `ProcessRecurringTransactions.php`
```php
<?php

namespace App\Jobs;

use App\Models\{Income, Expense, Bill, Goal};
use App\Services\FinancialCalculatorService;
use Carbon\Carbon;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class ProcessRecurringTransactions implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function handle(FinancialCalculatorService $calculator)
    {
        $this->processRecurringIncomes($calculator);
        $this->processRecurringExpenses($calculator);
        $this->processRecurringBills($calculator);
        $this->processGoalContributions($calculator);
    }

    private function processRecurringIncomes(FinancialCalculatorService $calculator)
    {
        $recurringIncomes = Income::where('is_recurring', true)
                                 ->where('next_occurrence_date', '<=', Carbon::now())
                                 ->get();

        foreach ($recurringIncomes as $income) {
            // Create new income record
            Income::create([
                'source' => $income->source,
                'amount' => $income->amount,
                'currency' => $income->currency,
                'received_date' => $income->next_occurrence_date,
                'category_id' => $income->category_id,
                'account_id' => $income->account_id,
                'description' => $income->description . ' (Auto-generated)',
                'is_recurring' => false,
                'parent_recurring_id' => $income->id,
            ]);

            // Update account balance
            $income->account->increment('current_balance', $income->amount);

            // Calculate next occurrence
            $nextDate = $calculator->calculateNextOccurrence(
                $income->next_occurrence_date, 
                $income->frequency
            );
            
            $income->update(['next_occurrence_date' => $nextDate]);
        }
    }

    private function processRecurringExpenses(FinancialCalculatorService $calculator)
    {
        $recurringExpenses = Expense::where('is_recurring', true)
                                   ->where('next_occurrence_date', '<=', Carbon::now())
                                   ->get();

        foreach ($recurringExpenses as $expense) {
            // Create new expense record
            Expense::create([
                'description' => $expense->description . ' (Auto-generated)',
                'amount' => $expense->amount,
                'currency' => $expense->currency,
                'expense_date' => $expense->next_occurrence_date,
                'category_id' => $expense->category_id,
                'account_id' => $expense->account_id,
                'is_recurring' => false,
                'parent_recurring_id' => $expense->id,
            ]);

            // Update account balance
            $expense->account->decrement('current_balance', $expense->amount);

            // Calculate next occurrence
            $nextDate = $calculator->calculateNextOccurrence(
                $expense->next_occurrence_date, 
                $expense->frequency
            );
            
            $expense->update(['next_occurrence_date' => $nextDate]);
        }
    }

    private function processRecurringBills(FinancialCalculatorService $calculator)
    {
        $recurringBills = Bill::where('is_recurring', true)
                             ->where('next_due_date', '<=', Carbon::now())
                             ->get();

        foreach ($recurringBills as $bill) {
            // Create new bill instance
            Bill::create([
                'name' => $bill->name,
                'amount' => $bill->amount,
                'currency' => $bill->currency,
                'due_date' => $bill->next_due_date,
                'category_id' => $bill->category_id,
                'account_id' => $bill->account_id,
                'status' => 'pending',
                'is_recurring' => false,
                'parent_recurring_id' => $bill->id,
            ]);

            // Calculate next due date
            $nextDate = $calculator->calculateNextOccurrence(
                $bill->next_due_date, 
                $bill->frequency
            );
            
            $bill->update(['next_due_date' => $nextDate]);
        }
    }

    private function processGoalContributions(FinancialCalculatorService $calculator)
    {
        $activeGoals = Goal::active()
                          ->where('monthly_contribution', '>', 0)
                          ->whereDate('last_contribution_date', '<', Carbon::now()->startOfMonth())
                          ->get();

        foreach ($activeGoals as $goal) {
            $goal->addProgress(
                $goal->monthly_contribution, 
                'Automatic monthly contribution'
            );
            
            $goal->update(['last_contribution_date' => Carbon::now()]);
        }
    }
}
```

#### `GenerateFinancialReports.php`
```php
<?php

namespace App\Jobs;

use App\Services\{FinancialCalculatorService, ReportService};
use Carbon\Carbon;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class GenerateFinancialReports implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    protected $reportType;
    protected $period;

    public function __construct(string $reportType = 'monthly', Carbon $period = null)
    {
        $this->reportType = $reportType;
        $this->period = $period ?? Carbon::now();
    }

    public function handle(FinancialCalculatorService $calculator, ReportService $reportService)
    {
        switch ($this->reportType) {
            case 'monthly':
                $reportService->generateMonthlyReport($this->period);
                break;
            case 'quarterly':
                $reportService->generateQuarterlyReport($this->period);
                break;
            case 'annual':
                $reportService->generateAnnualReport($this->period);
                break;
            case 'net_worth':
                $reportService->generateNetWorthReport();
                break;
        }
    }
}
```

---

## 👂 Listeners

#### `UpdateAccountBalance.php`
```php
<?php

namespace App\Listeners;

use App\Events\{TransactionCreated, TransactionUpdated, TransactionDeleted};

class UpdateAccountBalance
{
    public function handleCreated(TransactionCreated $event)
    {
        $transaction = $event->transaction;
        $account = $transaction->account;

        if ($transaction instanceof \App\Models\Income) {
            $account->increment('current_balance', $transaction->amount);
        } elseif ($transaction instanceof \App\Models\Expense) {
            $account->decrement('current_balance', $transaction->amount);
        }
    }

    public function handleUpdated(TransactionUpdated $event)
    {
        $transaction = $event->transaction;
        $original = $event->original;
        $account = $transaction->account;

        // Reverse original transaction
        if ($transaction instanceof \App\Models\Income) {
            $account->decrement('current_balance', $original['amount']);
            $account->increment('current_balance', $transaction->amount);
        } elseif ($transaction instanceof \App\Models\Expense) {
            $account->increment('current_balance', $original['amount']);
            $account->decrement('current_balance', $transaction->amount);
        }
    }

    public function handleDeleted(TransactionDeleted $event)
    {
        $transaction = $event->transaction;
        $account = $transaction->account;

        // Reverse the transaction
        if ($transaction instanceof \App\Models\Income) {
            $account->decrement('current_balance', $transaction->amount);
        } elseif ($transaction instanceof \App\Models\Expense) {
            $account->increment('current_balance', $transaction->amount);
        }
    }
}
```

#### `SendFinancialNotifications.php`
```php
<?php

namespace App\Listeners;

use App\Events\{BudgetThresholdReached, GoalMilestoneReached, BillDue};
use App\Services\NotificationService;

class SendFinancialNotifications
{
    protected $notificationService;

    public function __construct(NotificationService $notificationService)
    {
        $this->notificationService = $notificationService;
    }

    public function handleBudgetThreshold(BudgetThresholdReached $event)
    {
        // Could integrate with desktop notifications, email, etc.
        logger()->info("Budget threshold reached: {$event->category->name} - {$event->utilizationPercentage}%");
    }

    public function handleGoalMilestone(GoalMilestoneReached $event)
    {
        logger()->info("Goal milestone: {$event->goal->name} reached {$event->milestonePercentage}%");
    }

    public function handleBillDue(BillDue $event)
    {
        logger()->info("Bill due: {$event->bill->name} - Amount: {$event->bill->amount}");
    }
}
```

---

## 🎯 Observers

#### `TransactionObserver.php`
```php
<?php

namespace App\Observers;

use App\Models\Transaction;
use App\Jobs\UpdateFinancialMetrics;

class TransactionObserver
{
    public function created(Transaction $transaction)
    {
        UpdateFinancialMetrics::dispatch();
    }

    public function updated(Transaction $transaction)
    {
        UpdateFinancialMetrics::dispatch();
    }

    public function deleted(Transaction $transaction)
    {
        UpdateFinancialMetrics::dispatch();
    }
}
```

---

## 📊 Export Classes

#### `FinancialDataExporter.php`
```php
<?php

namespace App\Exports;

use App\Models\{Income, Expense, Asset, Liability};
use Maatwebsite\Excel\Concerns\FromCollection;
use Maatwebsite\Excel\Concerns\WithHeadings;
use Maatwebsite\Excel\Concerns\WithMapping;
use Carbon\Carbon;

class FinancialDataExporter implements FromCollection, WithHeadings, WithMapping
{
    protected $startDate;
    protected $endDate;
    protected $dataType;

    public function __construct(string $dataType, Carbon $startDate, Carbon $endDate)
    {
        $this->dataType = $dataType;
        $this->startDate = $startDate;
        $this->endDate = $endDate;
    }

    public function collection()
    {
        return match($this->dataType) {
            'income' => Income::whereBetween('received_date', [$this->startDate, $this->endDate])->get(),
            'expenses' => Expense::whereBetween('expense_date', [$this->startDate, $this->endDate])->get(),
            'assets' => Asset::all(),
            'liabilities' => Liability::all(),
            default => collect()
        };
    }

    public function headings(): array
    {
        return match($this->dataType) {
            'income' => ['Date', 'Source', 'Amount', 'Currency', 'Category', 'Account'],
            'expenses' => ['Date', 'Description', 'Amount', 'Currency', 'Category', 'Account'],
            'assets' => ['Name', 'Type', 'Current Value', 'Purchase Price', 'Return %'],
            'liabilities' => ['Name', 'Type', 'Current Balance', 'Interest Rate', 'Minimum Payment'],
            default => []
        };
    }

    public function map($row): array
    {
        return match($this->dataType) {
            'income' => [
                $row->received_date->format('Y-m-d'),
                $row->source,
                $row->amount,
                $row->currency,
                $row->category->name ?? '',
                $row->account->name ?? '',
            ],
            'expenses' => [
                $row->expense_date->format('Y-m-d'),
                $row->description,
                $row->amount,
                $row->currency,
                $row->category->name ?? '',
                $row->account->name ?? '',
            ],
            'assets' => [
                $row->name,
                $row->type,
                $row->current_value,
                $row->purchase_price,
                $row->return_percentage,
            ],
            'liabilities' => [
                $row->name,
                $row->type,
                $row->current_balance,
                $row->interest_rate,
                $row->minimum_payment,
            ],
            default => []
        };
    }
}
```

---

## 🔐 Middleware

#### `ValidateFinancialData.php`
```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class ValidateFinancialData
{
    public function handle(Request $request, Closure $next)
    {
        // Validate currency formats
        if ($request->has('amount') && !is_numeric($request->amount)) {
            return response()->json(['error' => 'Invalid amount format'], 422);
        }

        // Validate date formats
        if ($request->has('date') && !strtotime($request->date)) {
            return response()->json(['error' => 'Invalid date format'], 422);
        }

        return $next($request);
    }
}
```

*This comprehensive documentation provides detailed implementations for a single-user personal finance Laravel application with over 50 specialized classes optimized for individual financial management and wealth building.*
- No user authentication/registration system needed
- All data belongs to the single application user
- Simplified security model
- Focus on personal financial tracking and analysis
- Optimized for desktop/personal use

---

## 📁 App Directory Classes

### 🔧 Console/Commands

#### `GenerateFinancialReport.php`
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Services\ReportGenerationService;
use Carbon\Carbon;

class GenerateFinancialReport extends Command
{
    protected $signature = 'finance:generate-report {--type=monthly} {--month=} {--year=} {--save}';
    protected $description = 'Generate financial reports for personal finance tracking';

    public function handle(ReportGenerationService $reportService)
    {
        $type = $this->option('type');
        $month = $this->option('month') ?? Carbon::now()->month;
        $year = $this->option('year') ?? Carbon::now()->year;
        $save = $this->option('save');

        $this->info("Generating {$type} financial report for {$month}/{$year}...");

        try {
            $report = $reportService->generateReport($type, $month, $year);
            
            $this->displayReportSummary($report);
            
            if ($save) {
                $filePath = $reportService->saveReportToPDF($report, $type, $month, $year);
                $this->info("Report saved to: {$filePath}");
            }
            
        } catch (\Exception $e) {
            $this->error("Failed to generate report: {$e->getMessage()}");
        }
    }

    private function displayReportSummary($report)
    {
        $this->table(
            ['Metric', 'Value'],
            [
                ['Total Income', '$' . number_format($report['total_income'], 2)],
                ['Total Expenses', '$' . number_format($report['total_expenses'], 2)],
                ['Net Worth', '$' . number_format($report['net_worth'], 2)],
                ['Savings Rate', $report['savings_rate'] . '%'],
                ['Top Expense Category', $report['top_expense_category']],
            ]
        );
    }
}
```

#### `ProcessRecurringTransactions.php`
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\Income;
use App\Models\Expense;
use App\Services\FinancialCalculatorService;
use Carbon\Carbon;

class ProcessRecurringTransactions extends Command
{
    protected $signature = 'finance:process-recurring {--dry-run}';
    protected $description = 'Process all recurring income and expense transactions';

    public function handle(FinancialCalculatorService $calculator)
    {
        $dryRun = $this->option('dry-run');
        $today = Carbon::today();
        
        $this->info('Processing recurring transactions for ' . $today->toDateString());
        
        // Process recurring income
        $recurringIncomes = Income::where('is_recurring', true)
            ->where('next_occurrence', '<=', $today)
            ->get();
            
        $this->info("Found {$recurringIncomes->count()} recurring income items to process");
        
        foreach ($recurringIncomes as $income) {
            if (!$dryRun) {
                $this->createRecurringIncome($income, $calculator);
            }
            $this->line("- {$income->source}: \${$income->amount}");
        }

        // Process recurring expenses
        $recurringExpenses = Expense::where('is_recurring', true)
            ->where('next_occurrence', '<=', $today)
            ->get();
            
        $this->info("Found {$recurringExpenses->count()} recurring expense items to process");
        
        foreach ($recurringExpenses as $expense) {
            if (!$dryRun) {
                $this->createRecurringExpense($expense, $calculator);
            }
            $this->line("- {$expense->description}: \${$expense->amount}");
        }

        if ($dryRun) {
            $this->warn('DRY RUN: No transactions were actually created');
        } else {
            $this->info('All recurring transactions processed successfully!');
        }
    }

    private function createRecurringIncome($originalIncome, $calculator)
    {
        $newIncome = Income::create([
            'source' => $originalIncome->source,
            'amount' => $originalIncome->amount,
            'currency' => $originalIncome->currency,
            'received_date' => $originalIncome->next_occurrence,
            'description' => $originalIncome->description . ' (Auto-generated)',
            'category_id' => $originalIncome->category_id,
            'account_id' => $originalIncome->account_id,
            'is_recurring' => false,
            'is_taxable' => $originalIncome->is_taxable,
            'tax_amount' => $originalIncome->tax_amount,
        ]);

        // Update next occurrence
        $originalIncome->update([
            'next_occurrence' => $calculator->calculateNextOccurrence(
                $originalIncome->next_occurrence,
                $originalIncome->frequency
            )
        ]);

        return $newIncome;
    }

    private function createRecurringExpense($originalExpense, $calculator)
    {
        $newExpense = Expense::create([
            'amount' => $originalExpense->amount,
            'currency' => $originalExpense->currency,
            'expense_date' => $originalExpense->next_occurrence,
            'description' => $originalExpense->description . ' (Auto-generated)',
            'merchant' => $originalExpense->merchant,
            'category_id' => $originalExpense->category_id,
            'account_id' => $originalExpense->account_id,
            'payment_method' => $originalExpense->payment_method,
            'is_recurring' => false,
            'is_business_expense' => $originalExpense->is_business_expense,
        ]);

        // Update next occurrence
        $originalExpense->update([
            'next_occurrence' => $calculator->calculateNextOccurrence(
                $originalExpense->next_occurrence,
                $originalExpense->frequency
            )
        ]);

        return $newExpense;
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
use Carbon\Carbon;

class UpdateAssetValues extends Command
{
    protected $signature = 'finance:update-assets {--force} {--asset=}';
    protected $description = 'Update asset values from external APIs or manual calculations';

    public function handle(AssetValuationService $valuationService)
    {
        $force = $this->option('force');
        $assetId = $this->option('asset');
        
        $query = Asset::where('auto_update_value', true);
        
        if ($assetId) {
            $query->where('id', $assetId);
        }
        
        if (!$force) {
            $query->where('last_valuation_date', '<', Carbon::yesterday());
        }
        
        $assets = $query->get();
        
        $this->info("Updating {$assets->count()} assets...");
        
        $updated = 0;
        $failed = 0;
        
        foreach ($assets as $asset) {
            try {
                $oldValue = $asset->current_value;
                $newValue = $valuationService->updateAssetValue($asset);
                $change = $newValue - $oldValue;
                $changePercent = $oldValue > 0 ? (($change / $oldValue) * 100) : 0;
                
                $this->line(sprintf(
                    "✓ %s: $%s → $%s (%+.2f%%)",
                    $asset->name,
                    number_format($oldValue, 2),
                    number_format($newValue, 2),
                    $changePercent
                ));
                
                $updated++;
                
            } catch (\Exception $e) {
                $this->error("✗ Failed to update {$asset->name}: {$e->getMessage()}");
                $failed++;
            }
        }
        
        $this->info("Update complete: {$updated} updated, {$failed} failed");
    }
}
```

#### `BackupFinancialData.php`
```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Services\BackupService;
use Carbon\Carbon;

class BackupFinancialData extends Command
{
    protected $signature = 'finance:backup {--compress} {--encrypt}';
    protected $description = 'Create backup of all financial data';

    public function handle(BackupService $backupService)
    {
        $compress = $this->option('compress');
        $encrypt = $this->option('encrypt');
        
        $this->info('Starting financial data backup...');
        
        try {
            $backupPath = $backupService->createFullBackup([
                'compress' => $compress,
                'encrypt' => $encrypt,
                'timestamp' => Carbon::now()
            ]);
            
            $this->info("Backup created successfully: {$backupPath}");
            
            // Show backup statistics
            $stats = $backupService->getBackupStats($backupPath);
            $this->table(
                ['Item', 'Count'],
                [
                    ['Income Records', $stats['income_count']],
                    ['Expense Records', $stats['expense_count']],
                    ['Asset Records', $stats['asset_count']],
                    ['Goal Records', $stats['goal_count']],
                    ['File Size', $stats['file_size']],
                ]
            );
            
        } catch (\Exception $e) {
            $this->error("Backup failed: {$e->getMessage()}");
            return 1;
        }
        
        return 0;
    }
}
```

### 📧 Events

#### `BudgetThresholdReached.php`
```php
<?php

namespace App\Events;

use App\Models\Budget;
use App\Models\Category;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class BudgetThresholdReached
{
    use Dispatchable, SerializesModels;

    public Budget $budget;
    public Category $category;
    public float $currentAmount;
    public float $budgetedAmount;
    public float $thresholdPercentage;
    public string $severity; // 'warning', 'danger', 'critical'

    public function __construct(Budget $budget, Category $category, float $currentAmount, float $budgetedAmount, float $thresholdPercentage)
    {
        $this->budget = $budget;
        $this->category = $category;
        $this->currentAmount = $currentAmount;
        $this->budgetedAmount = $budgetedAmount;
        $this->thresholdPercentage = $thresholdPercentage;
        $this->severity = $this->determineSeverity($thresholdPercentage);
    }

    private function determineSeverity(float $percentage): string
    {
        if ($percentage >= 100) {
            return 'critical';
        } elseif ($percentage >= 90) {
            return 'danger';
        } else {
            return 'warning';
        }
    }

    public function getNotificationMessage(): string
    {
        $percentage = round($this->thresholdPercentage, 1);
        
        return "Budget Alert: You've spent {$percentage}% of your {$this->category->name} budget 
                (\${$this->currentAmount} of \${$this->budgetedAmount})";
    }
}
```

#### `GoalMilestoneReached.php`
```php
<?php

namespace App\Events;

use App\Models\Goal;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class GoalMilestoneReached
{
    use Dispatchable, SerializesModels;

    public Goal $goal;
    public float $milestonePercentage;
    public float $previousAmount;
    public float $currentAmount;
    public bool $isCompleted;

    public function __construct(Goal $goal, float $milestonePercentage, float $previousAmount, float $currentAmount)
    {
        $this->goal = $goal;
        $this->milestonePercentage = $milestonePercentage;
        $this->previousAmount = $previousAmount;
        $this->currentAmount = $currentAmount;
        $this->isCompleted = $currentAmount >= $goal->target_amount;
    }

    public function getNotificationMessage(): string
    {
        if ($this->isCompleted) {
            return "🎉 Congratulations! You've achieved your goal: {$this->goal->name}!";
        }
        
        return "🎯 Milestone reached! You've achieved {$this->milestonePercentage}% of your {$this->goal->name} goal!";
    }

    public function getCelebrationLevel(): string
    {
        if ($this->isCompleted) {
            return 'celebration';
        } elseif ($this->milestonePercentage >= 75) {
            return 'major';
        } elseif ($this->milestonePercentage >= 50) {
            return 'moderate';
        } else {
            return 'minor';
        }
    }
}
```

#### `NetWorthMilestone.php`
```php
<?php

namespace App\Events;

use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class NetWorthMilestone
{
    use Dispatchable, SerializesModels;

    public float $currentNetWorth;
    public float $previousNetWorth;
    public string $milestoneType; // 'positive', 'milestone_100k', 'milestone_250k', etc.
    public array $breakdown;

    public function __construct(float $currentNetWorth, float $previousNetWorth, array $breakdown = [])
    {
        $this->currentNetWorth = $currentNetWorth;
        $this->previousNetWorth = $previousNetWorth;
        $this->breakdown = $breakdown;
        $this->milestoneType = $this->determineMilestoneType($currentNetWorth, $previousNetWorth);
    }

    private function determineMilestoneType(float $current, float $previous): string
    {
        // Check if just turned positive
        if ($previous <= 0 && $current > 0) {
            return 'positive';
        }

        // Check major milestones
        $milestones = [1000000, 500000, 250000, 100000, 50000, 25000, 10000];
        
        foreach ($milestones as $milestone) {
            if ($current >= $milestone && $previous < $milestone) {
                return 'milestone_' . ($milestone / 1000) . 'k';
            }
        }

        return 'growth';
    }

    public function getNotificationMessage(): string
    {
        return match($this->milestoneType) {
            'positive' => '🎉 Congratulations! Your net worth is now positive!',
            'milestone_10k' => '🎯 Milestone achieved: $10,000 net worth!',
            'milestone_25k' => '💎 Amazing! You\'ve reached $25,000 net worth!',
            'milestone_50k' => '🚀 Fantastic! $50,000 net worth milestone reached!',
            'milestone_100k' => '👑 Incredible! You\'ve achieved $100,000 net worth!',
            'milestone_250k' => '💰 Outstanding! Quarter million net worth achieved!',
            'milestone_500k' => '🏆 Exceptional! Half million net worth milestone!',
            'milestone_1000k' => '🎆 MILLIONAIRE STATUS ACHIEVED! 🎆',
            default => 'Your net worth has grown to $' . number_format($this->currentNetWorth, 2),
        };
    }
}
```

### ⚠️ Exceptions

#### `InsufficientFundsException.php`
```php
<?php

namespace App\Exceptions;

use Exception;

class InsufficientFundsException extends Exception
{
    protected float $availableBalance;
    protected float $requestedAmount;
    protected ?string $accountName;

    public function __construct(float $availableBalance, float $requestedAmount, ?string $accountName = null, string $message = null)
    {
        $this->availableBalance = $availableBalance;
        $this->requestedAmount = $requestedAmount;
        $this->accountName = $accountName;
        
        $message = $message ?: $this->generateDefaultMessage();
        
        parent::__construct($message);
    }

    private function generateDefaultMessage(): string
    {
        $accountInfo = $this->accountName ? " in {$this->accountName}" : '';
        
        return "Insufficient funds{$accountInfo}. " .
               "Available: \${$this->availableBalance}, " .
               "Requested: \${$this->requestedAmount}, " .
               "Shortfall: \$" . ($this->requestedAmount - $this->availableBalance);
    }

    public function getAvailableBalance(): float
    {
        return $this->availableBalance;
    }

    public function getRequestedAmount(): float
    {
        return $this->requestedAmount;
    }

    public function getShortfall(): float
    {
        return max(0, $this->requestedAmount - $this->availableBalance);
    }

    public function getAccountName(): ?string
    {
        return $this->accountName;
    }

    public function render($request)
    {
        return response()->json([
            'error' => 'Insufficient funds',
            'message' => $this->getMessage(),
            'available_balance' => $this->availableBalance,
            'requested_amount' => $this->requestedAmount,
            'shortfall' => $this->getShortfall(),
            'account_name' => $this->accountName,
        ], 400);
    }
}
```

#### `InvalidFinancialDataException.php`
```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Support\MessageBag;

class InvalidFinancialDataException extends Exception
{
    protected array $invalidData;
    protected MessageBag $validationErrors;
    protected string $dataType;

    public function __construct(array $invalidData, $validationErrors = [], string $dataType = 'financial', string $message = null)
    {
        $this->invalidData = $invalidData;
        $this->validationErrors = $validationErrors instanceof MessageBag ? $validationErrors : new MessageBag($validationErrors);
        $this->dataType = $dataType;
        
        $message = $message ?: "Invalid {$dataType} data provided";
        
        parent::__construct($message);
    }

    public function getInvalidData(): array
    {
        return $this->invalidData;
    }

    public function getValidationErrors(): MessageBag
    {
        return $this->validationErrors;
    }

    public function getDataType(): string
    {
        return $this->dataType;
    }

    public function render($request)
    {
        return response()->json([
            'error' => 'Invalid financial data',
            'message' => $this->getMessage(),
            'data_type' => $this->dataType,
            'validation_errors' => $this->validationErrors->toArray(),
            'invalid_data' => $this->invalidData,
        ], 422);
    }
}
```

### 🎮 Http/Controllers

#### `DashboardController.php`
```php
<?php

namespace App\Http\Controllers;

use App\Services\FinancialCalculatorService;
use App\Services\DashboardService;
use App\Models\{Income, Expense, Asset, Liability, Goal, Budget};
use Carbon\Carbon;
use Illuminate\Http\Request;

class DashboardController extends Controller
{
    protected FinancialCalculatorService $calculator;
    protected DashboardService $dashboard;

    public function __construct(FinancialCalculatorService $calculator, DashboardService $dashboard)
    {
        $this->calculator = $calculator;
        $this->dashboard = $dashboard;
    }

    public function index()
    {
        $dashboardData = $this->dashboard->getDashboardData();
        
        return view('dashboard.index', $dashboardData);
    }

    public function api()
    {
        return response()->json($this->dashboard->getDashboardData());
    }

    public function getFinancialOverview()
    {
        $overview = [
            'net_worth' => $this->calculator->calculateNetWorth(),
            'monthly_income' => $this->calculator->getMonthlyIncome(),
            'monthly_expenses' => $this->calculator->getMonthlyExpenses(),
            'savings_rate' => $this->calculator->getSavingsRate(),
            'emergency_fund_months' => $this->calculator->getEmergencyFundMonths(),
            'debt_to_income_ratio' => $this->calculator->getDebtToIncomeRatio(),
        ];

        return response()->json($overview);
    }

    public function getRecentTransactions(Request $request)
    {
        $limit = $request->input('limit', 10);
        
        $recentIncomes = Income::with('category')
            ->orderBy('received_date', 'desc')
            ->limit($limit)
            ->get()
            ->map(function($income) {
                return [
                    'type' => 'income',
                    'date' => $income->received_date,
                    'description' => $income->source,
                    'amount' => $income->amount,
                    'category' => $income->category->name,
                    'category_color' => $income->category->color,
                ];
            });

        $recentExpenses = Expense::with('category')
            ->orderBy('expense_date', 'desc')
            ->limit($limit)
            ->get()
            ->map(function($expense) {
                return [
                    'type' => 'expense',
                    'date' => $expense->expense_date,
                    'description' => $expense->description,
                    'amount' => $expense->amount,
                    'category' => $expense->category->name,
                    'category_color' => $expense->category->color,
                ];
            });

        $allTransactions = $recentIncomes->concat($recentExpenses)
            ->sortByDesc('date')
            ->take($limit)
            ->values();

        return response()->json($allTransactions);
    }

    public function getNetWorthTrend(Request $request)
    {
        $months = $request->input('months', 12);
        $trend = $this->calculator->getNetWorthTrend($months);
        
        return response()->json($trend);
    }

    public function getCashFlowAnalysis(Request $request)
    {
        $year = $request->input('year', Carbon::now()->year);
        $analysis = $this->calculator->getCashFlowAnalysis($year);
        
        return response()->json($analysis);
    }

    public function getGoalProgress()
    {
        $goals = Goal::where('status', 'active')
            ->orderBy('target_date')
            ->get()
            ->map(function($goal) {
                return [
                    'id' => $goal->id,
                    'name' => $goal->name,
                    'target_amount' => $goal->target_amount,
                    'current_amount' => $goal->current_amount,
                    'progress_percentage' => $goal->progress_percentage,
                    'target_date' => $goal->target_date,
                    'days_remaining' => $goal->target_date->diffInDays(Carbon::now()),
                    'on_track' => $goal->is_on_track,
                    'priority' => $goal->priority,
                ];
            });

        return response()->json($goals);
    }

    public function getBudgetStatus()
    {
        $currentBudget = Budget::where('is_active', true)
            ->where('start_date', '<=', Carbon::now())
            ->where('end_date', '>=', Carbon::now())
            ->first();

        if (!$currentBudget) {
            return response()->json(['message' => 'No active budget found'], 404);
        }

        $budgetStatus = $this->calculator->getBudgetStatus($currentBudget);
        
        return response()->json($budgetStatus);
    }

    public function getAssetAllocation()
    {
        $allocation = Asset::selectRaw('
            type,
            SUM(current_value) as total_value,
            COUNT(*) as count
        ')
        ->groupBy('type')
        ->get();

        $totalValue = $allocation->sum('total_value');
        
        $allocationWithPercentages = $allocation->map(function($item) use ($totalValue) {
            return [
                'type' => $item->type,
                'type_label' => ucfirst(str_replace('_', ' ', $item->type)),
                'total_value' => $item->total_value,
                'count' => $item->count,
                'percentage' => $totalValue > 0 ? round(($item->total_value / $totalValue) * 100, 2) : 0,
            ];
        });

        return response()->json([
            'allocation' => $allocationWithPercentages,
            'total_value' => $totalValue,
        ]);
    }

    public function getFinancialInsights()
    {
        $insights = $this->dashboard->generateFinancialInsights();
        
        return response()->json($insights);
    }
}
```

#### `IncomeController.php`
```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\StoreIncomeRequest;
use App\Models\{Income, Category, Account};
use App\Services\FinancialCalculatorService;
use Illuminate\Http\Request;
use Carbon\Carbon;

class IncomeController extends Controller
{
    protected FinancialCalculatorService $calculator;

    public function __construct(FinancialCalculatorService $calculator)
    {
        $this->calculator = $calculator;
    }

    public function index(Request $request)
    {
        $incomes = Income::with(['category', 'account'])
            ->when($request->category_id, function ($query, $categoryId) {
                return $query->where('category_id', $categoryId);
            })
            ->when($request->year, function ($query, $year) {
                return $query->whereYear('received_date', $year);
            })
            ->when($request->month, function ($query, $month) {
                return $query->whereMonth('received_date', $month);
            })
            ->when($request->search, function ($query, $search) {
                return $query->where(function ($q) use ($search) {
                    $q->where('source', 'like', "%{$search}%")
                      ->orWhere('description', 'like', "%{$search}%");
                });
            })
            ->orderBy('received_date', 'desc')
            ->paginate(20);

        $categories = Category::where('type', 'income')->get();
        $accounts = Account::all();
        
        $summary = $this->getIncomeSummary($request);

        if ($request->wantsJson()) {
            return response()->json([
                'incomes' => $incomes,
                'summary' => $summary,
                'categories' => $categories,
                'accounts' => $accounts,
            ]);
        }

        return view('income.index', compact('incomes', 'categories', 'accounts', 'summary'));
    }

    public function create()
    {
        $categories = Category::where('type', 'income')->get();
        $accounts = Account::all();
        
        return view('income.create', compact('categories', 'accounts'));
    }

    public function store(StoreIncomeRequest $request)
    {
        $income = Income::create($request->validated());

        // Update account balance if specified
        if ($income->account_id) {
            $this->calculator->updateAccountBalance($income->account_id);
        }

        // Check if this creates any goal progress
        $this->calculator->checkGoalProgress();

        if ($request->wantsJson()) {
            return response()->json([
                'message' => 'Income added successfully',
                'income' => $income->load(['category', 'account']),
            ], 201);
        }

        return redirect()->route('income.index')
            ->with('success', 'Income added successfully');
    }

    public function show(Income $income)
    {
        $income->load(['category', 'account']);
        
        if (request()->wantsJson()) {
            return response()->json($income);
        }
        
        return view('income.show', compact('income'));
    }

    public function edit(Income $income)
    {
        $categories = Category::where('type', 'income')->get();
        $accounts = Account::all();
        
        return view('income.edit', compact('income', 'categories', 'accounts'));
    }

    public function update(StoreIncomeRequest $request, Income $income)
    {
        $oldAccountId = $income->account_id;
        $oldAmount = $income->amount;
        
        $income->update($request->validated());

        // Update account balances if needed
        if ($oldAccountId && $oldAccountId !== $income->account_id) {
            $this->calculator->updateAccountBalance($oldAccountId);
        }
        if ($income->account_id) {
            $this->calculator->updateAccountBalance($income->account_id);
        }

        if ($request->wantsJson()) {
            return response()->json([
                'message' => 'Income updated successfully',
                'income' => $income->load(['category', 'account']),
            ]);
        }

        return redirect()->route('income.index')
            ->with('success', 'Income updated successfully');
    }

    public function destroy(Income $income)
    {
        $accountId = $income->account_id;
        $income->delete();

        // Update account balance if needed
        if ($accountId) {
            $this->calculator->updateAccountBalance($accountId);
        }

        if (request()->wantsJson()) {
            return response()->json(['message' => 'Income deleted successfully']);
        }

        return redirect()->route('income.index')
            ->with('success', 'Income deleted successfully');
    }

    public function summary(Request $request)
    {
        $summary = $this->getIncomeSummary($request);
        
        return response()->json($summary);
    }

    public function trends(Request $request)
    {
        $months = $request->input('months', 12);
        
        $trends = Income::selectRaw('
            DATE_FORMAT(received_date, "%Y-%m") as month,
            SUM(amount) as total,
            COUNT(*) as count,
            AVG(amount) as average
        ')
        ->where('received_date', '>=', Carbon::now()->subMonths($months))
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
        $year = $request->input('year', Carbon::now()->year);
        $month = $request->input('month');

        $query = Income::join('categories', 'incomes.category_id', '=', 'categories.id')
            ->selectRaw('
                categories.id,
                categories.name,
                categories.color,
                SUM(incomes.amount) as total,
                COUNT(incomes.id) as count,
                AVG(incomes.amount) as average
            ')
            ->whereYear('incomes.received_date', $year);

        if ($month) {
            $query->whereMonth('incomes.received_date', $month);
        }

        $breakdown = $query->groupBy('categories.id', 'categories.name', 'categories.color')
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
                'year' => $year,
                'month' => $month,
            ],
        ]);
    }

    private function getIncomeSummary(Request $request)
    {
        $year = $request->input('year', Carbon::now()->year);
        $month = $request->input('month');

        $query = Income::whereYear('received_date', $year);
        
        if ($month) {
            $query->whereMonth('received_date', $month);
        }

        $currentPeriodTotal = $query->sum('amount');
        $currentPeriodCount = $query->count();
        $currentPeriodAverage = $currentPeriodCount > 0 ? $currentPeriodTotal / $currentPeriodCount : 0;

        // Previous period comparison
        $previousQuery = Income::where('received_date', '<', $query->getModel()->getTable() . '.received_date');
        if ($month) {
            $previousDate = Carbon::create($year, $month, 1)->subMonth();
            $previousQuery->whereYear('received_date', $previousDate->year)
                         ->whereMonth('received_date', $previousDate->month);
        } else {
            $previousQuery->whereYear('received_date', $year - 1);
        }

        $previousPeriodTotal = $previousQuery->sum('amount');

        return [
            'current_period_total' => $currentPeriodTotal,
            'current_period_count' => $currentPeriodCount,
            'current_period_average' => $currentPeriodAverage,
            'previous_period_total' => $previousPeriodTotal,
            'growth_amount' => $currentPeriodTotal - $previousPeriodTotal,
            'growth_percentage' => $previousPeriodTotal > 0 
                ? round((($currentPeriodTotal - $previousPeriodTotal) / $previousPeriodTotal) * 100, 2) 
                : 0,
        ];
    }
}
```

---

## 🏗️ Models

#### `Income.php`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Income extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'source',
        'amount',
        'currency',
        'received_date',
        'description',
        'category_id',
        'account_id',
        'is_recurring',
        'frequency',
        'next_occurrence',
        'is_taxable',
        'tax_amount',
        'metadata',
    ];

    protected $casts = [
        'received_date' => 'date',
        'next_occurrence' => 'date',
        'is_recurring' => 'boolean',
        'is_taxable' => 'boolean',
        'amount' => 'decimal:2',
        'tax_amount' => 'decimal:2',
        'metadata' => 'array',
    ];

    // Relationships
    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function account()
    {
        return $this->belongsTo(Account::class);
    }

    public function transactions()
    {
        return $this->morphMany(Transaction::class, 'transactionable');
    }

    // Accessors
    public function getNetAmountAttribute()
    {
        return $this->amount - ($this->tax_amount ?? 0);
    }

    public function getFormattedAmountAttribute()
    {
        return '$' . number_format($this->amount, 2);
    }

    public function getRecurrenceStatusAttribute()
    {
        if (!$this->is_recurring) {
            return 'One-time';
        }

        return ucfirst($this->frequency);
    }

    // Scopes
    public function scopeRecurring($query)
    {
        return $query->where('is_recurring', true);
    }

    public function scopeThisMonth($query)
    {
        return $query->whereMonth('received_date', now()->month)
                    ->whereYear('received_date', now()->year);
    }

    public function scopeThisYear($query)
    {
        return $query->whereYear('received_date', now()->year);
    }

    public function scopeByCategory($query, $categoryId)
    {
        return $query->where('category_id', $categoryId);
    }

    public function scopeTaxable($query)
    {
        return $query->where('is_taxable', true);
    }

    // Methods
    public function createTransaction()
    {
        return $this->transactions()->create([
            'account_id' => $this->account_id,
            'type' => 'income',
            'amount' => $this->amount,
            'transaction_date' => $this->received_date,
            'description' => $this->source,
        ]);
    }

    public function updateNextOccurrence()
    {
        if (!$this->is_recurring || !$this->frequency) {
            return false;
        }

        $this->next_occurrence = match($this->frequency) {
            'daily' => $this->next_occurrence->addDay(),
            'weekly' => $this->next_occurrence->addWeek(),
            'monthly' => $this->next_occurrence->addMonth(),
            'yearly' => $this->next_occurrence->addYear(),
            default => $this->next_occurrence->addMonth()
        };

        return $this->save();
    }
}
```

#### `Expense.php`
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Expense extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = [
        'amount',
        'currency',
        'expense_date',
        'description',
        'merchant',
        'category_id',
        'account_id',
        'payment_method',
        'is_recurring',
        'frequency',
        'next_occurrence',
        'is_business_expense',
        'tax_deductible_amount',
        'receipt_path',
        'metadata',
    ];

    protected $casts = [
        'expense_date' => 'date',
        'next_occurrence' => 'date',
        'is_recurring' => 'boolean',
        'is_business_expense' => 'boolean',
        'amount' => 'decimal:2',
        'tax_deductible_amount' => 'decimal:2',
        'metadata' => 'array',
    ];

    // Relationships
    public function category()
    {
        return $this->belongsTo(Category::class);
    }

    public function account()
    {
        return $this->belongsTo(Account::class);
    }

    public function transactions()
    {
        return $this->morphMany(Transaction::class, 'transactionable');
    }

    // Accessors
    public function getFormattedAmountAttribute()
    {
        return '$' . number_format($this->amount, 2);
    }

    public function getReceiptUrlAttribute()
    {
        return $this->receipt_path ? asset('storage/' . $this->receipt_path) : null;
    }

    public function getPersonalAmountAttribute()
    {
        return $this->amount - ($this->tax_deductible_amount ?? 0);
    }

    public function getRecurrenceStatusAttribute()
    {
        if (!$this->is_recurring) {
            return 'One-time';
        }

        return ucfirst($this->frequency);
    }

    // Scopes
    public function scopeRecurring($query)
    {
        return $query->where('is_recurring', true);
    }

    public function scopeThisMonth($query)
    {
        return $query->whereMonth('expense_date', now()->month)
                    ->whereYear('expense_date', now()->year);
    }

    public function scopeThisYear($query)
    {
        return $query->whereYear('expense_date', now()->year);
    }

    public function scopeByCategory($query, $categoryId)
    {
        return $query->where('category_id', $categoryId);
    }

    public function scopeBusinessExpenses($query)
    {
        return $query->where('is_business_expense', true);
    }

    public function scopePersonalExpenses($query)
    {
        return $query->where('is_business_expense', false);
    }

    public function scopeWithReceipts($query)
    {
        return $query->whereNotNull('receipt_path');
    }

    // Methods
    public function createTransaction()
    {
        return $this->transactions()->create([
            'account_id' => $this->account_id,
            'type' => 'expense',
            'amount' => $this->amount,
            'transaction_date' => $this->expense_date,
            'description' => $this->description,
        ]);
    }

    public function updateNextOccurrence()
    {
        if (!$this->is_recurring || !$this->frequency) {
            return false;
        }

        $this->next_occurrence = match($this->frequency) {
            'daily' => $this->next_occurrence->addDay(),
            'weekly' => $this->next_occurrence->addWeek(),
            'monthly' => $this->next_occurrence->addMonth(),
            'yearly' => $this->next_occurrence->addYear(),
            default => $this->next_occurrence->addMonth()
        };

        return $this->save();
    }

    public function uploadReceipt($file)
    {
        $path = $file->store('receipts', 'public');
        $this->receipt_path = $path;
        return $this->save();
    }
}
```

---

*This documentation continues with all remaining Laravel classes...*
