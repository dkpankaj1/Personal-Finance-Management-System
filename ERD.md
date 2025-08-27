# 🗄️ Entity Relationship Diagram (ERD) - Personal Finance Management System

## 🎯 Overview
This document presents the complete Entity Relationship Diagram for the single-user personal finance management system, showing all entities, attributes, and relationships optimized for individual wealth building and financial tracking.

---

## 📊 Complete ERD - Conceptual Model

```mermaid
erDiagram
    %% Core Financial Entities
    ACCOUNTS {
        bigint id PK
        string name
        string type
        string account_number
        decimal current_balance
        decimal credit_limit
        string currency
        string bank_name
        boolean is_active
        json metadata
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    CATEGORIES {
        bigint id PK
        string name
        string type
        string color
        string icon
        bigint parent_id FK
        boolean is_active
        text description
        timestamp created_at
        timestamp updated_at
    }

    INCOMES {
        bigint id PK
        string source
        decimal amount
        string currency
        date received_date
        bigint category_id FK
        bigint account_id FK
        text description
        boolean is_recurring
        string frequency
        date next_occurrence_date
        bigint parent_recurring_id FK
        json metadata
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    EXPENSES {
        bigint id PK
        bigint category_id FK
        bigint account_id FK
        decimal amount
        string currency
        date expense_date
        string merchant
        text description
        string payment_method
        boolean is_recurring
        string frequency
        date next_occurrence
        string receipt_path
        boolean is_business_expense
        decimal tax_deductible_amount
        json metadata
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    %% Investment & Asset Management
    ASSETS {
        bigint id PK
        bigint category_id FK
        string name
        string type
        decimal purchase_price
        decimal current_value
        string currency
        date purchase_date
        decimal quantity
        string symbol
        text description
        decimal annual_return
        date last_valuation_date
        boolean auto_update_value
        json metadata
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    LIABILITIES {
        bigint id PK
        bigint category_id FK
        string name
        string type
        decimal original_amount
        decimal current_balance
        string currency
        decimal interest_rate
        decimal minimum_payment
        date start_date
        date due_date
        integer term_months
        string lender
        text description
        boolean is_active
        json metadata
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    %% Goal & Budget Management
    GOALS {
        bigint id PK
        string name
        text description
        string type
        decimal target_amount
        decimal current_amount
        string currency
        date target_date
        date start_date
        string status
        decimal monthly_contribution
        string priority
        json milestones
        date last_contribution_date
        json metadata
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    GOAL_CONTRIBUTIONS {
        bigint id PK
        bigint goal_id FK
        decimal amount
        string currency
        date contribution_date
        text description
        string source
        json metadata
        timestamp created_at
        timestamp updated_at
    }

    BUDGETS {
        bigint id PK
        string name
        text description
        string period
        date start_date
        date end_date
        decimal total_income
        decimal total_budgeted
        decimal total_spent
        string currency
        boolean is_active
        json metadata
        timestamp created_at
        timestamp updated_at
    }

    BUDGET_CATEGORIES {
        bigint id PK
        bigint budget_id FK
        bigint category_id FK
        decimal budgeted_amount
        decimal spent_amount
        decimal remaining_amount
        decimal alert_threshold_percentage
        boolean alert_when_exceeded
        json metadata
        timestamp created_at
        timestamp updated_at
    }

    %% Transaction Management
    TRANSACTIONS {
        bigint id PK
        string transactionable_type
        bigint transactionable_id
        bigint account_id FK
        string type
        decimal amount
        string currency
        date transaction_date
        text description
        string reference
        boolean is_reconciled
        timestamp reconciled_at
        json metadata
        timestamp created_at
        timestamp updated_at
    }

    RECURRING_TRANSACTIONS {
        bigint id PK
        string source_type
        bigint source_id
        string frequency
        integer frequency_value
        date start_date
        date end_date
        date next_occurrence
        date last_processed
        boolean is_active
        integer occurrences_count
        integer max_occurrences
        timestamp created_at
        timestamp updated_at
    }

    %% Bills & Payments
    BILLS {
        bigint id PK
        string name
        decimal amount
        string currency
        date due_date
        bigint category_id FK
        bigint account_id FK
        string status
        text description
        boolean is_recurring
        string frequency
        date next_due_date
        bigint parent_recurring_id FK
        json metadata
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    %% Analytics & Reporting
    FINANCIAL_METRICS {
        bigint id PK
        string metric_type
        decimal value
        string currency
        date calculation_date
        string period
        json components
        timestamp created_at
        timestamp updated_at
    }

    %% Account Reconciliation
    ACCOUNT_RECONCILIATIONS {
        bigint id PK
        bigint account_id FK
        date reconciliation_date
        decimal statement_balance
        decimal system_balance
        decimal difference
        string status
        text notes
        json reconciled_transactions
        timestamp created_at
        timestamp updated_at
    }

    %% Investment Tracking
    ASSET_VALUATIONS {
        bigint id PK
        bigint asset_id FK
        decimal value
        string currency
        date valuation_date
        string source
        text notes
        timestamp created_at
        timestamp updated_at
    }

    DIVIDEND_PAYMENTS {
        bigint id PK
        bigint asset_id FK
        decimal amount
        string currency
        date payment_date
        decimal dividend_per_share
        decimal shares_held
        string type
        timestamp created_at
        timestamp updated_at
    }

    %% Debt Management
    LIABILITY_PAYMENTS {
        bigint id PK
        bigint liability_id FK
        decimal payment_amount
        decimal principal_amount
        decimal interest_amount
        date payment_date
        bigint account_id FK
        text description
        timestamp created_at
        timestamp updated_at
    }

    %% Transfer Management
    TRANSFERS {
        bigint id PK
        bigint from_account_id FK
        bigint to_account_id FK
        decimal amount
        string currency
        date transfer_date
        text description
        decimal fee_amount
        string status
        timestamp created_at
        timestamp updated_at
    }

    %% Relationships - Core Entities
    CATEGORIES ||--o{ CATEGORIES : "parent-child"
    CATEGORIES ||--o{ INCOMES : "categorizes"
    CATEGORIES ||--o{ EXPENSES : "categorizes"
    CATEGORIES ||--o{ ASSETS : "categorizes"
    CATEGORIES ||--o{ LIABILITIES : "categorizes"
    CATEGORIES ||--o{ BILLS : "categorizes"
    CATEGORIES ||--o{ BUDGET_CATEGORIES : "allocated-to"

    ACCOUNTS ||--o{ INCOMES : "received-in"
    ACCOUNTS ||--o{ EXPENSES : "paid-from"
    ACCOUNTS ||--o{ BILLS : "paid-from"
    ACCOUNTS ||--o{ TRANSACTIONS : "recorded-in"
    ACCOUNTS ||--o{ ACCOUNT_RECONCILIATIONS : "reconciled"
    ACCOUNTS ||--o{ LIABILITY_PAYMENTS : "paid-from"
    ACCOUNTS ||--o{ TRANSFERS : "from-account"
    ACCOUNTS ||--o{ TRANSFERS : "to-account"

    %% Income & Expense Relationships
    INCOMES ||--o{ INCOMES : "recurring-template"
    EXPENSES ||--o{ EXPENSES : "recurring-template"
    BILLS ||--o{ BILLS : "recurring-template"

    %% Investment Relationships
    ASSETS ||--o{ ASSET_VALUATIONS : "valued"
    ASSETS ||--o{ DIVIDEND_PAYMENTS : "generates"
    ASSETS ||--o{ TRANSACTIONS : "polymorphic"

    %% Debt Relationships
    LIABILITIES ||--o{ LIABILITY_PAYMENTS : "payments"
    LIABILITIES ||--o{ TRANSACTIONS : "polymorphic"

    %% Goal Relationships
    GOALS ||--o{ GOAL_CONTRIBUTIONS : "progress"
    GOALS ||--o{ TRANSACTIONS : "polymorphic"

    %% Budget Relationships
    BUDGETS ||--o{ BUDGET_CATEGORIES : "contains"

    %% Transaction Polymorphic Relationships
    INCOMES ||--o{ TRANSACTIONS : "polymorphic"
    EXPENSES ||--o{ TRANSACTIONS : "polymorphic"

    %% Recurring Transaction Relationships
    INCOMES ||--o{ RECURRING_TRANSACTIONS : "source"
    EXPENSES ||--o{ RECURRING_TRANSACTIONS : "source"
    BILLS ||--o{ RECURRING_TRANSACTIONS : "source"
```

---

## 🏗️ Entity Definitions

### 📊 **Core Financial Entities**

#### **ACCOUNTS**
- **Purpose**: Bank accounts, credit cards, investment accounts, cash
- **Key Attributes**: 
  - `current_balance`: Real-time account balance
  - `credit_limit`: For credit accounts
  - `type`: checking, savings, credit_card, investment, cash
- **Business Rules**: 
  - Active accounts participate in transactions
  - Balance updates automatically with transactions

#### **CATEGORIES**
- **Purpose**: Hierarchical organization of income/expense types
- **Key Attributes**:
  - `parent_id`: Self-referencing for subcategories
  - `type`: income, expense, asset, liability
  - `color`, `icon`: UI customization
- **Business Rules**:
  - Support unlimited hierarchy levels
  - Each transaction must have a category

### 💰 **Transaction Entities**

#### **INCOMES**
- **Purpose**: All income sources and earnings
- **Key Attributes**:
  - `source`: Employer, freelance, investment, etc.
  - `is_recurring`: Automatic processing flag
  - `frequency`: daily, weekly, monthly, yearly
- **Business Rules**:
  - Must have associated account for deposit
  - Recurring incomes auto-generate new records

#### **EXPENSES**
- **Purpose**: All spending and expenditures
- **Key Attributes**:
  - `merchant`: Where money was spent
  - `payment_method`: cash, card, transfer
  - `receipt_path`: File storage for receipts
- **Business Rules**:
  - Must reduce account balance
  - Can be marked as business expense for tax purposes

### 📈 **Investment Entities**

#### **ASSETS**
- **Purpose**: Investment portfolio and valuable assets
- **Key Attributes**:
  - `type`: stock, bond, mutual_fund, etf, real_estate, crypto
  - `symbol`: Ticker symbol for automatic updates
  - `quantity`: Number of shares/units
  - `current_value`: Current market value
- **Business Rules**:
  - Automatic valuation updates when enabled
  - Performance calculations based on purchase vs current price

#### **ASSET_VALUATIONS**
- **Purpose**: Historical asset value tracking
- **Key Attributes**:
  - `source`: manual, api, market_data
  - `valuation_date`: When value was recorded
- **Business Rules**:
  - Creates historical price charts
  - Enables ROI calculations over time

### 💳 **Debt Management Entities**

#### **LIABILITIES**
- **Purpose**: All debts, loans, and credit obligations
- **Key Attributes**:
  - `type`: mortgage, auto_loan, credit_card, personal_loan
  - `interest_rate`: Annual percentage rate
  - `minimum_payment`: Required monthly payment
- **Business Rules**:
  - Balance decreases with payments
  - Interest calculations for payoff planning

#### **LIABILITY_PAYMENTS**
- **Purpose**: Detailed payment tracking with principal/interest split
- **Key Attributes**:
  - `principal_amount`: Debt reduction portion
  - `interest_amount`: Interest paid
- **Business Rules**:
  - Principal reduces liability balance
  - Enables amortization schedule tracking

### 🎯 **Planning Entities**

#### **GOALS**
- **Purpose**: Financial objectives and savings targets
- **Key Attributes**:
  - `type`: savings, debt_payoff, investment, emergency_fund
  - `target_amount`: Goal amount to achieve
  - `monthly_contribution`: Automatic contribution amount
  - `milestones`: Percentage checkpoints for celebrations
- **Business Rules**:
  - Progress auto-calculated from contributions
  - Status changes to 'completed' when target reached

#### **BUDGETS**
- **Purpose**: Spending control and financial planning
- **Key Attributes**:
  - `period`: weekly, monthly, quarterly, yearly
  - `total_budgeted`: Sum of all category allocations
  - `total_spent`: Actual spending tracked
- **Business Rules**:
  - One active budget per period
  - Variance tracking against actual expenses

---

## 🔗 Key Relationships

### **One-to-Many Relationships**
- **Categories → Transactions**: Each transaction has one category
- **Accounts → Transactions**: Each transaction affects one account
- **Goals → Contributions**: Goal progress tracked through contributions
- **Assets → Valuations**: Historical price tracking

### **Self-Referencing Relationships**
- **Categories → Categories**: Parent-child hierarchy
- **Recurring Templates**: Income/Expense templates for automation

### **Polymorphic Relationships**
- **Transactions**: Can belong to Income, Expense, Asset, Goal, or Liability
- **Recurring Transactions**: Can source from any transaction type

### **Many-to-Many Relationships**
- **Budgets ↔ Categories**: Through Budget_Categories junction table

---

## 📋 Attribute Constraints

### **Financial Precision**
- All monetary amounts: `DECIMAL(15,2)` for precision
- Percentages: `DECIMAL(5,4)` for rates and returns
- Quantities: `DECIMAL(15,6)` for fractional shares

### **Date Handling**
- All dates stored as `DATE` type
- Timestamps for audit trails
- Soft deletes for data retention

### **Currency Support**
- 3-character ISO currency codes
- Multi-currency asset tracking
- Exchange rate considerations

---

## 🚀 Performance Optimization

### **Indexing Strategy**
```sql
-- Primary transaction queries
INDEX(transaction_date, category_id)
INDEX(account_id, transaction_date)

-- Goal and budget tracking
INDEX(target_date, status)
INDEX(period, is_active)

-- Asset performance
INDEX(symbol, last_valuation_date)
INDEX(asset_id, valuation_date)

-- Recurring automation
INDEX(next_occurrence, is_active)
```

### **Data Partitioning**
- Transaction tables by date ranges
- Historical data archival strategy
- Metric calculations optimization

---

## 💡 Business Logic Integration

### **Automated Calculations**
- **Net Worth**: Assets - Liabilities (real-time)
- **Savings Rate**: (Income - Expenses) / Income
- **Debt-to-Income**: Total debt payments / Monthly income
- **Goal Progress**: Current amount / Target amount

### **Event Triggers**
- Account balance updates on transactions
- Goal milestone notifications
- Budget threshold alerts
- Recurring transaction processing

### **Data Integrity Rules**
- Account balances must reconcile with transactions
- Goal contributions must not exceed targets
- Budget allocations must not exceed income
- Asset quantities must be positive

This ERD provides the complete database foundation for your single-user personal finance system, optimized for tracking your journey to millionaire status! 🚀💰
