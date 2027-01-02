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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-5ca70b2b-49fd-482e-9da6-2a74f9c602b6` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-46f091de-8232-4709-ba59-a8d8e8f802bb` |
| 3 | `GET /v1/accounts/me` | 200 | 11 | `qa-645f7e8c-3081-4285-bd8b-003d4fb1608b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ff1a8654-913d-4b74-8de8-9059a75236dc` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-bf3dbbd2-457d-41e9-856b-e5bc3742dfdb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ca70b2b-49fd-482e-9da6-2a74f9c602b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca70b2b-49fd-482e-9da6-2a74f9c602b6
Content-Type: application/json

--- request body ---
{"handle":"qa-ac55d35f80a2","displayName":"QA ac55d35f80a2","password":"****","region":"in"}

--- response: 201 in 33 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ca70b2b-49fd-482e-9da6-2a74f9c602b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-ac55d35f80a2
X-Served-Region: in
Content-Length: 181

{"id":"acc_781fc223-f4bf-49f6-9a56-12fd79765a60","handle":"qa-ac55d35f80a2","displayName":"QA ac55d35f80a2","region":"in","role":"user","createdAt":"2026-12-27T08:59:10.575505182Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-46f091de-8232-4709-ba59-a8d8e8f802bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46f091de-8232-4709-ba59-a8d8e8f802bb
Content-Type: application/json

--- request body ---
{"handle":"qa-ac55d35f80a2","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-46f091de-8232-4709-ba59-a8d8e8f802bb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_781fc223-f4bf-49f6-9a56-12fd79765a60"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-645f7e8c-3081-4285-bd8b-003d4fb1608b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-645f7e8c-3081-4285-bd8b-003d4fb1608b
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-645f7e8c-3081-4285-bd8b-003d4fb1608b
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

{"id":"acc_781fc223-f4bf-49f6-9a56-12fd79765a60","handle":"qa-ac55d35f80a2","displayName":"QA ac55d35f80a2","region":"in","role":"user","createdAt":"2026-12-27T08:59:10.575505182Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff1a8654-913d-4b74-8de8-9059a75236dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff1a8654-913d-4b74-8de8-9059a75236dc
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff1a8654-913d-4b74-8de8-9059a75236dc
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
correlation: qa-bf3dbbd2-457d-41e9-856b-e5bc3742dfdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf3dbbd2-457d-41e9-856b-e5bc3742dfdb
Content-Type: application/json

--- request body ---
{"handle":"qa-ac55d35f80a2","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf3dbbd2-457d-41e9-856b-e5bc3742dfdb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bf3dbbd2-457d-41e9-856b-e5bc3742dfdb"}
```
