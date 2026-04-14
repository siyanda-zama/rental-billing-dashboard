# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ThynkXPro DPL is a property management and invoicing web application deployed on cPanel shared hosting at thynkxpro-dpl.co.za. It uses a **static-exported Next.js frontend** with a **PHP REST API backend** and MySQL database.

## Architecture

### Frontend (Next.js Static Export)
- Pre-rendered HTML pages live in `HTML Pages/` and root directory
- JavaScript/CSS bundles in `_next/static/`
- App Router with two route groups: `(auth)` for login/company-select, `(dashboard)` for all protected pages
- The frontend source code is **not in this repo** — only the build output is deployed here
- Tailwind CSS for styling, Lucide React for icons

### Backend (PHP REST API)
- All API code lives in `api/`
- Entry point: `api/index.php` — contains all route definitions as a switch/if-chain
- Base class: `api/ApiController.php` — provides DB connection, `executeProcedure()`, `getRequestBody()`, and `sendResponse()`
- All controllers extend `ApiController` and live flat in `api/` (not in a subdirectory)
- Database operations use **MySQL stored procedures** called via `executeProcedure($name, $params)`
- Authentication uses JWT (firebase/php-jwt) with session cookies
- Config: `api/config.php` (DB credentials), `api/db.php` (Database class)

### Routing Pattern
API routes are registered in `api/index.php`. The pattern is:
1. Static routes in the `switch` block (`/login`, `/users`, `/test`)
2. Dynamic routes parsed from URL path parts in the `default` case
3. Controller instantiated via `handleController($file, $class, $method, $params, $requestMethod)`

### Key Services
- `api/Services/PDFInvoiceGenerator.php` — generates invoice PDFs
- `api/Services/PDFReceiptGenerator.php` — generates receipt PDFs
- `api/Services/EmailService.php` — email delivery (currently disabled, PHPMailer not installed)
- `api/cron/generate-recurring-invoices.php` — recurring invoice generation

### File Storage
- Generated invoices: `api/storage/invoices/`
- Tenant documents: `api/uploads/tenant_documents/`
- Static files served via `/api/storage/*` route

## Development Commands

### Run PHP API locally
```bash
cd api && php -S localhost:8000
```

### Install PHP dependencies
```bash
cd api && composer install
```

### Deployment
Files are deployed via FTP to cPanel hosting. Apache serves static HTML with `.htaccess` rewrites, routing `/api/*` requests to `api/index.php`.

## Adding a New API Endpoint

1. Create `api/NewController.php` extending `ApiController`
2. Add a routing block in `api/index.php` (in the `default` case dynamic routing section)
3. Use `$this->executeProcedure('sp_name', [...])` for database operations
4. Use `$this->sendResponse($data, $statusCode)` to return JSON

## Key Conventions

- Controllers use `processRequest()` as the main method, dispatching internally based on `$this->requestMethod` and `$this->params`
- All API responses are JSON via `sendResponse()`
- CORS is configured in `api/index.php` for localhost:3000-3002, localhost:8000, and the production domain
- PHP 8.1 is required (configured in `.htaccess`)
- The only Composer dependency is `firebase/php-jwt`
