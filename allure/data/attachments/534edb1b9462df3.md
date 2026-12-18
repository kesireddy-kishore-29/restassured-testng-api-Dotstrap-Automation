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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-ed94a36d-0ea7-4cd0-b0cb-2ea2ae6e7c51` |
| 2 | `POST /v1/auth/token` | 200 | 47 | `qa-01295d65-0d57-4022-90a2-5cd265f16209` |
| 3 | `GET /v1/accounts/me` | 200 | 17 | `qa-48c3a8f9-f0b8-4ac0-9e6c-0d44432ba04e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-4eb8eb48-5137-4217-81df-d7a6a38be36c` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-17b6b415-3615-4ec4-924b-b9c3d475c95d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ed94a36d-0ea7-4cd0-b0cb-2ea2ae6e7c51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed94a36d-0ea7-4cd0-b0cb-2ea2ae6e7c51
Content-Type: application/json

--- request body ---
{"handle":"qa-bc05743c7df0","displayName":"QA bc05743c7df0","password":"****","region":"in"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed94a36d-0ea7-4cd0-b0cb-2ea2ae6e7c51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-bc05743c7df0
X-Served-Region: in
Content-Length: 181

{"id":"acc_32c1159a-a40e-4c20-974f-875bf7b2baf6","handle":"qa-bc05743c7df0","displayName":"QA bc05743c7df0","region":"in","role":"user","createdAt":"2026-12-18T08:28:08.553168952Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-01295d65-0d57-4022-90a2-5cd265f16209

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01295d65-0d57-4022-90a2-5cd265f16209
Content-Type: application/json

--- request body ---
{"handle":"qa-bc05743c7df0","password":"****"}

--- response: 200 in 47 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-01295d65-0d57-4022-90a2-5cd265f16209
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32c1159a-a40e-4c20-974f-875bf7b2baf6"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-48c3a8f9-f0b8-4ac0-9e6c-0d44432ba04e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48c3a8f9-f0b8-4ac0-9e6c-0d44432ba04e
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-48c3a8f9-f0b8-4ac0-9e6c-0d44432ba04e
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

{"id":"acc_32c1159a-a40e-4c20-974f-875bf7b2baf6","handle":"qa-bc05743c7df0","displayName":"QA bc05743c7df0","region":"in","role":"user","createdAt":"2026-12-18T08:28:08.553168952Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4eb8eb48-5137-4217-81df-d7a6a38be36c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eb8eb48-5137-4217-81df-d7a6a38be36c
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4eb8eb48-5137-4217-81df-d7a6a38be36c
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
correlation: qa-17b6b415-3615-4ec4-924b-b9c3d475c95d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17b6b415-3615-4ec4-924b-b9c3d475c95d
Content-Type: application/json

--- request body ---
{"handle":"qa-bc05743c7df0","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17b6b415-3615-4ec4-924b-b9c3d475c95d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17b6b415-3615-4ec4-924b-b9c3d475c95d"}
```
