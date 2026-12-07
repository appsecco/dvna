# DVNA Threat Model

## 1. Application Overview
- App: DVNA (Damn Vulnerable Node Application)
- Stack: Node.js, Express
- Purpose: intentionally vulnerable app used for security testing

## 2. Security Requirements
1. No secrets are stored in source code.
2. All user input is validated.
3. All dependencies are scanned for known vulnerabilities.
4. Container images are scanned before publishing.
5. Code is reviewed via Pull Request before merging.

## 3. Threat Modeling (STRIDE)
| STRIDE | DVNA weakness | Impact |
|---|---|---|
| Spoofing | Broken Authentication | Attacker logs in as another user |
| Tampering | Injection, CSRF, Insecure Deserialization | Data or commands altered |
| Repudiation | Insufficient Logging | Attacks leave no trace |
| Information Disclosure | Sensitive Data Exposure, XXE, Misconfiguration | Secrets and files leak |
| Denial of Service | No rate limiting | App becomes unavailable |
| Elevation of Privilege | Broken Access Control | Normal user gets admin actions |

## 4. Security Rules
1. No merge to master without Pull Request review.
2. Secret found = build fails.
3. Critical or High vulnerability in image = release blocked.
4. Only scanned images get published.

## 5. API Risk Review
| Area | Risk | Planned tool |
|---|---|---|
| Search and forms | SQL injection, XSS | Semgrep |
| System tools (ping) | Command injection | Semgrep |
| Login and session | Weak authentication | PR review |
| User data | Sensitive data exposure | Gitleaks |
| XML import | XXE | Semgrep |
| Profile edit | Broken access control | PR review, tests |
| npm packages | Known vulnerable libraries | Dependabot, Trivy |
| Redirect URL | Unvalidated redirects | Semgrep |
