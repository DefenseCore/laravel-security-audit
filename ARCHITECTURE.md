# Architecture

## Overview

Laravel Security Audit is built using a modular, rule-driven architecture. Every security check belongs to a scanner module, and every scanner consists of one or more independent rules.

The package is designed to be:

* Framework-aware
* Extensible
* Testable
* High performance
* Easy to contribute to

The primary execution flow is:

```
Artisan Command
        │
        ▼
Audit Engine
        │
        ▼
Scanner Manager
        │
        ▼
Scanners
        │
        ▼
Rules
        │
        ▼
Findings
        │
        ▼
Report Generator
        │
        ▼
Markdown / HTML / JSON / SARIF
```

---

# Project Structure

```
src/

├── Commands/
│
├── Contracts/
│
├── Core/
│
├── Engine/
│
├── Scanners/
│
│   ├── Authentication/
│   ├── Authorization/
│   ├── Routes/
│   ├── Middleware/
│   ├── Blade/
│   ├── Controllers/
│   ├── Models/
│   ├── Requests/
│   ├── Database/
│   ├── Configuration/
│   ├── Dependencies/
│   └── ...
│
├── Reports/
│
├── Rules/
│
├── Support/
│
└── Output/
```

---

# Core Components

## Audit Engine

The Audit Engine coordinates the entire scan.

Responsibilities:

* Load configuration
* Load scanners
* Execute scanners
* Collect findings
* Calculate statistics
* Generate reports

---

## Scanner Manager

Responsible for:

* Registering scanners
* Loading enabled scanners
* Resolving dependencies
* Executing scanners
* Collecting results

Scanners are independent and can be executed individually.

Example:

```
php artisan security:audit routes

↓

Only RouteScanner runs.
```

---

# Scanner

A scanner represents one security domain.

Examples:

* Authentication
* Authorization
* Routes
* Middleware
* Blade
* Database

A scanner should never contain business logic directly.

Instead it coordinates rules.

Example:

```
Authentication Scanner

↓

PasswordHashRule

↓

ThrottleRule

↓

EmailVerificationRule

↓

GuardConfigurationRule
```

---

# Rules

Rules perform individual security checks.

Every rule should evaluate exactly one concern.

Example:

```
AUTH001

Missing authentication middleware
```

Another:

```
AUTH002

Missing login throttling
```

Small rules are easier to:

* Test
* Maintain
* Reuse
* Disable
* Extend

---

# Rule Metadata

Every rule contains metadata.

```
Rule ID

Title

Category

Severity

Confidence

OWASP Mapping

CWE Mapping

Description

Recommendation

Documentation Links
```

Example:

```
AUTH001

Missing Authentication Middleware

Severity

Critical

OWASP

A01

Confidence

High
```

---

# Runtime Inspection

Unlike generic static analyzers, Laravel Security Audit can inspect the running application.

Examples:

* Routes
* Middleware
* Guards
* Policies
* Gates
* Config
* Service Providers

This allows more accurate analysis with fewer false positives.

---

# Static Analysis

When runtime inspection is insufficient, scanners perform static analysis.

Examples:

* Controllers
* Models
* Blade templates
* Form Requests
* Middleware
* Services

Future versions may use an Abstract Syntax Tree (AST) parser for improved accuracy.

---

# Finding

A finding represents a detected issue.

Every finding contains:

* Rule ID
* Severity
* Confidence
* Title
* Description
* Recommendation
* File
* Line number
* Documentation links

Example:

```
AUTH001

Severity

Critical

File

routes/web.php

Line

42

Recommendation

Protect this route using the auth middleware.
```

---

# Severity Levels

Four severity levels are used.

```
Critical

High

Medium

Low
```

These determine:

* Console output
* Report summaries
* CI failure thresholds

---

# Confidence Levels

Confidence indicates how certain the scanner is.

```
High

Medium

Low
```

This helps distinguish verified issues from heuristic findings.

---

# Reports

The reporting layer is independent from scanners.

Supported formats:

* Markdown
* HTML
* JSON
* SARIF

Additional formats can be added without modifying scanners.

---

# Report Storage

Reports are stored under:

```
storage/

└── security-audit/

    ├── latest/

    └── history/

        ├── 2026-07-01_103522/

        ├── 2026-07-02_180422/

        └── ...
```

Every audit creates a timestamped report.

The latest report is always available through the `latest` directory.

---

# Configuration

Project configuration is published to:

```
config/security-audit.php
```

Configuration includes:

* Enabled scanners
* Enabled rules
* Report formats
* Output directory
* CI thresholds
* Ignore paths
* Ignore rules

---

# Command Flow

```
php artisan security:audit

↓

Load Configuration

↓

Discover Scanners

↓

Initialize Runtime

↓

Execute Scanners

↓

Collect Findings

↓

Calculate Statistics

↓

Generate Reports

↓

Display Summary
```

---

# Design Principles

## Framework Aware

Prefer Laravel runtime information over text searching.

---

## Modular

Every scanner should be independent.

---

## Single Responsibility

Each rule checks one security concern.

---

## Low False Positives

Only report issues with reasonable confidence.

---

## Extensible

Developers should be able to:

* Register scanners
* Add rules
* Add report formats

without modifying the core package.

---

## Testable

Every rule should have isolated unit tests.

Every scanner should have integration tests.

---

## Performance

Avoid unnecessary filesystem scans.

Reuse Laravel runtime information whenever possible.

Support partial scans for faster execution.

---

# Future Architecture

The long-term goal is to evolve into a reusable security engine where Laravel-specific functionality is implemented as scanners on top of a shared auditing core.

This architecture will allow additional framework implementations under the DefenseCore organization while keeping each repository focused on its respective ecosystem.
