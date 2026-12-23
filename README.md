# FIN — Multi-Company Double-Entry Accounting & Financial Reporting System

A multi-company double-entry accounting and financial reporting platform built with **Laravel 12**, **PHP 8.2+**, and **MySQL**, modeled around Tally-style accounting workflows. FIN supports hierarchical charts of accounts, multi-type accounting vouchers, bill-wise invoice reconciliation, automated financial statements, and hybrid standalone/integrated operation with external ERP systems via JWT Single Sign-On (SSO).

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [System Architecture](#3-system-architecture)
4. [Database Architecture](#4-database-architecture)
5. [Authentication & Authorization](#5-authentication--authorization)
6. [Multi-Company Architecture](#6-multi-company-architecture)
7. [Core Business Modules](#7-core-business-modules)
8. [Accounting Business Logic](#8-accounting-business-logic)
9. [Financial Reporting](#9-financial-reporting)
10. [External System Integration](#10-external-system-integration)
11. [Frontend & User Interface](#11-frontend--user-interface)
12. [Project Installation & Setup](#12-project-installation--setup)
13. [Configuration & Environment Variables](#13-configuration--environment-variables)
14. [Project Workflows](#14-project-workflows)
15. [Development Guidelines](#15-development-guidelines)
16. [Known Limitations & Pending Features](#16-known-limitations--pending-features)
17. [Testing](#17-testing)

---

## 1. Project Overview

### Purpose & Problem Solved
**FIN** provides a centralized, double-entry financial accounting backend and dashboard for managing one or more companies. It solves the challenge of maintaining isolated, auditable accounting books per company while supporting both:
- **Standalone Mode (`original_app = 1`):** Managing all groups, ledgers, vouchers, and reports locally.
- **Integrated Mode (`original_app = 0`):** Acting as a dedicated accounting engine connected to an external source application (e.g., an ERP/SDM system) via JWT SSO and HTTP-based ledger synchronization.

### Domain & Target Users
- **Domain:** Financial Accounting, Bookkeeping, and ERP Financial Reporting.
- **Target Users:** Accountants, Financial Controllers, Super Administrators (managing multiple companies), and Company Administrators (scoped to a single company).

### Key Features
- **Multi-Company Management:** Automatic query-level isolation and company-scoped record creation.
- **Hierarchical Chart of Accounts:** Self-referencing Account Groups (e.g., Assets, Liabilities, Primary, Current Assets/Liabilities, Sundry Debtors/Creditors) and UUID-indexed Ledgers.
- **Double-Entry Vouchers:** Support for 8 standard accounting voucher types with automatic yearly sequence numbering.
- **Bill-Wise Reconciliation:** Invoice-level tracking (`Advance`, `Agst Reference`, `New Reference`, `On Account`) with partial settlement and overdue-day calculation.
- **Financial Statements & Account Books:** Trial Balance, Trading Account, Profit & Loss, Balance Sheet, Group Summary, Ledger Monthly Summary, Statement of Account, and Pending Bills reports.
- **Role-Based Access Control (RBAC):** JSON-stored role permissions mapped dynamically to Laravel Gates.
- **Bilingual UI (EN/AR):** Full RTL/LTR switching and automated key translation command.

---

## 2. Technology Stack

### Core Runtime & Framework
| Layer | Technology | Version / Notes |
|---|---|---|
| Language | PHP | `^8.2` |
| Framework | Laravel | `^12.0` |
| Database | MySQL | Configured via `DB_CONNECTION=mysql` (`Schema::defaultStringLength(191)`) |

### Composer Packages (`composer.json`)
| Package | Purpose |
|---|---|
| `tymon/jwt-auth` (`^2.2`) | JWT token parsing and validation for external SSO (`/login-by-token`) |
| `yajra/laravel-datatables-oracle` (`^12.4`) | Server-side DataTables processing for CRUD grids |
| `mcamara/laravel-localization` (`^2.3`) | URL-prefixed bilingual routing (`en` / `ar`) and locale session redirects |
| `stichoza/google-translate-php` (`^5.3`) | Powers the `php artisan translate:keys` console command |
| `maatwebsite/excel` (`^3.1`) | Installed in Composer dependencies (frontend currently exports via DataTables HTML5 buttons) |
| `laravel/sanctum` (`^4.1`) | Installed in Composer dependencies (no active API routes currently defined) |
| `kitloong/laravel-migrations-generator` (`^7.1`) | Dev dependency for generating migrations from existing schemas |
| `spatie/laravel-ignition` (`^2.9`), `laravel/pint`, `phpunit/phpunit` (`^11.5.3`) | Dev debugging, code style, and testing tools |

### Frontend & Asset Tooling
- **Templating:** Laravel Blade (`resources/views/admin`, `resources/views/dashboard`)
- **UI & Scripting:** Bootstrap 4, jQuery 3.5.1, DataTables 1.13.7 (with HTML5 Excel/PDF/Print export via JSZip & pdfmake), Select2, Dropify, FontAwesome 6, Sparkline, Eva Icons.
- **Build Tooling (`package.json`):** Vite (`^6.2.4`), `laravel-vite-plugin`, `@tailwindcss/vite` (`^4.0.0`), `axios` (`^1.8.2`) — present from the Laravel skeleton; active dashboard views load Bootstrap 4 and jQuery assets directly.

---

## 3. System Architecture

FIN follows a layered **MVC + Repository + Service/Trait** architecture.

### Directory Organization
```text
app/
├── Console/Commands/       # Custom Artisan commands (TranslateKeys.php)
├── Http/
│   ├── Controllers/
│   │   ├── Admin/          # Auth, Admins, Roles, Settings, ActivityLog, HttpLogger, Home
│   │   └── Dashboard/      # Companies, Groups, Ledgers, VoucherTypes, Vouchers, Reports/*
│   ├── Helper/             # Autoloaded global helpers (helper.php, times.php)
│   ├── Middleware/         # HttpLoggerMiddleware, Authenticate, SetLocale, etc.
│   ├── Requests/Dashboard/ # FormRequest validation classes
│   └── Services/           # Trait-based business & reporting services
├── Models/                 # Eloquent models (Group, Ledger, Voucher, BillWiseDetail, etc.)
├── Providers/              # AuthServiceProvider, RepositoryServiceProvider, GlobalVariableServiceProvider
├── Repository/             # Repository interfaces & Eloquent implementations
├── Services/Admin/         # Class-based services for Admin/Auth/Settings/Roles
└── Traits/                 # BelongsToCompany, HasCompanyScope, PhotoTrait, etc.
```

### Layer Responsibilities & Data Flow
1. **Routing (`routes/web.php`, `routes/admin.php`, `routes/dashboard.php`):**  
   `routes/web.php` includes `dashboard.php` and `admin.php`. Routes are wrapped in `LaravelLocalization` middleware and protected by `auth:admin`.
2. **Middleware:**  
   - `auth:admin`: Ensures an authenticated `Admin` session.
   - `can:<permission>`: Enforces RBAC permissions via Laravel Gates.
   - `HttpLoggerMiddleware`: Logs HTTP requests (`method`, `url`, `ip`, `status`, `duration`) to `storage/logs/http_visits.log` in `terminate()` and rotates the file every `1000` requests (`MAX_REQUESTS_BEFORE_ROTATE`).
3. **Form Requests (`app/Http/Requests/Dashboard/*`):**  
   Handle input sanitization and validation (e.g., `VoucherRequest` filters empty `ledger_ids` and enforces company-scoped `voucher_number` uniqueness).
4. **Controllers:**  
   Stay thin—apply `can:` middleware in constructors, accept validated `FormRequest` objects, and delegate to injected Repositories or Services.
5. **Repository Pattern (`app/Repository/`):**  
   `RepositoryServiceProvider` binds interfaces (e.g., `VoucherRepositoryInterface`) to Eloquent implementations (`VoucherRepository`) as singletons. Repositories handle CRUD, Yajra DataTables responses, and database transaction boundaries.
6. **Service Layer & Traits (`app/Http/Services/` & `app/Services/Admin/`):**  
   Encapsulate domain logic such as voucher creation (`VoucherService`), bill-wise settlement (`PendingBillWiseDetailsService`), external ledger fetching (`LedgerMainService`), and financial report calculations (`TrailBalanceService`, `LossProfitService`, `LedgerSummaryService`).
7. **Providers:**  
   - `AuthServiceProvider`: Dynamically registers every permission from `config/permissions.php` as a Laravel Gate calling `$auth->hasAbility($ability)`.
   - `GlobalVariableServiceProvider`: Sets app/Carbon locale, configures `Schema::defaultStringLength(191)`, and shares `settings` and dashboard counts (`adminsCount`, `groupsCount`) with views.

---

## 4. Database Architecture

### Core Tables & Design Decisions
- **`companies`:** Stores tenant companies (`id`, `name`, `active`).
- **`admins` & `roles`:** Admin users belong to a `role_id` and `company_id`. `roles.permissions` stores a JSON array of permission keys.
- **`groups`:** Hierarchical chart-of-accounts groups with self-referencing `group_id` (`ON DELETE SET NULL`), `editable` flag (`0` for seeded system groups, `1` for user-created), and `company_id`.
- **`ledgers`:** Accounting accounts belonging to a `group_id`. Uses a generated `uuid` (`Str::uuid()` on `creating`) alongside `id`, plus `opening_balance` (`decimal(9,3)`), `balance_type` (`dr`/`cr`), and `has_bill` (`boolean`).
- **`voucher_types`:** Self-referencing (`voucherType_id`) types with `type` (`cr`/`dr`) and `editable` flag.
- **`vouchers`:** Header records for accounting entries (`voucherType_id`, `voucher_number`, `ref_number`, `date`, `comment`, `company_id`).
- **`voucher_transactions`:** Line items linking `voucher_id` (nullable for opening-balance entries) to `ledger_uuid` (UUID reference instead of integer FK to support external ledgers), storing `debit` and `credit`.
- **`bill_wise_details`:** Tracks invoice references per `voucherTransaction_id`. Self-references via `parent_id` for settlements against an original bill, linked to `ref_types` (`Advance`, `Agst Reference`, `New Reference`, `On Account`).

> **Note on Opening Balances & `voucher_transactions`:**  
> When a `Ledger` is created with `opening_balance > 0`, `LedgerRepository::store()` also creates a `VoucherTransaction` with `voucher_id = null` and an associated `BillWiseDetail`. Reporting services (`TrailBalanceService`, `LedgerSummaryController::displayLedgerSiblings`, `GroupSummaryController::getLedgerMonthlySummary`) intentionally read `opening_balance` from the `ledgers` table and filter `voucherTransactions` with `whereNotNull('voucher_id')` to avoid double-counting. Meanwhile, `GroupSummaryController::getLedgersOfGroup` sums all `voucherTransactions` and adds `opening_balance` from `ledgers`.

### Entity Relationship Diagram

```mermaid
erDiagram
    COMPANIES ||--o{ ADMINS : has
    COMPANIES ||--o{ ROLES : scopes
    COMPANIES ||--o{ GROUPS : owns
    COMPANIES ||--o{ LEDGERS : owns
    COMPANIES ||--o{ VOUCHER_TYPES : owns
    COMPANIES ||--o{ VOUCHERS : owns

    ROLES ||--o{ ADMINS : assigned_to
    GROUPS ||--o{ GROUPS : "parent (group_id)"
    GROUPS ||--o{ LEDGERS : contains
    VOUCHER_TYPES ||--o{ VOUCHER_TYPES : "parent (voucherType_id)"
    VOUCHER_TYPES ||--o{ VOUCHERS : categorizes
    VOUCHERS ||--o{ VOUCHER_TRANSACTIONS : contains
    LEDGERS ||--o{ VOUCHER_TRANSACTIONS : "referenced by (ledger_uuid)"
    VOUCHER_TRANSACTIONS ||--o{ BILL_WISE_DETAILS : tracks
    BILL_WISE_DETAILS ||--o{ BILL_WISE_DETAILS : "settled by (parent_id)"
    REF_TYPES ||--o{ BILL_WISE_DETAILS : classifies
```

---

## 5. Authentication & Authorization

### Admin Guard & Login Flow
- Configured in `config/auth.php` with an `admin` session guard backed by the `admins` Eloquent provider (`App\Models\Admin`).
- `AuthService::login()` accepts either `name` or `email` (`input`) and verifies the password with `Hash::check()`.

### RBAC & Laravel Gates
- Permissions are defined in `config/permissions.php` (e.g., `create_groups`, `edit_ledgers`, `show_vouchers`, `side_reports`).
- `RolesTableSeeder` seeds `superadmin` (`id = 1`) with all permissions.
- `AuthServiceProvider::boot()` registers each permission as a Gate:
  ```php
  foreach (permissions() as $ability => $value) {
      Gate::define($ability, function ($auth) use ($ability) {
          return $auth->hasAbility($ability);
      });
  }
  ```
- Controllers enforce permissions via `$this->middleware('can:...')`.

### JWT SSO & Modes of Operation
- **Standalone Mode (`original_app = 1`):** Users authenticate directly via `/dashboard/admin/login`, and all ledgers reside in the local database.
- **Integrated Mode (`original_app = 0`):** External applications redirect users to `GET /login-by-token?token=<jwt>&url=<encoded_source_url>`. `AuthService::loginByToken()` parses the JWT via `JWTAuth::setToken($token)->getPayload()`, looks up the `Admin` by `email`, logs them into the `admin` guard, and updates `original_app = 0` and `source_app_url` in `settings`.

---

## 6. Multi-Company Architecture

Multi-company isolation is enforced transparently at the Eloquent model layer using two traits: `HasCompanyScope` and `BelongsToCompany` (applied to `Group`, `Ledger`, `Voucher`, `VoucherType`, `BillWiseDetail`, etc.).

### How Company Isolation Works
1. **Active Company Resolution (`app/Http/Helper/helper.php`):**
   - If the logged-in admin is Super Admin (`role_id == 1`), `getActiveCompany()` returns the company where `active = 1` (switchable via `POST /dashboard/companies/set-active/{id}`).
   - If the logged-in admin is a regular admin (`role_id != 1`), `getActiveCompany()` returns `$authed->company`.
2. **Automatic Read Filtering (`app/Traits/HasCompanyScope.php`):**
   ```php
   static::addGlobalScope('company', function (Builder $builder) {
       $admin = Auth::guard('admin')->user();
       if ($admin->role_id == 1) {
           $activeCompany = getActiveCompany();
           if ($activeCompany) {
               $builder->where(function ($q) use ($activeCompany) {
                   $q->where('company_id', $activeCompany->id)
                     ->orWhereNull('company_id');
               });
           }
       } else {
           $builder->where('company_id', $admin->company_id)
                   ->orWhereNull('company_id');
       }
   });
   ```
   Records with `company_id = NULL` (such as seeded system groups and default voucher types) remain shared across all companies.
3. **Automatic `company_id` Assignment (`app/Traits/BelongsToCompany.php`):**
   On `static::creating`, if `company_id` is empty, it is automatically populated from `getActiveCompany()->id`.

---

## 7. Core Business Modules

| Module | Controller / Repository / Service | Responsibility |
|---|---|---|
| **Companies** | `CompanyController` / `CompanyRepository` | CRUD for companies and switching active company (`setActive`). |
| **Chart of Accounts (Groups)** | `GroupController` / `GroupRepository` | Manages hierarchical account groups (`parent`/`children`), protecting seeded groups (`editable = 0`). |
| **Ledgers** | `LedgerController` / `LedgerRepository` | Manages accounts, `uuid` generation, opening balances, and optional opening bill-wise entries. |
| **Voucher Types** | `VoucherTypeController` / `VoucherTypeRepository` | Manages the 8 core voucher types and custom sub-types (`dr`/`cr`). |
| **Vouchers & Transactions** | `VoucherController` / `VoucherRepository` / `VoucherService` | Creates double-entry vouchers, auto-generates yearly sequences, syncs external ledgers, and records `VoucherTransaction` lines. |
| **Bill-Wise Details** | `PendingBillWiseDetailsService` | Tracks invoice-level references, calculates remaining unpaid amounts, and computes overdue days. |
| **Financial Reports** | `TrialBalanceController`, `LossProfitController`, `BalanceSheetController`, `LedgerSummaryController`, `GroupSummaryController` | Computes financial statements and account books from groups, ledgers, and voucher transactions. |
| **Admin, Roles & Settings** | `Admin\*Controller` / `App\Services\Admin\*` | Manages admin users, RBAC roles, global/date-filter settings, activity logs, and HTTP logs. |

### Modal Architecture (UI CRUD Pattern)
Standard CRUD operations for `admins`, `groups`, `ledgers`, `roles`, and `voucher_types` share reusable modal templates under `resources/views/dashboard/modals/`. Context-specific creation modals (e.g., creating a group from the ledgers page) are located in `resources/views/dashboard/specific_modals/` (`create_group.blade.php`, `create_ledger.blade.php`, `create_voucher_type.blade.php`).

---

## 8. Accounting Business Logic

### Double-Entry & Voucher Types
Every `Voucher` belongs to a `VoucherType` and contains multiple `VoucherTransaction` rows—each referencing a `Ledger` via `ledger_uuid` with `debit` and `credit` amounts. The 8 seeded voucher types in `VoucherTypesTableSeeder` are:
1. `Payment` (`dr`)
2. `Receipt` (`cr`)
3. `Contra - Bank or Cash Only` (`cr`)
4. `Purchase` (`cr`)
5. `Sales` (`dr`)
6. `Debit Note - Purchase return` (`dr`)
7. `Credit Note - Sales Return` (`cr`)
8. `Journal` (`dr`)

### Voucher Number Sequencing
`VoucherService::getLastVoucherNumber($voucherTypeId)` queries the maximum numeric sequence for the given `voucherType_id` within the current year (`whereYear('created_at', $year)`) using `SUBSTRING_INDEX` on `voucher_number`, and `VoucherRepository::getNextVoucherSequence()` increments it by `1` (or starts at `1`).

### Transactional Integrity
`VoucherRepository::store()` wraps voucher header creation, transaction line creation, external ledger sync, and bill-wise detail insertion inside `DB::beginTransaction()`, committing only on full success and rolling back on any `\Throwable`.

### Bill-Wise Tracking & Partial Settlements
`RefTypesTableSeeder` defines 4 reference types:
1. **`Advance`** (`id = 1`) — Advance payment/receipt.
2. **`Agst Reference`** (`id = 2`) — Settlement against an existing pending bill (`parent_id` points to the original `BillWiseDetail`).
3. **`New Reference`** (`id = 3`) — Creates a new trackable invoice/bill.
4. **`On Account`** (`id = 4`) — Default fallback when no explicit bill breakdown is provided.

**Example: Partial Settlement Calculation**
- Suppose a Sales Voucher creates a `New Reference` bill (`id = 101`, `name = "INV-001"`, `amount = 1000.000`, `type = 'dr'`, `due = '2025-03-01'`).
- Later, a Receipt Voucher settles `400.000` using `Agst Reference`, creating a child `BillWiseDetail` (`parent_id = 101`, `amount = 400.000`, `type = 'cr'`).
- `PendingBillWiseDetailsService` computes:
  - `totalPaid = SUM(children.amount WHERE parent_id = 101 AND type = 'cr') = 400.000`
  - `remainingAmount = 1000.000 - 400.000 = 600.000`
  - `days_late = formatDaysLate('2025-03-01')`
- Because `remainingAmount > 0`, `INV-001` remains in the pending bills list for future settlements.

---

## 9. Financial Reporting

All financial reports respect the global date range stored in `settings` (`filterStartDate` and `filterEndDate`, updated via `POST /dashboard/update-filterDate`).

| Report | Controller / Service | Calculation Logic |
|---|---|---|
| **Trial Balance** | `TrialBalanceController` + `TrailBalanceService` | Eager-loads groups, child groups, ledgers, and date-filtered `voucherTransactions`. Computes `closing = opening + (debit - credit)` per ledger and aggregates totals per group, supporting `show_opening`, `show_transactions`, `nett_transactions`, `show_closing`, and `detailed_view`. |
| **Trading Account** | `LossProfitController::trading_account` + `LossProfitService` | Uses `TrailBalanceService` on groups `7` (Direct Expenses), `14` (Sales Accounts), and `15` (Purchase Accounts) to compute `Cost of Sales` and `Gross Profit/Loss`. |
| **Profit & Loss** | `LossProfitController::loss_profit` + `LossProfitService` | Combines Trading Account `grossResult` with group `11` (Indirect Incomes) and group `10` (Indirect Expenses) to compute `netProfitLoss`. |
| **Balance Sheet** | `BalanceSheetController::balance_sheet` | Aggregates Liability groups (`4` Capital Account, `13` Loans, `6` Current Liabilities) and Asset groups (`9` Fixed Assets, `5` Current Assets), adding `netProfitLoss` from `LossProfitService` to liabilities. |
| **Ledger Statement** | `LedgerSummaryController::displayLedgerSiblings` + `LedgerSummaryService` | Computes pre-period opening balance (`previousLedgerSiblingsAmount`), lists counter-party sibling transactions per voucher (`ledgerSiblings`), and supports drill-down into voucher details and opening-balance transactions. |
| **Group Summary & Monthly Summary** | `GroupSummaryController` | `getLedgersOfGroup` summarizes debits/credits for all ledgers in a group; `getLedgerMonthlySummary` builds a month-by-month breakdown across the active date range using `CarbonPeriod`. |
| **Pending Bills** | `LedgerSummaryController::getLedgerAllPendingBills` + `PendingBillWiseDetailsService` | Lists all unpaid `BillWiseDetail` records (`parent_id IS NULL`) with remaining balances, child payments, and overdue days. |

---

## 10. External System Integration

When `settings.original_app == 0`, FIN operates in **Integrated Mode** with an external system whose base URL is stored in `settings.source_app_url`.

1. **Authentication (JWT SSO):**  
   `GET /login-by-token?token=...&url=...` validates the JWT using `tymon/jwt-auth`, extracts the `email` claim, logs in the matching `Admin`, and persists `original_app = 0` and `source_app_url`.
2. **Ledger Synchronization (`app/Http/Services/LedgerMainService.php`):**  
   - `getAllLedgers($getExternal = true)` queries local `Ledger` records and, if `original_app == 0 && $getExternal`, calls `GET {source_app_url}/api/get-all-ledgers?term=...` via Laravel's `Http` client, merging and deduplicating by `uuid`.
   - `fetchExternalLedger($ledger_uuid)` calls `GET {source_app_url}/api/get-ledger/{ledger_uuid}`.
   - During voucher creation (`VoucherService::storeOrUpdateTransactions`), if a selected `ledger_uuid` does not exist locally, FIN fetches it from the external API, creates its `Group` if needed (`firstOrCreate`), and persists the `Ledger` locally with the same `uuid`.

---

## 11. Frontend & User Interface

- **Layout & Styling:** Bootstrap 4 admin template (`resources/views/admin/layouts/master.blade.php`) with Cairo/Inter fonts, skeleton loaders, and RTL/LTR stylesheet switching (`switcher-rtl.js`, `sidebar-rtl.js`, `alignOppsite()`).
- **Interactive Tables:** Server-side **Yajra DataTables** (`1.13.7`) with client-side Excel (`jszip`), PDF (`pdfmake`), and Print export buttons.
- **Form Controls & AJAX:** **Select2** (`bootstrap4` theme) for searchable ledger/group dropdowns, **Dropify** for file/image uploads, and AJAX endpoints for:
  - Dynamic voucher sequence generation (`/dashboard/get-next-voucher-sequence`)
  - Checking if a ledger tracks bills (`/dashboard/check-ledger-has-bill/{ledgerId}`)
  - Fetching unpaid bills during voucher entry (`/dashboard/get-ledger-pending-bills/{ledgerId}/{balanceType}`)
  - Live ledger search (`/dashboard/all-ledgers-list`)
- **Localization:** `mcamara/laravel-localization` prefixes all dashboard/admin routes with the active locale (`en`/`ar`), supported by the `trns()` helper in `helper.php` and `php artisan translate:keys {lang}`.

---

## 12. Project Installation & Setup

### Prerequisites
- **PHP** `>= 8.2` with extensions: `bcmath`, `ctype`, `fileinfo`, `json`, `mbstring`, `openssl`, `pdo`, `pdo_mysql`, `tokenizer`, `xml`, `curl`.
- **Composer** 2.x
- **MySQL** 5.7+ / 8.0+ (or MariaDB equivalent)
- **Node.js & NPM** (optional, only if building Vite assets)

### Setup Steps
1. **Clone & Install PHP Dependencies:**
   ```bash
   composer install
   ```
2. **Environment Configuration:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Update `.env` with your MySQL credentials (`DB_CONNECTION=mysql`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).
3. **Run Migrations & Seeders:**
   ```bash
   php artisan migrate
   php artisan db:seed
   ```
   `DatabaseSeeder` seeds initial settings, roles (`superadmin`), admins, countries, default accounting groups, reference types, and the 8 voucher types.
4. **Create Storage Symlink:**
   ```bash
   php artisan storage:link
   ```
5. **JWT Secret (Required for `/login-by-token` SSO):**
   ```bash
   php artisan jwt:secret
   ```
6. **Start Development Server:**
   ```bash
   php artisan serve
   ```
   Or run the full dev script defined in `composer.json`:
   ```bash
   composer run dev
   ```

---

## 13. Configuration & Environment Variables

| Variable | Description |
|---|---|
| `APP_NAME`, `APP_ENV`, `APP_DEBUG`, `APP_URL` | Core application identity, environment mode, and base URL. |
| `APP_KEY` | Laravel encryption key (generated via `php artisan key:generate`). |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE` | Default localization (`en` or `ar`). |
| `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | Database connection settings (`mysql` in this project). |
| `SESSION_DRIVER`, `CACHE_STORE`, `QUEUE_CONNECTION` | Session, cache, and queue drivers (`database` by default in `.env.example`). |
| `JWT_SECRET` | Secret key used by `tymon/jwt-auth` to verify SSO tokens (must match the issuing external app in Integrated Mode). |

*Note: Runtime application settings such as `original_app`, `source_app_url`, `filterStartDate`, and `filterEndDate` are stored in the `settings` database table rather than `.env`.*

---

## 14. Project Workflows

### 1. Authentication & External JWT SSO Flow
```mermaid
flowchart TD
    A[User Access] -->|Direct Login| B[POST /dashboard/admin/login]
    A -->|External App SSO| C["GET /login-by-token?token=...&url=..."]
    B --> D[AuthService::login verifies password]
    C --> E[JWTAuth parses token & extracts email]
    E --> F[Find Admin by email & update original_app=0, source_app_url]
    D --> G[Auth::guard'admin'->login]
    F --> G
    G --> H[Redirect to dashboard.admin.adminHome]
```

### 2. Multi-Company Data Isolation Flow
```mermaid
flowchart LR
    A[Authenticated Admin] --> B{role_id == 1?}
    B -->|Yes: Super Admin| C["getActiveCompany() -> active=1 Company"]
    B -->|No: Company Admin| D["getActiveCompany() -> admin.company"]
    C --> E[HasCompanyScope filters WHERE company_id = active OR NULL]
    D --> E
    E --> F[BelongsToCompany sets company_id on creating]
```

### 3. Voucher Creation & Bill-Wise Reconciliation Flow
```mermaid
sequenceDiagram
    participant UI as Blade/jQuery UI
    participant VC as VoucherController
    participant VR as VoucherRequest
    participant Repo as VoucherRepository
    participant VS as VoucherService
    participant DB as MySQL

    UI->>VC: POST /dashboard/vouchers
    VC->>VR: Validate voucher_number (unique per company), date, ledgers
    VR->>Repo: store(request)
    Repo->>DB: DB::beginTransaction()
    Repo->>VS: createVoucher(data)
    VS->>DB: INSERT INTO vouchers
    Repo->>VS: storeOrUpdateTransactions(voucher, data)
    loop Each ledger_uuid
        VS->>VS: Local lookup or fetchExternalLedger()
        VS->>DB: INSERT INTO voucher_transactions
        alt Bill-wise details provided
            VS->>DB: INSERT/UPDATE bill_wise_details (with parent_id if Agst Ref)
        else No bills provided
            VS->>DB: INSERT default On Account bill
        end
    end
    Repo->>DB: DB::commit() (or rollBack on error)
    Repo-->>UI: Redirect back with flash message
```

### 4. Financial Reporting Pipeline
```mermaid
flowchart TD
    A[Settings: filterStartDate / filterEndDate] --> B[TrailBalanceService]
    B --> C[Trial Balance Report]
    B --> D[LossProfitService: Trading Account & P/L]
    D --> E[Net Profit / Loss]
    B --> F[BalanceSheetController]
    E --> F
    F --> G[Balance Sheet Report]
    H[LedgerSummaryService & GroupSummaryController] --> I[Statement of Account & Monthly Summary]
    J[PendingBillWiseDetailsService] --> K[Pending Bills & Aging Report]
```

---

## 15. Development Guidelines

1. **Adding a New Module:**
   - Create migration with `company_id` FK (`onDelete('cascade')`) if tenant-scoped.
   - Create Model using `BelongsToCompany` and `HasCompanyScope` traits.
   - Create `FormRequest` in `app/Http/Requests/Dashboard/` with company-scoped `Rule::unique(...)` where needed.
   - Define `RepositoryInterface` in `app/Repository/` and Eloquent implementation in `app/Repository/Eloquent/`, then register the binding in `RepositoryServiceProvider::register()`.
   - Create Controller in `app/Http/Controllers/Dashboard/`, inject the Repository interface, and apply `$this->middleware('can:...')` in `__construct()`.
   - Register routes inside `routes/dashboard.php` under `auth:admin` and `LaravelLocalization`.
2. **Adding a New Permission:**
   - Add the key to `config/permissions.php` under `'permissions'`.
   - `AuthServiceProvider` automatically registers it as a Laravel Gate; assign it to roles via the Roles UI or `RolesTableSeeder`.
3. **Adding a New Financial Report:**
   - Reuse `TrailBalanceService::calculateGroupTotalsWithChildrenLedgersAndSubGroups()` for group/ledger aggregations and `setting('filterStartDate')` / `setting('filterEndDate')` for consistent date filtering.

---

## 16. Known Limitations & Pending Features

Based on direct inspection of the codebase, the following items are incomplete or require attention:
- **Voucher Update Disabled:** `VoucherRepository::update()` is currently commented out in `app/Repository/Eloquent/VoucherRepository.php` (`lines 129–146`).
- **Two-Factor Authentication (2FA) Incomplete:** Migration `2025_04_29_140539_add_two_factor_fields_to_admins_table.php` adds `twofa_secret`, `twofa_qr`, and `twofa_verify` columns to `admins` (note: its `down()` method references `users`), but no 2FA verification logic is implemented in `AuthService`.
- **Unused API Skeleton & Sanctum:** `laravel/sanctum` is installed and `app/Http/Requests/Api/` and `app/Http/Services/Api/` exist, but there is no `routes/api.php` file or active API controllers.
- **Incomplete `http_loggers` Table:** `2025_04_28_162931_create_http_loggers_table.php` only defines `id` and `timestamps()`; actual HTTP logging is file-based via `HttpLoggerMiddleware` (`storage/logs/http_visits.log`).
- **Legacy / Backup Artifacts:** Several `~` backup files (e.g., `*.php~`) exist in `app/` and `database/`, and `app/Models/Transaction.php` / `transactions` table coexist alongside `VoucherTransaction`.
- **Voucher Deletion Response:** `VoucherRepository::destroy()` calls `$voucher->delete()` without returning a redirect or JSON response.

---

## 17. Testing

### Existing Tests
The `tests/` directory currently contains only the default Laravel skeleton files:
- `tests/TestCase.php`
- `tests/Unit/ExampleTest.php`
- `tests/Feature/ExampleTest.php`

Run existing tests with:
```bash
php artisan test
```

### Recommended Test Coverage (Not Yet Implemented)
To ensure accounting accuracy and tenant security, the following test suites are recommended:
- **Multi-Company Isolation Tests:** Verify `HasCompanyScope` and `BelongsToCompany` prevent Company A admins from reading or mutating Company B groups, ledgers, or vouchers.
- **Double-Entry & Transaction Rollback Tests:** Verify `VoucherRepository::store()` rolls back all `Voucher`, `VoucherTransaction`, and `BillWiseDetail` rows if an invalid/missing ledger occurs mid-transaction.
- **Bill-Wise Settlement Tests:** Verify partial payments (`Agst Reference`) accurately compute `remainingAmount` across multiple child settlements.
- **Financial Statement Accuracy Tests:** Seed known opening balances and vouchers and assert exact Trial Balance, Trading Account, Profit & Loss, and Balance Sheet totals.
