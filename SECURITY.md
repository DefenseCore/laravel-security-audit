# Security Policy

## Supported Versions

Security fixes are provided for the latest stable release of Laravel Security Audit.

| Version                          | Supported             |
| -------------------------------- | --------------------- |
| Latest Stable                    | YES                   |
| Previous Major (when applicable) | Critical fixes only |
| Older Versions                   | NO                    |

Users are encouraged to upgrade to the latest release before reporting security issues.

---

# Reporting a Vulnerability

If you discover a security vulnerability in Laravel Security Audit, **please do not create a public GitHub issue**.

Instead, report it privately by using one of the following methods:

* GitHub Security Advisories (preferred)
* Private security contact (to be added)
* Email (to be added)

Please include as much information as possible:

* Package version
* Laravel version
* PHP version
* Operating system
* Steps to reproduce
* Proof of concept (if available)
* Expected behavior
* Actual behavior
* Potential impact

The more information provided, the faster the issue can be investigated.

---

# Response Process

Once a report is received:

1. The report will be acknowledged.
2. The issue will be reproduced and validated.
3. A severity assessment will be performed.
4. A fix will be developed.
5. A new release will be published.
6. The reporter will be credited (unless anonymity is requested).

---

# Coordinated Disclosure

Please allow time for the issue to be investigated and fixed before publicly disclosing the vulnerability.

Public disclosure before a fix is available may unnecessarily expose users to risk.

---

# Scope

This policy applies only to vulnerabilities in the Laravel Security Audit package itself.

Examples include:

* Remote code execution
* Arbitrary file access
* Command injection
* Privilege escalation
* Information disclosure
* Authentication bypass
* Denial of service
* Dependency vulnerabilities affecting the package

This policy does **not** cover vulnerabilities discovered in applications scanned by Laravel Security Audit. Those findings should be reported to the maintainers of the affected application.

---

# False Positives

Laravel Security Audit is a static and runtime analysis tool.

False positives and false negatives are possible.

If you believe a rule:

* incorrectly reports a vulnerability,
* misses a security issue, or
* produces inaccurate results,

please open a GitHub Issue with:

* Rule ID (for example `AUTH001`)
* Package version
* Laravel version
* Minimal reproduction project or code sample
* Expected result
* Actual result

These reports help improve rule accuracy over time.

---

# Responsible Use

Laravel Security Audit is intended for:

* Security auditing
* Secure development
* Continuous Integration (CI)
* Code review
* Developer education

It should only be used on applications and systems that you own or are explicitly authorized to assess.

Users are responsible for ensuring they have permission before scanning any application.

---

# Security Best Practices

For the most effective results:

* Keep Laravel updated.
* Keep PHP updated.
* Run `composer audit` regularly.
* Review audit reports before deployment.
* Integrate security audits into CI/CD pipelines.
* Apply the principle of least privilege.
* Follow OWASP recommendations.

---

# Security Updates

Security fixes will be released as soon as reasonably possible.

Critical vulnerabilities may result in an immediate patch release outside the normal release schedule.

Users should subscribe to GitHub releases and security advisories to receive update notifications.

---

# Acknowledgements

We appreciate responsible disclosure and thank everyone who helps improve the security of Laravel Security Audit and the Laravel ecosystem.
