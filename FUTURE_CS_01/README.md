# Website Vulnerability Assessment Report

Task 1 · Cyber Security track · Kabilesh

## Executive summary

The assessment found weaknesses in transport security: the HTTPS certificate failed validation as expired, and the site is also served unencrypted. These should be fixed first, followed by cookie and header hardening.

Result: 2 High, 2 Medium, 2 Low.

## Scope and target

Target: http://demo.testfire.net (Altoro Mutual, a deliberately vulnerable public demo site), IP 65.61.137.117

Date of testing: 29 December 2026

Non-intrusive checks only: HTTP requests and a service scan of the top 100 TCP ports. No exploitation, login attempts or active web scanning.

## Method

- Python script requesting pages and recording status codes and headers
- Nmap 7.993: nmap -sV --top-ports 100
- Manual review of the recorded output

## Risk rating criteria

| Rating | Meaning | Fix time |
|---|---|---|
| High | Direct risk of data theft or account takeover | Immediately |
| Medium | Exploitable with extra conditions | Within 30 days |
| Low | Small exposure that helps an attacker | Next release |

## Findings summary

| # | Finding | Risk |
|---|---|---|
| 1 | HTTPS certificate has expired | High |
| 2 | Site is served over plain HTTP without redirect | High |
| 3 | Session cookie lacks Secure and SameSite | Medium |
| 4 | Security headers are missing on the HTTP response | Medium |
| 5 | Additional web port 8080 is exposed | Low |
| 6 | Server technology is disclosed | Low |

## Detailed findings

### 1. HTTPS certificate has expired (High)

**OWASP category:** A02:2021 Cryptographic Failures

**Evidence:**

```text
GET https://demo.testfire.net/
ERROR: SSL: CERTIFICATE_VERIFY_FAILED, certificate has expired
```

**What it means:** The certificate that proves the site's identity is past its validity date.

**Business impact:** Visitors see warnings or clients refuse to connect. Users who learn to click past warnings are easier to intercept.

**Remediation:**

1. Issue a new certificate
2. Automate renewal
3. Alert before expiry

**How to verify:** A normal HTTPS request succeeds with no certificate error.

### 2. Site is served over plain HTTP without redirect (High)

**OWASP category:** A02:2021 Cryptographic Failures

**Evidence:**

```text
GET http://demo.testfire.net/
Status: 200
Final URL: http://demo.testfire.net/
```

**What it means:** The site answers over an unencrypted connection and does not move visitors to HTTPS.

**Business impact:** On a shared network, traffic such as logins and session cookies can be read or changed.

**Remediation:**

1. Fix the certificate first
2. Redirect all HTTP requests to HTTPS with a 301
3. Add Strict-Transport-Security on HTTPS

**How to verify:** http:// requests return 301 to https://.

### 3. Session cookie lacks Secure and SameSite (Medium)

**OWASP category:** A05:2021 Security Misconfiguration

**Evidence:**

```text
Set-Cookie: JSESSIONID=...; Path=/; HttpOnly
```

**What it means:** HttpOnly is set, which is good, but the cookie may also travel over HTTP and no cross-site rule is declared.

**Business impact:** An intercepted session cookie could let someone act as the user.

**Remediation:**

1. Add the Secure flag
2. Add SameSite=Lax
3. Regenerate the session ID at login

**How to verify:** Set-Cookie shows Secure, HttpOnly and SameSite.

### 4. Security headers are missing on the HTTP response (Medium)

**OWASP category:** A05:2021 Security Misconfiguration

**Evidence:**

```text
Response headers: no Content-Security-Policy, X-Frame-Options or X-Content-Type-Options
```

**What it means:** The browser is given no extra rules against script injection, framing or content-type guessing.

**Business impact:** Other weaknesses, such as injected script or clickjacking, become easier to exploit.

**Remediation:**

1. Add Content-Security-Policy, starting in report-only mode
2. Add frame-ancestors 'none' or X-Frame-Options: DENY
3. Add X-Content-Type-Options: nosniff

**How to verify:** The headers appear on every response.

### 5. Additional web port 8080 is exposed (Low)

**OWASP category:** A05:2021 Security Misconfiguration

**Evidence:**

```text
80/tcp open, 443/tcp open, 8080/tcp open, 8443/tcp closed
```

**What it means:** A third web entry point is reachable from the internet.

**Business impact:** Every extra entry point needs the same protection and monitoring and is easy to overlook.

**Remediation:**

1. Confirm whether port 8080 is needed
2. If not, close it or restrict it with the firewall

**How to verify:** A repeat Nmap scan no longer shows 8080 open.

### 6. Server technology is disclosed (Low)

**OWASP category:** A05:2021 Security Misconfiguration

**Evidence:**

```text
Server: Apache-Coyote/1.1
Nmap: Apache Tomcat/Coyote JSP engine 1.1
```

**What it means:** Responses reveal the server software. The 1.1 is the connector label, not proof of an old Tomcat version.

**Business impact:** It helps an attacker choose which known flaws to try.

**Remediation:**

1. Remove or genericise the Server header
2. Keep Tomcat patched

**How to verify:** The Server header no longer names the product.

## Positive observations

- The session cookie has the HttpOnly flag.
- 96 of the 100 scanned ports were filtered.

## Remediation plan

| Priority | Action | When |
|---|---|---|
| 1 | Issue a new certificate | Immediately |
| 2 | Fix the certificate first | Immediately |
| 3 | Add the Secure flag | 30 days |
| 4 | Add Content-Security-Policy, starting in report-only mode | 30 days |
| 5 | Confirm whether port 8080 is needed | Next release |
| 6 | Remove or genericise the Server header | Next release |

## Limitations

- OWASP ZAP passive scan and browser DevTools review are not included in this version.
- Headers on HTTPS pages were not recorded because certificate validation failed.
- Only the home page and one non-existent path were requested.
- The path /login.php returned 404 and is not treated as a finding.

## Conclusion

Renewing the certificate and enforcing HTTPS remove the largest risks. The remaining items are configuration changes that can follow.

## References

- OWASP Top 10: https://owasp.org/Top10/
- OWASP API Security: https://owasp.org/API-Security/
- Nmap: https://nmap.org/book/

## Repository contents

- README.md: this report
- index.html: print-ready version
- evidence.txt: raw output from the test run
