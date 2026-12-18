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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-582135bc-28b8-4c7d-94ca-75f6b1b70dde` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-c7e2e272-8d34-404c-9bff-6a7a0c2073ea` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-1dc4efd1-cf9c-43b5-bde8-efe9b05b277b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d554fbcb-9d37-4647-bd26-d881cdf66b75` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-da005782-818b-433a-acea-271e4604c72f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-582135bc-28b8-4c7d-94ca-75f6b1b70dde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-582135bc-28b8-4c7d-94ca-75f6b1b70dde
Content-Type: application/json

--- request body ---
{"handle":"qa-7f15e168e0ee","displayName":"QA 7f15e168e0ee","password":"****","region":"in"}

--- response: 201 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-582135bc-28b8-4c7d-94ca-75f6b1b70dde
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-7f15e168e0ee
X-Served-Region: in
Content-Length: 181

{"id":"acc_7944d2aa-d078-4b3a-9333-aafe7f6f26a8","handle":"qa-7f15e168e0ee","displayName":"QA 7f15e168e0ee","region":"in","role":"user","createdAt":"2026-12-17T08:35:46.439051132Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c7e2e272-8d34-404c-9bff-6a7a0c2073ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7e2e272-8d34-404c-9bff-6a7a0c2073ea
Content-Type: application/json

--- request body ---
{"handle":"qa-7f15e168e0ee","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7e2e272-8d34-404c-9bff-6a7a0c2073ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7944d2aa-d078-4b3a-9333-aafe7f6f26a8"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1dc4efd1-cf9c-43b5-bde8-efe9b05b277b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dc4efd1-cf9c-43b5-bde8-efe9b05b277b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dc4efd1-cf9c-43b5-bde8-efe9b05b277b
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

{"id":"acc_7944d2aa-d078-4b3a-9333-aafe7f6f26a8","handle":"qa-7f15e168e0ee","displayName":"QA 7f15e168e0ee","region":"in","role":"user","createdAt":"2026-12-17T08:35:46.439051132Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d554fbcb-9d37-4647-bd26-d881cdf66b75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d554fbcb-9d37-4647-bd26-d881cdf66b75
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d554fbcb-9d37-4647-bd26-d881cdf66b75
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
correlation: qa-da005782-818b-433a-acea-271e4604c72f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da005782-818b-433a-acea-271e4604c72f
Content-Type: application/json

--- request body ---
{"handle":"qa-7f15e168e0ee","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da005782-818b-433a-acea-271e4604c72f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-da005782-818b-433a-acea-271e4604c72f"}
```
