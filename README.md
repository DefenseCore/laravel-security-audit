# Laravel Security Audit

A framework-aware security auditing package for Laravel applications.

Laravel Security Audit analyzes your application using Laravel's runtime information, source code, and configuration to identify security risks, misconfigurations, and deviations from Laravel security best practices.

Unlike generic static analysis tools, Laravel Security Audit understands Laravel's routing, middleware, authentication, authorization, policies, guards, and framework conventions to provide accurate, actionable security reports.

> **Status:** Early development (v0.x). APIs, rules, and reports may change until the first stable release.

---

## Why Laravel Security Audit?

Most security scanners are language-aware.

Laravel Security Audit is **framework-aware**.

It analyzes the application from within Laravel, allowing it to inspect:

* Registered routes
* Route middleware
* Authentication guards
* Authorization policies
* Gates
* Service providers
* Configuration
* Environment
* Blade templates
* Controllers
* Models
* Form Requests

This results in more accurate findings and significantly fewer false positives.

---

# Features

## Security Audits

* OWASP Top 10 aligned checks
* Laravel security best practices
* Runtime application inspection
* Static code analysis
* Modular rule engine
* Actionable recommendations

## Security Modules

* Authentication
* Authorization
* Routes
* Middleware
* Controllers
* Form Requests
* Models
* Blade Templates
* Database
* API
* File Uploads
* Configuration
* Security Headers
* Dependencies
* Secret Detection

## Reports

Generate reports in:

* Markdown
* HTML
* JSON
* SARIF

Every report includes:

* Security score
* Severity summary
* Detailed findings
* Recommendations
* OWASP mapping
* Laravel documentation references

---

# Example

Run a complete audit.

```bash
php artisan security:audit
```

Run a single module.

```bash
php artisan security:audit authentication

php artisan security:audit routes

php artisan security:audit configuration
```

Example output:

```text
Laravel Security Audit

Project
AttendAssist

Laravel
12.x

PHP
8.4

────────────────────────────────────

Security Score

91 / 100

Critical
0

High
2

Medium
5

Low
12

────────────────────────────────────

High

AUTH002

Login route is missing throttle middleware.

Recommendation

Add:

Route::middleware('throttle:5,1')

────────────────────────────────────

Reports Generated

storage/security-audit/latest/
```

---

# Planned Architecture

```text
Artisan Command

↓

Audit Engine

↓

Scanner Manager

↓

Scanners

↓

Rules

↓

Findings

↓

Report Generator

↓

Markdown / HTML / JSON / SARIF
```

---

# Project Goals

Laravel Security Audit is designed to:

* Detect common Laravel security issues
* Reduce false positives
* Produce actionable recommendations
* Integrate into CI/CD pipelines
* Be extensible through scanners and rules
* Help developers build more secure Laravel applications

---

# Roadmap

Planned features include:

* Runtime application analysis
* Rule engine
* Historical reports
* Security score tracking
* HTML dashboard
* CI/CD integration
* SARIF support
* Baseline support
* Plugin architecture
* Safe automatic fixes

See **ROADMAP.md** for additional details.

---

# Documentation

* FEATURES.md
* ARCHITECTURE.md
* RULES.md
* CONTRIBUTING.md
* SECURITY.md

---

# Contributing

Contributions are welcome.

Whether you're fixing bugs, adding rules, improving documentation, or building new scanners, we'd love your help.

Please read **CONTRIBUTING.md** before opening a Pull Request.

---

# License

Laravel Security Audit is open-sourced software licensed under the MIT License.

---

# Vision

Laravel Security Audit is the first project in the DefenseCore ecosystem.

The long-term goal is to build high-quality, framework-aware security auditing tools that help developers identify vulnerabilities early, improve code quality, and integrate security directly into the development workflow.
