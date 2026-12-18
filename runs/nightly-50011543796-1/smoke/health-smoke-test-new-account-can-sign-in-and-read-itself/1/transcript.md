# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 361 | `qa-b7b3e841-2478-46db-b84f-58aa2d225200` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-03304461-7692-4af3-8d6e-6f06e4d227a3` |
| 3 | `GET /v1/accounts/me` | 200 | 39 | `qa-fe77e1bd-75fd-4b17-87e4-13e8391c46a6` |
| 4 | `GET /v1/accounts/me` | 200 | 11 | `qa-c76096e7-1dbd-411e-b467-6dba910963dd` |
| 5 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-cc2cc091-ffcd-47de-a325-c699fc821747` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-16b38741-138b-4637-96fb-783185194c59` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b7b3e841-2478-46db-b84f-58aa2d225200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7b3e841-2478-46db-b84f-58aa2d225200
Content-Type: application/json

--- request body ---
{"handle":"qa-17ed965ed3c3","displayName":"QA 17ed965ed3c3","password":"****","region":"eu"}

--- response: 201 in 361 ms ---
Date: Thu, 17 Dec 2026 08:35:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7b3e841-2478-46db-b84f-58aa2d225200
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-17ed965ed3c3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_301456a6-8487-4dbd-8730-fbe42d126431","handle":"qa-17ed965ed3c3","displayName":"QA 17ed965ed3c3","region":"eu","role":"user","createdAt":"2026-12-17T08:35:40.717812157Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-03304461-7692-4af3-8d6e-6f06e4d227a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03304461-7692-4af3-8d6e-6f06e4d227a3
Content-Type: application/json

--- request body ---
{"handle":"qa-17ed965ed3c3","password":"****"}

--- response: 200 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-03304461-7692-4af3-8d6e-6f06e4d227a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_301456a6-8487-4dbd-8730-fbe42d126431"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe77e1bd-75fd-4b17-87e4-13e8391c46a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe77e1bd-75fd-4b17-87e4-13e8391c46a6
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe77e1bd-75fd-4b17-87e4-13e8391c46a6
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_301456a6-8487-4dbd-8730-fbe42d126431","handle":"qa-17ed965ed3c3","displayName":"QA 17ed965ed3c3","region":"eu","role":"user","createdAt":"2026-12-17T08:35:40.717812157Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-c76096e7-1dbd-411e-b467-6dba910963dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76096e7-1dbd-411e-b467-6dba910963dd
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c76096e7-1dbd-411e-b467-6dba910963dd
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_301456a6-8487-4dbd-8730-fbe42d126431","handle":"qa-17ed965ed3c3","displayName":"QA 17ed965ed3c3","region":"eu","role":"user","createdAt":"2026-12-17T08:35:40.717812157Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cc2cc091-ffcd-47de-a325-c699fc821747

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc2cc091-ffcd-47de-a325-c699fc821747
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cc2cc091-ffcd-47de-a325-c699fc821747
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-16b38741-138b-4637-96fb-783185194c59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16b38741-138b-4637-96fb-783185194c59
Content-Type: application/json

--- request body ---
{"handle":"qa-17ed965ed3c3","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16b38741-138b-4637-96fb-783185194c59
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16b38741-138b-4637-96fb-783185194c59"}
```
