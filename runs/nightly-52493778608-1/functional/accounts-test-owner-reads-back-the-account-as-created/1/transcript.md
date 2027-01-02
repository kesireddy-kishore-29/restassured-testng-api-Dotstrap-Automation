# Transcript: The owner reads back exactly what was created

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#ownerReadsBackTheAccountAsCreated` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 324 | `qa-b71bea2f-94c1-4600-a37e-c0e2318fcc37` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-e44ac7df-55ac-4b05-af07-7204fee271b8` |
| 3 | `GET /v1/accounts/me` | 200 | 43 | `qa-90398597-0830-4ef6-843f-17c2264b0985` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5bf77f11-c67e-4ee4-abce-a6f0a935c149` |
| 5 | `POST /v1/auth/token` | 401 | 17 | `qa-7ac08bf0-3895-47e1-92c9-8fd66eb4b241` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b71bea2f-94c1-4600-a37e-c0e2318fcc37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b71bea2f-94c1-4600-a37e-c0e2318fcc37
Content-Type: application/json

--- request body ---
{"handle":"qa-88e8e3e77c6e","displayName":"QA 88e8e3e77c6e","password":"****","region":"in"}

--- response: 201 in 324 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b71bea2f-94c1-4600-a37e-c0e2318fcc37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-88e8e3e77c6e
X-Served-Region: in
Content-Length: 181

{"id":"acc_d6018105-0cd8-4b8d-8940-0718d4e2a9ef","handle":"qa-88e8e3e77c6e","displayName":"QA 88e8e3e77c6e","region":"in","role":"user","createdAt":"2026-12-29T09:44:24.328933993Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e44ac7df-55ac-4b05-af07-7204fee271b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e44ac7df-55ac-4b05-af07-7204fee271b8
Content-Type: application/json

--- request body ---
{"handle":"qa-88e8e3e77c6e","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e44ac7df-55ac-4b05-af07-7204fee271b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6018105-0cd8-4b8d-8940-0718d4e2a9ef"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-90398597-0830-4ef6-843f-17c2264b0985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90398597-0830-4ef6-843f-17c2264b0985
Content-Type: application/json

--- response: 200 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-90398597-0830-4ef6-843f-17c2264b0985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_d6018105-0cd8-4b8d-8940-0718d4e2a9ef","handle":"qa-88e8e3e77c6e","displayName":"QA 88e8e3e77c6e","region":"in","role":"user","createdAt":"2026-12-29T09:44:24.328933993Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5bf77f11-c67e-4ee4-abce-a6f0a935c149

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bf77f11-c67e-4ee4-abce-a6f0a935c149
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5bf77f11-c67e-4ee4-abce-a6f0a935c149
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-7ac08bf0-3895-47e1-92c9-8fd66eb4b241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ac08bf0-3895-47e1-92c9-8fd66eb4b241
Content-Type: application/json

--- request body ---
{"handle":"qa-88e8e3e77c6e","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ac08bf0-3895-47e1-92c9-8fd66eb4b241
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7ac08bf0-3895-47e1-92c9-8fd66eb4b241"}
```
