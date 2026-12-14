---
name: security-checks
description: Security patterns and detection rules for automated code review. Automatically loaded when performing security reviews, checking for vulnerabilities, or when "security check", "vulnerability", "CVE", "security patterns", or "security audit" are mentioned.
---

# Security Checks

## Stable Detection Patterns

1. **Hardcoded Credentials** (Critical, always blocked): API keys, passwords, tokens, secrets in source. Search: string literals with `password`, `secret`, `api_key`, `token`, `apiKey`, `API_KEY`; `Bearer` or `Basic` followed by base64-like strings; AWS access keys (`AKIA...`); private key headers (`-----BEGIN`).
2. **SQL Injection** (Critical): user input concatenated into SQL instead of parameters. Search: string concatenation or template literals with SQL keywords (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `WHERE`) and interpolated variables.
3. **Cross-Site Scripting** (High): unescaped user input in HTML. Search: `innerHTML`, `dangerouslySetInnerHTML`, `document.write`, `eval()` with user-controlled input, unsanitized template literals in HTML context.
4. **Path Traversal** (High): user input in file system paths. Search: `fs.readFile`, `fs.writeFile`, `path.join`, `path.resolve` with user-controlled segments; `../` in path inputs without validation. A bare `resolved.startsWith(allowedDir)` also admits a sibling such as `/data-evil`; it needs `allowedDir + path.sep`.
5. **Insecure Deserialization** (High): untrusted data deserialized without validation. Search: `JSON.parse` on external input without schema validation, `eval()` for parsing, `unserialize` on user data, YAML through an unsafe loader (PyYAML `yaml.load` without `SafeLoader`, js-yaml before v4 `load`; use `yaml.safe_load` / js-yaml v4 `load`).
6. **Weak Cryptography** (High for passwords, Medium otherwise): `MD5`, `SHA1` for password hashing or security tokens; `DES`, `3DES`, `RC4`, `ECB` mode; symmetric keys below 128 bits. Fix: passwords with bcrypt (cost 12) or argon2; encryption with `aes-256-gcm` and a fresh IV.
7. **Server-Side Request Forgery** (High): user-controlled URLs in server-side requests. Search: `fetch`, `axios`, `http.get`, `request` with a user-provided URL or hostname; URLs built from user input without an allowlist.
8. **Open Redirects** (Medium): `res.redirect`, `window.location`, `location.href` with user input; `returnUrl`, `redirectTo`, `next` parameters used directly. Fix: resolve against the app's origin (`new URL(target, APP_ORIGIN)`) and redirect only when `url.origin === APP_ORIGIN`; `startsWith('/')` lets `//evil.com` through.

## Trend-Sensitive Patterns

Verify current advisories with WebSearch.

9. **Dependency Vulnerabilities** (Critical to Low by CVE): check `package.json`, `requirements.txt`, `go.mod` or equivalent. Queries: `"[package-name] CVE [current-year]"`, `"[package-name] security advisory"`, `"npm audit [package-name]"`.
10. **API Key Exposure** (Critical for production keys, High for development): keys in client bundles (`public/`, `static/`, client-side imports), in git history (`git log -p --all -S "API_KEY"`), in committed `.env` files, or in `NEXT_PUBLIC_`, `VITE_`, `REACT_APP_` variables.
11. **JWT Misconfigurations** (Critical for `none`, High for weak secret or no expiry): `algorithm: "none"`, `algorithms: ["HS256", "none"]`, missing `expiresIn`, symmetric secrets under 256 bits, `verify: false`, missing audience/issuer validation.

## Severity Classification Guide

| Severity | Impact |
|----------|--------|
| **Critical** | Direct exploitation possible, data breach risk |
| **High** | Exploitable with moderate effort, significant impact |
| **Medium** | Limited exploitability or impact |
| **Low** | Minimal risk, defense-in-depth improvement |

The review verdict is decided by `security-reviewer` (Verdict Criteria), not by this table.
