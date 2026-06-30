# Features

## Overview

Laravel Security Audit is a framework-aware security auditing package for Laravel applications. It analyzes your application using Laravel's runtime information, configuration, and source code to identify security risks, misconfigurations, and deviations from Laravel best practices.

## Security Audit

* OWASP Top 10 aligned security checks
* Laravel security best practice checks
* Framework-aware analysis
* Runtime application inspection
* Static code analysis
* Modular scanning architecture
* Rule-based engine
* Severity classification
* Actionable recommendations

## Runtime Analysis

Analyze the running Laravel application:

* Registered routes
* Route groups
* Route middleware
* Controllers
* Authentication guards
* Policies
* Gates
* Service providers
* Configuration
* Environment

## Security Modules

### Authentication

* Authentication middleware
* Guard configuration
* Login throttling
* Password hashing
* Password reset
* Email verification
* Password confirmation
* Session security
* Sanctum support
* Passport support

### Authorization

* Route authorization
* Controller authorization
* Policies
* Gates
* Resource authorization
* Role middleware
* Permission middleware
* Public administrative routes
* Potential IDOR detection

### Routes

* Public routes
* Protected routes
* API routes
* Admin routes
* Duplicate routes
* Missing middleware
* Missing throttling
* Route statistics

### Middleware

* Authentication middleware
* Verification middleware
* CSRF protection
* Rate limiting
* Signed routes
* Password confirmation
* Middleware ordering

### Controllers

* Missing validation
* Missing authorization
* Raw SQL usage
* Dangerous PHP functions
* File upload handling
* Oversized controllers

### Form Requests

* Validation coverage
* Authorization methods
* Missing Form Requests
* Weak validation rules

### Models

* Mass assignment protection
* Fillable configuration
* Guarded configuration
* Hidden attributes
* Attribute casting
* SoftDeletes usage

### Blade Templates

* Unescaped output
* Raw Blade directives
* Missing CSRF tokens
* Unsafe rendering patterns

### Database

* Raw SQL
* DB::raw usage
* Unprepared statements
* Transaction usage
* Parameter binding

### API

* Authentication
* Authorization
* Rate limiting
* Token protection
* CORS configuration

### File Uploads

* MIME validation
* File size validation
* Dangerous extensions
* Storage location

### Configuration

* APP_DEBUG
* APP_ENV
* APP_KEY
* Session configuration
* Cache configuration
* Queue configuration
* Mail configuration
* Logging configuration

### Security Headers

* Content Security Policy
* HSTS
* X-Frame-Options
* X-Content-Type-Options
* Referrer-Policy
* Permissions-Policy

### Dependencies

* Composer audit
* Vulnerable packages
* Abandoned packages
* Outdated dependencies
* Laravel version
* PHP version

### Secret Detection

* API keys
* Access tokens
* Private keys
* Hardcoded credentials

## Reports

Generate reports in:

* Markdown
* HTML
* JSON
* SARIF

Reports include:

* Overall security score
* Severity summary
* Detailed findings
* Recommendations
* OWASP mapping
* Laravel documentation references

## Historical Reports

* Timestamped audit history
* Latest report shortcut
* Security score tracking
* Previous scan comparison

## CLI

Run a complete audit:

```bash
php artisan security:audit
```

Run a specific module:

```bash
php artisan security:audit authentication
php artisan security:audit authorization
php artisan security:audit routes
php artisan security:audit middleware
php artisan security:audit blade
php artisan security:audit configuration
php artisan security:audit dependencies
```

## CI/CD Ready

* JSON output
* SARIF output
* Configurable exit codes
* Build failure thresholds
* GitHub Actions compatible

## Extensible Architecture

* Custom scanners
* Custom rules
* Custom report formats
* Community extensions
