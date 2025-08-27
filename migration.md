# Laravel Database Migrations - Personal Finance Management System (Single User)

## 📊 Single User Migration Strategy

### Key Changes for Single User Application:
- **No User Table** - Remove user authentication requirements
- **No Foreign User Keys** - Direct relationships between entities
- **SQLite Optimization** - Optimized for local SQLite database
- **Simplified Security** - Remove user-based access controls
- **Local File Storage** - File paths for local document storage

## 🗂️ Migration Files (Single User)

### 1. Foundation Tables

#### `2024_01_01_000000_create_categories_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateCategoriesTable extends Migration
{
    public function up()
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('slug')->unique();
            $table->text('description')->nullable();
            $table->string('type')->default('expense'); // expense, income, asset, liability
            $table->string('icon')->nullable();
            $table->string('color', 7)->default('#6B7280');
            $table->unsignedBigInteger('parent_id')->nullable();
            $table->boolean('is_active')->default(true);
            $table->integer('sort_order')->default(0);
            $table->timestamps();

            $table->foreign('parent_id')->references('id')->on('categories')->onDelete('cascade');
            $table->index(['type', 'is_active']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('categories');
    }
}
```

#### `2024_01_02_000000_create_accounts_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateAccountsTable extends Migration
{
    public function up()
    {
        Schema::create('accounts', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('type'); // checking, savings, investment, credit_card, loan
            $table->string('institution')->nullable();
            $table->string('account_number')->nullable();
            $table->decimal('balance', 15, 2)->default(0);
            $table->string('currency', 3)->default('USD');
            $table->decimal('interest_rate', 5, 4)->nullable();
            $table->boolean('is_active')->default(true);
            $table->json('metadata')->nullable(); // Store additional account info
            $table->timestamps();

            $table->index(['type']);
            $table->index(['is_active']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('accounts');
    }
}
```

### 2. Income & Expense Tables

#### `2024_01_03_000000_create_incomes_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateIncomesTable extends Migration
{
    public function up()
    {
        Schema::create('incomes', function (Blueprint $table) {
            $table->id();
            $table->foreignId('category_id')->constrained()->onDelete('restrict');
            $table->foreignId('account_id')->nullable()->constrained()->onDelete('set null');
            $table->string('source'); // Salary, Business, Investment, etc.
            $table->decimal('amount', 15, 2);
            $table->string('currency', 3)->default('USD');
            $table->date('received_date');
            $table->text('description')->nullable();
            $table->boolean('is_recurring')->default(false);
            $table->string('frequency')->nullable(); // monthly, weekly, yearly
            $table->date('next_occurrence')->nullable();
            $table->decimal('tax_amount', 15, 2)->nullable();
            $table->boolean('is_taxable')->default(true);
            $table->json('metadata')->nullable();
            $table->timestamps();

            $table->index(['received_date']);
            $table->index(['category_id']);
            $table->index(['is_recurring', 'next_occurrence']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('incomes');
    }
}
```

#### `2024_01_04_000000_create_expenses_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateExpensesTable extends Migration
{
    public function up()
    {
        Schema::create('expenses', function (Blueprint $table) {
            $table->id();
            $table->foreignId('category_id')->constrained()->onDelete('restrict');
            $table->foreignId('account_id')->nullable()->constrained()->onDelete('set null');
            $table->decimal('amount', 15, 2);
            $table->string('currency', 3)->default('USD');
            $table->date('expense_date');
            $table->string('merchant')->nullable();
            $table->text('description')->nullable();
            $table->string('payment_method')->nullable(); // cash, card, transfer
            $table->boolean('is_recurring')->default(false);
            $table->string('frequency')->nullable(); // monthly, weekly, yearly
            $table->date('next_occurrence')->nullable();
            $table->string('receipt_path')->nullable();
            $table->boolean('is_business_expense')->default(false);
            $table->decimal('tax_deductible_amount', 15, 2)->nullable();
            $table->json('metadata')->nullable();
            $table->timestamps();

            $table->index(['expense_date']);
            $table->index(['category_id']);
            $table->index(['is_recurring', 'next_occurrence']);
            $table->index(['merchant']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('expenses');
    }
}
```

### 3. Asset Management Tables

#### `2024_01_05_000000_create_assets_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateAssetsTable extends Migration
{
    public function up()
    {
        Schema::create('assets', function (Blueprint $table) {
            $table->id();
            $table->foreignId('category_id')->constrained()->onDelete('restrict');
            $table->string('name');
            $table->string('type'); // real_estate, stocks, bonds, crypto, vehicle, etc.
            $table->decimal('purchase_price', 15, 2);
            $table->decimal('current_value', 15, 2);
            $table->string('currency', 3)->default('USD');
            $table->date('purchase_date');
            $table->decimal('quantity', 15, 6)->default(1); // For stocks, crypto
            $table->string('symbol')->nullable(); // Stock/Crypto symbol
            $table->text('description')->nullable();
            $table->decimal('annual_return', 5, 4)->nullable();
            $table->date('last_valuation_date');
            $table->boolean('auto_update_value')->default(false);
            $table->json('metadata')->nullable(); // Store additional asset info
            $table->timestamps();

            $table->index(['type']);
            $table->index(['symbol']);
            $table->index(['last_valuation_date']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('assets');
    }
}
```

#### `2024_01_06_000000_create_liabilities_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateLiabilitiesTable extends Migration
{
    public function up()
    {
        Schema::create('liabilities', function (Blueprint $table) {
            $table->id();
            $table->foreignId('category_id')->constrained()->onDelete('restrict');
            $table->string('name');
            $table->string('type'); // mortgage, auto_loan, credit_card, personal_loan, student_loan
            $table->decimal('original_amount', 15, 2);
            $table->decimal('current_balance', 15, 2);
            $table->string('currency', 3)->default('USD');
            $table->decimal('interest_rate', 5, 4);
            $table->decimal('minimum_payment', 15, 2);
            $table->date('start_date');
            $table->date('due_date')->nullable();
            $table->integer('term_months')->nullable();
            $table->string('lender')->nullable();
            $table->text('description')->nullable();
            $table->boolean('is_active')->default(true);
            $table->json('metadata')->nullable();
            $table->timestamps();

            $table->index(['type']);
            $table->index(['due_date']);
            $table->index(['is_active']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('liabilities');
    }
}
```

### 4. Goal & Budget Management

#### `2024_01_07_000000_create_goals_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateGoalsTable extends Migration
{
    public function up()
    {
        Schema::create('goals', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->text('description')->nullable();
            $table->string('type'); // savings, debt_payoff, investment, purchase
            $table->decimal('target_amount', 15, 2);
            $table->decimal('current_amount', 15, 2)->default(0);
            $table->string('currency', 3)->default('USD');
            $table->date('target_date');
            $table->date('start_date');
            $table->string('status')->default('active'); // active, completed, paused, cancelled
            $table->decimal('monthly_contribution', 15, 2)->nullable();
            $table->string('priority')->default('medium'); // high, medium, low
            $table->json('milestones')->nullable(); // Array of milestone percentages
            $table->json('metadata')->nullable();
            $table->timestamps();

            $table->index(['status']);
            $table->index(['target_date']);
            $table->index(['priority']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('goals');
    }
}
```

#### `2024_01_08_000000_create_budgets_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateBudgetsTable extends Migration
{
    public function up()
    {
        Schema::create('budgets', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->text('description')->nullable();
            $table->string('period'); // monthly, yearly, weekly
            $table->date('start_date');
            $table->date('end_date');
            $table->decimal('total_income', 15, 2)->default(0);
            $table->decimal('total_budgeted', 15, 2)->default(0);
            $table->decimal('total_spent', 15, 2)->default(0);
            $table->string('currency', 3)->default('USD');
            $table->boolean('is_active')->default(true);
            $table->json('metadata')->nullable();
            $table->timestamps();

            $table->index(['period']);
            $table->index(['is_active']);
            $table->index(['start_date', 'end_date']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('budgets');
    }
}
```

#### `2024_01_09_000000_create_budget_categories_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateBudgetCategoriesTable extends Migration
{
    public function up()
    {
        Schema::create('budget_categories', function (Blueprint $table) {
            $table->id();
            $table->foreignId('budget_id')->constrained()->onDelete('cascade');
            $table->foreignId('category_id')->constrained()->onDelete('cascade');
            $table->decimal('budgeted_amount', 15, 2);
            $table->decimal('spent_amount', 15, 2)->default(0);
            $table->decimal('remaining_amount', 15, 2)->default(0);
            $table->boolean('alert_when_exceeded')->default(true);
            $table->decimal('alert_threshold_percentage', 5, 2)->default(80.00);
            $table->timestamps();

            $table->unique(['budget_id', 'category_id']);
            $table->index(['budget_id']);
            $table->index(['category_id']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('budget_categories');
    }
}
```

### 5. Transaction & Audit Tables

#### `2024_01_10_000000_create_transactions_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateTransactionsTable extends Migration
{
    public function up()
    {
        Schema::create('transactions', function (Blueprint $table) {
            $table->id();
            $table->morphs('transactionable'); // Polymorphic relation
            $table->foreignId('account_id')->nullable()->constrained()->onDelete('set null');
            $table->string('type'); // income, expense, transfer, adjustment
            $table->decimal('amount', 15, 2);
            $table->string('currency', 3)->default('USD');
            $table->date('transaction_date');
            $table->text('description')->nullable();
            $table->string('reference')->nullable(); // Bank reference, check number
            $table->boolean('is_reconciled')->default(false);
            $table->timestamp('reconciled_at')->nullable();
            $table->json('metadata')->nullable();
            $table->timestamps();

            $table->index(['transaction_date']);
            $table->index(['transactionable_type', 'transactionable_id']);
            $table->index(['account_id']);
            $table->index(['is_reconciled']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('transactions');
    }
}
```

#### `2024_01_11_000000_create_financial_metrics_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateFinancialMetricsTable extends Migration
{
    public function up()
    {
        Schema::create('financial_metrics', function (Blueprint $table) {
            $table->id();
            $table->string('metric_type'); // net_worth, savings_rate, debt_ratio, etc.
            $table->decimal('value', 15, 4);
            $table->string('currency', 3)->default('USD');
            $table->date('calculation_date');
            $table->string('period'); // daily, weekly, monthly, yearly
            $table->json('components')->nullable(); // Breakdown of calculation
            $table->timestamps();

            $table->index(['metric_type']);
            $table->index(['calculation_date']);
            $table->unique(['metric_type', 'calculation_date', 'period']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('financial_metrics');
    }
}
```

### 6. Supporting Tables

#### `2024_01_12_000000_create_recurring_transactions_table.php`
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateRecurringTransactionsTable extends Migration
{
    public function up()
    {
        Schema::create('recurring_transactions', function (Blueprint $table) {
            $table->id();
            $table->morphs('source'); // Links to income/expense template
            $table->string('frequency'); // daily, weekly, monthly, yearly
            $table->integer('frequency_value')->default(1); // Every X frequency
            $table->date('start_date');
            $table->date('end_date')->nullable();
            $table->date('next_occurrence');
            $table->date('last_processed')->nullable();
            $table->boolean('is_active')->default(true);
            $table->integer('occurrences_count')->default(0);
            $table->integer('max_occurrences')->nullable();
            $table->timestamps();

            $table->index(['next_occurrence']);
            $table->index(['is_active']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('recurring_transactions');
    }
}
```

## 🚀 Migration Execution Commands

### Running Migrations
```bash
# Run all pending migrations
php artisan migrate

# Run migrations with seed data
php artisan migrate --seed

# Rollback last batch of migrations
php artisan migrate:rollback

# Rollback all migrations
php artisan migrate:reset

# Refresh all migrations (rollback and re-run)
php artisan migrate:refresh

# Refresh with seeding
php artisan migrate:refresh --seed
```

### Creating Additional Migrations
```bash
# Create new migration
php artisan make:migration create_table_name

# Create migration with model
php artisan make:model ModelName -m

# Create migration for modifying existing table
php artisan make:migration add_column_to_table_name --table=table_name
```

## 🌱 Database Seeders

### `DatabaseSeeder.php`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run()
    {
        $this->call([
            CategorySeeder::class,
            UserSeeder::class,
            SampleDataSeeder::class,
        ]);
    }
}
```

### `CategorySeeder.php`
```php
<?php

namespace Database\Seeders;

use App\Models\Category;
use Illuminate\Database\Seeder;

class CategorySeeder extends Seeder
{
    public function run()
    {
        $categories = [
            // Expense Categories
            ['name' => 'Housing', 'type' => 'expense', 'icon' => 'home', 'color' => '#3B82F6'],
            ['name' => 'Transportation', 'type' => 'expense', 'icon' => 'car', 'color' => '#10B981'],
            ['name' => 'Food & Dining', 'type' => 'expense', 'icon' => 'utensils', 'color' => '#F59E0B'],
            ['name' => 'Healthcare', 'type' => 'expense', 'icon' => 'heart', 'color' => '#EF4444'],
            ['name' => 'Entertainment', 'type' => 'expense', 'icon' => 'film', 'color' => '#8B5CF6'],
            
            // Income Categories
            ['name' => 'Salary', 'type' => 'income', 'icon' => 'briefcase', 'color' => '#059669'],
            ['name' => 'Business Income', 'type' => 'income', 'icon' => 'trending-up', 'color' => '#0D9488'],
            ['name' => 'Investment Income', 'type' => 'income', 'icon' => 'chart-line', 'color' => '#7C3AED'],
            
            // Asset Categories
            ['name' => 'Real Estate', 'type' => 'asset', 'icon' => 'building', 'color' => '#DC2626'],
            ['name' => 'Investments', 'type' => 'asset', 'icon' => 'chart-pie', 'color' => '#7C2D12'],
            ['name' => 'Vehicles', 'type' => 'asset', 'icon' => 'truck', 'color' => '#92400E'],
        ];

        foreach ($categories as $category) {
            Category::create(array_merge($category, [
                'slug' => \Illuminate\Support\Str::slug($category['name']),
                'created_at' => now(),
                'updated_at' => now(),
            ]));
        }
    }
}
```

## 🔧 Database Configuration

### `.env` Configuration
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=personal_finance
DB_USERNAME=root
DB_PASSWORD=

# For production, use stronger settings
DB_CHARSET=utf8mb4
DB_COLLATION=utf8mb4_unicode_ci
```

### Database Performance Optimization
```sql
-- Add composite indexes for common queries
CREATE INDEX idx_user_date_type ON transactions(user_id, transaction_date, type);
CREATE INDEX idx_user_category_date ON expenses(user_id, category_id, expense_date);
CREATE INDEX idx_user_goal_status ON goals(user_id, status, target_date);

-- Add full-text search for descriptions
ALTER TABLE expenses ADD FULLTEXT(description);
ALTER TABLE incomes ADD FULLTEXT(description);
```

This comprehensive migration strategy ensures proper database structure, relationships, and performance optimization for the personal finance management system.