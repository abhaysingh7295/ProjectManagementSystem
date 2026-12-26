# Project Management System

A legacy, PHP-based project management and customer relationship management (CRM) application. It brings project planning, collaboration, customer operations and commercial workflows into a single web application. The existing source identifies Grow CRM (NextLoop) as its underlying application; this repository contains a Laravel-based implementation and project-management extensions, including versioned sprint and task APIs.

> **Status:** Historical development code. The dependencies, database fixtures and deployment configuration require modernization and a security/data review before the application can safely be installed or exposed to a network. This README documents the checked-in structure and intended setup flow; a clean installation has not been verified.

## Implemented areas

The controllers and route definitions include the following application areas. They are code-level features, not a claim that every workflow has been runtime-tested.

| Area | Capabilities represented in the code |
| --- | --- |
| Project management | Projects, project members, milestones, tasks, comments, files, timelines and activity feeds |
| Agile planning | Versioned API routes for sprint creation, updates, status and task/user assignments |
| Collaboration | Team and contact management, timesheets, timers, notes, reminders and notifications |
| Customer operations | Clients, leads, knowledge base, tickets and reports |
| Billing | Estimates, invoices, expenses, payments, products and subscriptions; PDF generation and payment integration code |
| Administration | Roles, system/module settings, categories, currency and notification configuration |

## Technology stack

- **Backend:** PHP; Laravel 7 (the Composer lock file pins Laravel 7.30.5).
- **Database:** MySQL/MariaDB; Laravel Eloquent and the application's database repositories.
- **Frontend:** Server-rendered Blade views, Bootstrap, JavaScript and prebuilt assets.
- **Tooling:** Composer, PHPUnit 8, optional legacy Laravel Mix/Webpack asset configuration.
- **Integrations:** PDF and spreadsheet libraries; payment gateway SDKs are included in the Composer dependencies. Production integration configuration is not part of this guide.

## Repository layout

```text
ProjectManagementSystem/
├── index.php                  # Web front controller
├── public/                    # Prebuilt browser assets and boot checks
├── application/
│   ├── app/                   # Models, controllers, repositories, middleware
│   ├── config/                # Laravel configuration
│   ├── database/              # Partial migrations and seed classes
│   ├── resources/             # Blade views and resources
│   ├── routes/                # Web and versioned API routes
│   ├── storage/               # Laravel runtime data
│   ├── tests/                 # Feature and unit test directories
│   ├── artisan
│   └── composer.json
└── storage/                   # Application-level runtime files
```

## Installation and local development

### 1. Choose an isolated environment

- Git, Composer and a local Apache installation with `mod_rewrite` and the relevant PHP extensions enabled.
- The boot check requires PHP 7.2.5 or later, but older locked dependencies are PHP-7-era. Use a compatible **isolated legacy development environment**, not an internet-facing PHP 7 deployment. Modern PHP versions require dependency upgrades and compatibility testing.
- PHP extensions used by the installer or locked packages include BCMath, MySQLi/PDO MySQL, cURL, DOM, Fileinfo, GD, JSON, Mbstring, OpenSSL, Tokenizer, XML and ZIP.
- A dedicated empty MySQL/MariaDB database with a least-privileged local user.

### 2. Prepare a local copy and configuration

After the repository owner has reviewed and approved a sanitized copy for development, obtain it in a local web workspace. The project's Composer manifest is under `application/`, not the repository root.

A usable environment template is not committed. Create `application/.env` locally using the application configuration and a reviewed installer template. At minimum, configure the Laravel app environment, a local-only URL, `APP_KEY`, `SETUP_STATUS`, the MySQL connection (`DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`), and local-safe cache, session and mail settings. Do not reuse credentials from another deployment. Keep the file outside public access and out of version control.

Install the locked dependencies in the local copy rather than arbitrarily updating versions:

```bash
cd application
composer install
php artisan key:generate
```

If Composer reports an unsupported PHP version, missing extension, or vulnerable/unavailable dependency, resolve it in a reviewed modernization branch instead of bypassing its checks. Keep the generated key private.

### 3. Prepare required writable folders

The root boot check and setup wizard expect writable runtime directories beneath `storage/`, `updates/`, `application/storage/` and `application/bootstrap/cache/`, including cache, sessions, logs, temporary files and upload folders. Create missing directories in the local copy as indicated by the built-in requirements check, and grant the local web-server user only the permissions needed. Do not give world-writable permissions.

### 4. Set up the database

The application uses a built-in setup wizard, while the Laravel migrations cover only a small subset of the schema. **Do not assume `php artisan migrate` will initialize the complete project.** 

The wizard's database/settings step consumes an SQL initialization file. The available historical SQL snapshots need to be audited for credentials, personal information and environment-specific configuration before they are used or shared. Replace them with a reviewed, sanitized schema and minimal synthetic seed data; never import old development snapshots into a live or shared database. A verified clean fixture, and any extension schema required for the sprint API, are prerequisites to a reproducible install.

### 5. Open the local setup wizard

This repository does not use the standard Laravel `public/index.php` layout. Its front controller is the root `index.php` and assets are under `public/`. Configure a local-only Apache virtual host for the custom layout, enable the rewrite rules, and explicitly deny web access to private application/configuration, storage and database backup files. Do not use a public deployment or PHP's bare built-in server for this layout.

Open the setup wizard at `/setup` on the chosen local host. In a reviewed installation, the wizard checks PHP and folders, configures the empty database, initializes settings and creates an administrator. Only proceed with the database step after a sanitized initialization fixture is prepared. Once setup completes, the application's login page is the normal entry point.

### 6. Verify and test

Use synthetic test users and records after configuring the isolated database. Check:

- Application boot and login.
- Create a sample project, milestone and task; verify assignments and status updates.
- The sprint/task APIs and their authorization for different users.
- Estimates and invoices with synthetic data, without live payment or email integrations.
- Runtime logs, access rules for private files, and that no external integrations are enabled by default.

The repository contains PHPUnit Feature and Unit directories. Once dependencies and a separate test database are available, run:

```bash
cd application
vendor/bin/phpunit
```

Do not run database-dependent tests against production data. Prebuilt frontend assets are checked in; the historic Laravel Mix configuration references legacy build inputs, so a clean asset build also needs validation before following any npm build process.

## Security, maintenance and licensing

Treat this repository as a historical application rather than a ready-to-deploy product. Before further publication or deployment, verify third-party redistribution rights, remove or replace historical data and credentials, rotate any previously exposed secrets, upgrade unsupported dependencies, review authorization across web/API routes, and run application and security tests. Laravel and bundled third-party packages retain their respective licenses; no new license for the entire application is asserted here.
