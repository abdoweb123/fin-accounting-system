# Case Study: FIN — Multi-Company Double-Entry Accounting & Financial Reporting System

## 1. Project Overview

**FIN** is a web-based, multi-company double-entry accounting and financial reporting platform. It is built with **Laravel 12**, **PHP 8.2+**, and **MySQL**, and is modeled around Tally-style accounting workflows.

The system allows organizations to manage their charts of accounts, record daily accounting vouchers, track invoice-level payments, and generate core financial statements. It is designed to work both as a standalone accounting application and as an integrated accounting engine connected to an external ERP system.

---

## 2. The Problem

Businesses that manage multiple companies or branches often struggle with keeping their financial records separate, accurate, and easy to audit. Common challenges include:

- **Data Isolation:** Keeping each company's accounts, vouchers, and reports completely separate without maintaining separate databases or codebases.
- **Accounting Accuracy:** Ensuring every financial entry follows double-entry rules and rolls back cleanly if any part of a transaction fails.
- **Invoice Tracking:** Tracking partial payments, advance payments, and overdue bills against specific invoices rather than just lump-sum balances.
- **System Integration:** Connecting a dedicated accounting module to an existing external ERP without forcing users to log in twice or duplicate account data manually.

---

## 3. The Solution

FIN solves these problems by providing a centralized accounting platform with automatic company-level data isolation and flexible integration:

- **Automatic Multi-Company Scoping:** Every query and record creation is automatically scoped to the active company at the model level.
- **Transactional Double-Entry Engine:** Vouchers, transaction lines, and bill-wise records are saved inside database transactions to guarantee data consistency.
- **Bill-Wise Reconciliation:** Invoices can be tracked individually using reference types (`New Reference`, `Agst Reference`, `Advance`, and `On Account`), supporting partial settlements and overdue day calculations.
- **Hybrid Standalone & Integrated Modes:** Through a runtime setting (`original_app`), FIN can run independently or connect to an external system using JWT Single Sign-On (SSO) and HTTP-based ledger synchronization.

---

## 4. My Role

I designed and developed the entire **FIN** project from end to end. My responsibilities covered:

- **System & Database Design:** Designing the relational database schema, including self-referencing account groups, UUID-indexed ledgers, double-entry voucher tables, and bill-wise settlement tracking.
- **Backend Development:** Implementing the layered MVC, Repository, and Service architecture in Laravel 12, along with multi-company isolation traits, RBAC permissions, and JWT SSO authentication.
- **Accounting & Reporting Logic:** Building the double-entry voucher engine, yearly sequence numbering, partial bill settlement calculations, and financial reports (Trial Balance, Trading Account, Profit & Loss, Balance Sheet, and Account Statements).
- **Frontend & Localization:** Building the bilingual (English/Arabic) RTL/LTR dashboard using Blade, Bootstrap 4, jQuery, Select2, and server-side Yajra DataTables with export support.

---

## 5. Key Features

- **Multi-Company Management:** Super Admins can create companies and switch the active company, while regular admins are restricted to their assigned company.
- **Hierarchical Chart of Accounts:** Supports multi-level Account Groups (e.g., Assets, Liabilities, Current Assets, Sundry Debtors/Creditors) and Ledgers with opening balances.
- **8 Standard Accounting Voucher Types:** Supports Payment, Receipt, Contra, Purchase, Sales, Debit Note, Credit Note, and Journal vouchers with automatic yearly sequence numbers.
- **Bill-Wise Tracking & Aging:** Tracks pending bills, partial payments against existing references, and calculates overdue days.
- **Financial Statements & Account Books:** Generates Trial Balance, Trading Account, Profit & Loss, Balance Sheet, Group Summary, Ledger Monthly Summary, Statement of Account, and Pending Bills reports.
- **Role-Based Access Control (RBAC):** Stores role permissions as JSON and maps them dynamically to Laravel Gates.
- **Bilingual UI (EN/AR):** Full RTL/LTR layout switching and URL-prefixed localization, plus a custom Artisan command (`php artisan translate:keys`) for translation management.

---

## 6. Technical Architecture

FIN follows a layered **MVC + Repository + Service/Trait** architecture to keep controllers thin and business logic organized:

1. **Routing & Middleware:** Routes are wrapped in `LaravelLocalization` for `en`/`ar` prefixes and protected by `auth:admin` and `can:<permission>` middleware. An `HttpLoggerMiddleware` logs requests and rotates log files every 1,000 requests.
2. **Form Requests:** Dedicated `FormRequest` classes handle input sanitization and company-scoped validation (such as unique voucher numbers per company).
3. **Controllers:** Thin controllers handle HTTP requests, enforce permissions, and delegate work to injected Repository interfaces.
4. **Repository Layer:** `RepositoryServiceProvider` binds repository interfaces to Eloquent implementations as singletons. Repositories manage CRUD operations, Yajra DataTables responses, and database transaction boundaries.
5. **Service Layer & Traits:** Domain logic—such as voucher creation (`VoucherService`), bill-wise settlement (`PendingBillWiseDetailsService`), external ledger syncing (`LedgerMainService`), and report calculations (`TrailBalanceService`, `LossProfitService`)—is encapsulated in reusable services and traits.
6. **Model-Level Multi-Tenancy:** `HasCompanyScope` and `BelongsToCompany` traits automatically filter reads and assign `company_id` on writes.

---

## 7. Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | PHP 8.2+, Laravel 12 |
| **Database** | MySQL |
| **Authentication** | Laravel Session Guard (`admin`), `tymon/jwt-auth` (JWT SSO) |
| **Data Grids & Export** | `yajra/laravel-datatables-oracle`, DataTables 1.13.7 (JSZip, pdfmake) |
| **Localization** | `mcamara/laravel-localization`, `stichoza/google-translate-php` |
| **Frontend** | Laravel Blade, Bootstrap 4, jQuery 3.5.1, Select2, Dropify, FontAwesome 6 |
| **Build & Dev Tools** | Vite, Laravel Pint, PHPUnit 11 |

---

## 8. Technical Challenges

### 1. Enforcing Multi-Company Isolation Without Repeating Query Filters
- **Challenge:** Repeating `where('company_id', ...)` across every controller and report query is error-prone and risks data leaks between companies.
- **How I Handled It:** I created two Eloquent traits—`HasCompanyScope` and `BelongsToCompany`—and applied them to all tenant-scoped models. `HasCompanyScope` registers a global query scope that filters records by the active company (or `company_id IS NULL` for shared system defaults), while `BelongsToCompany` automatically sets `company_id` when a new record is created.

### 2. Supporting External Ledgers in Integrated Mode
- **Challenge:** When FIN runs alongside an external ERP (`original_app = 0`), users need to create vouchers using ledgers that may only exist in the external system, without breaking local database relationships.
- **How I Handled It:** Instead of linking `voucher_transactions` to `ledgers` via an auto-incrementing integer ID, I used a `ledger_uuid` column. During voucher creation, `LedgerMainService` merges local and external ledgers by `uuid`. If a selected external ledger is not yet in the local database, `VoucherService` fetches its details via HTTP, creates its parent group if needed, and saves the ledger locally with the same `uuid`.

### 3. Avoiding Double-Counting of Opening Balances in Reports
- **Challenge:** Ledgers store an `opening_balance` on the `ledgers` table, and when a ledger has an opening balance, an initial `VoucherTransaction` (with `voucher_id = null`) is also created for bill-wise tracking. Summing both would double-count the opening balance in financial statements.
- **How I Handled It:** Reporting services such as `TrailBalanceService` and `LedgerSummaryController` explicitly read `opening_balance` from the `ledgers` table and filter `voucherTransactions` using `whereNotNull('voucher_id')` so opening balances are counted once.

---

## 9. Key Technical Decisions

- **UUIDs for Ledger References:** Using `uuid` on `ledgers` and `ledger_uuid` on `voucher_transactions` allows seamless synchronization with external systems without ID collisions.
- **Repository Pattern with Interface Bindings:** Binding repository interfaces in `RepositoryServiceProvider` keeps data access and transaction boundaries separate from controllers and easier to maintain.
- **Self-Referencing Tables for Hierarchies & Settlements:** Using `group_id` on `groups` and `parent_id` on `bill_wise_details` allows unlimited nesting for the chart of accounts and clean parent-child tracking for partial invoice payments.
- **Dynamic Gate Registration from Config:** Registering all permissions from `config/permissions.php` in `AuthServiceProvider` avoids hardcoding Gate definitions and makes adding new permissions straightforward.

---

## 10. Project Outcomes

- **Complete Double-Entry Accounting Workflow:** Delivered a working multi-company accounting system covering chart of accounts, 8 voucher types, bill-wise reconciliation, and core financial statements.
- **Flexible Deployment:** The system supports both standalone use and integrated ERP operation via JWT SSO and HTTP ledger synchronization.
- **Maintainable Codebase:** The separation of Form Requests, Repositories, Services, and Model Traits provides a clear structure for adding new modules, permissions, and financial reports.
