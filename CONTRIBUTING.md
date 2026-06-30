# Contributing

First, thank you for considering contributing to Laravel Security Audit.

Our goal is to build the most comprehensive open-source security auditing tool for Laravel. Whether you're fixing bugs, improving documentation, adding security rules, or proposing new scanners, your contributions are welcome.

---

# Ways to Contribute

You can contribute by:

* Reporting bugs
* Suggesting new security rules
* Improving existing rules
* Adding new scanners
* Improving documentation
* Writing tests
* Optimizing performance
* Reviewing pull requests
* Improving report formats

---

# Development Setup

Clone the repository.

```bash
git clone https://github.com/DefenseCore/laravel-security-audit.git
```

Install dependencies.

```bash
composer install
```

Run the test suite.

```bash
composer test
```

Run static analysis.

```bash
composer analyse
```

Run code style checks.

```bash
composer pint
```

---

# Branch Naming

Please use descriptive branch names.

Examples:

```text
feature/authentication-scanner

feature/xss-rules

feature/html-report

fix/auth001

fix/report-generator

docs/rules

refactor/scanner-engine
```

---

# Pull Requests

Before opening a Pull Request, ensure that:

* The code builds successfully.
* All tests pass.
* New functionality includes tests.
* Documentation has been updated.
* Public APIs are documented.
* Existing functionality is not broken.

Pull requests should focus on a single feature or fix whenever possible.

---

# Coding Standards

Follow Laravel and PSR standards.

General guidelines:

* Use strict types.
* Prefer dependency injection.
* Keep classes focused.
* Avoid global state.
* Prefer composition over inheritance.
* Write self-documenting code.
* Keep methods small.
* Add PHPDoc where it improves clarity.

---

# Scanner Architecture

Every security area should have its own scanner.

Example:

```text
AuthenticationScanner

AuthorizationScanner

RouteScanner

MiddlewareScanner

ConfigurationScanner
```

Scanners should coordinate work, not implement detection logic directly.

---

# Rule Architecture

Each rule should check **one** security concern.

Good:

```text
AUTH001

Missing Authentication Middleware
```

Avoid:

```text
Authentication Scanner

Checks 25 unrelated issues
```

Small rules are easier to:

* Test
* Review
* Maintain
* Reuse
* Disable

---

# Rule Naming

Rule IDs follow a stable naming convention.

Examples:

```text
AUTH001

AUTH002

AUTHZ001

ROUTE001

MW001

CTRL001

REQ001

MODEL001

DB001

SQL001

XSS001

UPLOAD001

CONFIG001

HEADER001

DEP001
```

Rule IDs must never be reused.

---

# Adding a New Rule

Every rule should include:

* Rule ID
* Title
* Category
* Severity
* Confidence
* Description
* Recommendation
* Documentation references
* Tests

Every rule should generate a single finding.

---

# Severity Guidelines

Use severity consistently.

## Critical

Immediate exploitation or significant security impact.

Examples:

* Missing authentication
* SQL Injection
* Remote Code Execution

---

## High

Serious security weakness.

Examples:

* Missing authorization
* Dangerous file uploads
* CSRF protection disabled

---

## Medium

Security improvement recommended.

Examples:

* Missing security headers
* Weak validation
* Missing rate limiting

---

## Low

Best practice improvement.

Examples:

* Configuration recommendations
* Minor hardening suggestions

---

# Confidence Guidelines

## High

Confirmed through Laravel runtime inspection.

## Medium

Strong indication from source code analysis.

## Low

Heuristic finding that requires manual review.

---

# Testing

Every scanner should have integration tests.

Every rule should have unit tests.

Avoid introducing rules without test coverage.

When fixing bugs, add a regression test that reproduces the original issue.

---

# Performance

Performance is an important project goal.

Contributors should:

* Avoid unnecessary filesystem scans.
* Reuse Laravel runtime information where possible.
* Cache expensive operations during a scan.
* Minimize memory usage.
* Keep repeated work to a minimum.

Large applications should remain practical to audit.

---

# Backwards Compatibility

Public APIs should remain stable.

This includes:

* Rule IDs
* Configuration keys
* Report formats (where practical)
* CLI commands
* Exit codes

Breaking changes should only occur in major releases.

---

# Documentation

Documentation is part of every contribution.

If your change affects users, update the appropriate documentation.

Examples:

* README.md
* FEATURES.md
* RULES.md
* ARCHITECTURE.md
* ROADMAP.md

---

# Issue Reporting

When reporting a bug, please include:

* Package version
* Laravel version
* PHP version
* Operating system
* Steps to reproduce
* Expected result
* Actual result

If possible, include a minimal reproducible example.

---

# Feature Requests

Before proposing a new feature:

* Search existing issues.
* Explain the problem it solves.
* Describe the proposed solution.
* Consider backwards compatibility.
* Explain how it fits into the existing architecture.

---

# Design Principles

Every contribution should align with the project's core principles:

* Framework-aware over language-aware
* Low false positives
* Actionable recommendations
* Modular architecture
* Extensible rule engine
* Fast execution
* Clear reporting
* Excellent developer experience

When in doubt, prioritize accuracy, maintainability, and developer trust over adding more rules.

---

# Code of Conduct

Please be respectful and constructive when interacting with other contributors.

We welcome contributors of all experience levels and aim to foster a collaborative, inclusive, and professional open-source community.
