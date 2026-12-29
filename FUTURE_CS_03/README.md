# API Security Risk Analysis Report

Task 3 · Cyber Security track · Kabilesh

## Executive summary

The API serves user records and accepts write requests without any credentials. That is intentional for a mock service, but the same design in a real product would be a serious data protection failure.

Result: 1 High, 2 Medium, 2 Low.

## Scope and target

Target: https://jsonplaceholder.typicode.com (public mock API with fictional data)

Date of testing: 29 December 2026

Low-volume GET and POST requests to public endpoints. No load or intrusive testing.

## Method

- Python script calling /users, /users/2, /posts/1, a missing path and POST /posts
- Review of status codes, response bodies and headers
- Ten sequential requests to observe rate limiting

## Risk rating criteria

| Rating | Meaning | Fix time |
|---|---|---|
| High | Direct risk of data theft or account takeover | Immediately |
| Medium | Exploitable with extra conditions | Within 30 days |
| Low | Small exposure that helps an attacker | Next release |

## Findings summary

| # | Finding | Risk |
|---|---|---|
| 1 | Personal data is returned without authentication | High |
| 2 | Responses expose more fields than needed | Medium |
| 3 | Invalid input is accepted | Medium |
| 4 | Rate limit is very high | Low |
| 5 | Framework is disclosed | Low |

## Detailed findings

### 1. Personal data is returned without authentication (High)

**OWASP category:** API2:2023 Broken Authentication

**Evidence:**

```text
GET /users (no token) -> 200
includes name, email, address, geo, phone
```

**What it means:** Anyone can request the user list. The data here is fictional; the rating applies to the same design with real data.

**Business impact:** In production this would be a data breach: phishing, fraud and legal exposure.

**Remediation:**

1. Require a valid token
2. Check on the server that the caller may view each record
3. Paginate and limit list endpoints

**How to verify:** A request without a token returns 401.

### 2. Responses expose more fields than needed (Medium)

**OWASP category:** API3:2023 Broken Object Property Level Authorization

**Evidence:**

```text
GET /users/2 -> email, street, geo coordinates, phone, company
```

**What it means:** Full records are sent even if a screen only needs a name.

**Business impact:** More data leaks if any request is abused.

**Remediation:**

1. Define a response schema per endpoint
2. Return only the required fields

**How to verify:** Responses contain only approved fields.

### 3. Invalid input is accepted (Medium)

**OWASP category:** API8:2023 Security Misconfiguration (input validation)

**Evidence:**

```text
POST /posts {"userId": -1, "title": ""} -> 201 Created
```

**What it means:** A negative user ID and an empty title were accepted. This mock API does not really save writes.

**Business impact:** A real service would store bad or forged records and trust a user ID supplied by the caller.

**Remediation:**

1. Validate type, range and length
2. Take the user ID from the token, not the request body
3. Return 400 for invalid input

**How to verify:** The same request returns 400 (or 401 without a token).

### 4. Rate limit is very high (Low)

**OWASP category:** API4:2023 Unrestricted Resource Consumption

**Evidence:**

```text
x-ratelimit-limit: 3600000
10 requests -> all 200
```

**What it means:** A limit is advertised but it is very generous. Ten requests, several served from cache, cannot show when it is enforced.

**Business impact:** Bulk scraping or abuse may go unchecked.

**Remediation:**

1. Set limits suited to real use, per client and per endpoint
2. Return 429 when exceeded

**How to verify:** An agreed load test receives 429 above the limit.

### 5. Framework is disclosed (Low)

**OWASP category:** API8:2023 Security Misconfiguration

**Evidence:**

```text
x-powered-by: Express
```

**What it means:** The response names the server framework.

**Business impact:** It helps an attacker target known weaknesses.

**Remediation:**

1. In Express, call app.disable('x-powered-by')

**How to verify:** The header is absent.

## Positive observations

- All requests used HTTPS.
- x-content-type-options: nosniff is set.
- The missing path returned 404 with an empty body and no internal details.
- Rate limit headers are present.

## Remediation plan

| Priority | Action | When |
|---|---|---|
| 1 | Require a valid token | Immediately |
| 2 | Define a response schema per endpoint | 30 days |
| 3 | Validate type, range and length | 30 days |
| 4 | Set limits suited to real use, per client and per endpoint | Next release |
| 5 | In Express, call app.disable('x-powered-by') | Next release |

## Limitations

- The API has no login, so tokens, keys and authorization between users could not be tested.
- Writes are simulated, so stored data effects could not be confirmed.
- CORS behaviour was not tested: no Origin header was sent.
- Testing used a script, not Postman.

## Conclusion

Authentication and minimal responses are the first priorities, followed by validation and tighter limits.

## References

- OWASP Top 10: https://owasp.org/Top10/
- OWASP API Security: https://owasp.org/API-Security/
- Nmap: https://nmap.org/book/

## Repository contents

- README.md: this report
- index.html: print-ready version
- evidence.txt: raw output from the test run
