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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-cc678218-44f9-4221-bfdb-f7011527016f` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-be7f3861-abfe-496b-b356-6447f4ac2662` |
| 3 | `GET /v1/accounts/me` | 200 | 10 | `qa-3df2c5d0-7cde-487b-9382-9df89bb1a922` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-f7604c93-24db-426b-8db0-830851485445` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-1e105cd8-31c1-4479-82ae-03c43e476a03` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc678218-44f9-4221-bfdb-f7011527016f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc678218-44f9-4221-bfdb-f7011527016f
Content-Type: application/json

--- request body ---
{"handle":"qa-606ee70eba8a","displayName":"QA 606ee70eba8a","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc678218-44f9-4221-bfdb-f7011527016f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-606ee70eba8a
X-Served-Region: in
Content-Length: 181

{"id":"acc_136cd7c1-cc97-4d16-ac95-8c3904daaeaa","handle":"qa-606ee70eba8a","displayName":"QA 606ee70eba8a","region":"in","role":"user","createdAt":"2026-12-28T09:57:16.901134242Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-be7f3861-abfe-496b-b356-6447f4ac2662

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be7f3861-abfe-496b-b356-6447f4ac2662
Content-Type: application/json

--- request body ---
{"handle":"qa-606ee70eba8a","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-be7f3861-abfe-496b-b356-6447f4ac2662
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_136cd7c1-cc97-4d16-ac95-8c3904daaeaa"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3df2c5d0-7cde-487b-9382-9df89bb1a922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3df2c5d0-7cde-487b-9382-9df89bb1a922
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3df2c5d0-7cde-487b-9382-9df89bb1a922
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

{"id":"acc_136cd7c1-cc97-4d16-ac95-8c3904daaeaa","handle":"qa-606ee70eba8a","displayName":"QA 606ee70eba8a","region":"in","role":"user","createdAt":"2026-12-28T09:57:16.901134242Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7604c93-24db-426b-8db0-830851485445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7604c93-24db-426b-8db0-830851485445
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7604c93-24db-426b-8db0-830851485445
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
correlation: qa-1e105cd8-31c1-4479-82ae-03c43e476a03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e105cd8-31c1-4479-82ae-03c43e476a03
Content-Type: application/json

--- request body ---
{"handle":"qa-606ee70eba8a","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e105cd8-31c1-4479-82ae-03c43e476a03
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e105cd8-31c1-4479-82ae-03c43e476a03"}
```
