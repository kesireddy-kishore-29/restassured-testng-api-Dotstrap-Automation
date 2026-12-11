# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-b636e282-7a03-431a-9437-c85c8fefd4a4` |
| 2 | `POST /v1/accounts` | 409 | 19 | `qa-c8ca41bb-febf-4ee6-9608-fce3ffff1ca7` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-0275478c-31ca-4719-8dcb-072bd3643a90` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-493fa6e7-0dec-4fce-996f-d2c0d33975cb` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-b21f2c76-0c71-4b79-8cc1-fd4fc390975a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b636e282-7a03-431a-9437-c85c8fefd4a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b636e282-7a03-431a-9437-c85c8fefd4a4
Content-Type: application/json

--- request body ---
{"handle":"qa-e2b5d23acb40","displayName":"QA e2b5d23acb40","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-b636e282-7a03-431a-9437-c85c8fefd4a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-e2b5d23acb40
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf2c3095-6e70-458e-bf34-1c5973a2b6d2","handle":"qa-e2b5d23acb40","displayName":"QA e2b5d23acb40","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.041082357Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c8ca41bb-febf-4ee6-9608-fce3ffff1ca7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8ca41bb-febf-4ee6-9608-fce3ffff1ca7
Content-Type: application/json

--- request body ---
{"handle":"qa-e2b5d23acb40","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8ca41bb-febf-4ee6-9608-fce3ffff1ca7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-e2b5d23acb40' is in use.","instance":"/v1/accounts","correlationId":"qa-c8ca41bb-febf-4ee6-9608-fce3ffff1ca7"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0275478c-31ca-4719-8dcb-072bd3643a90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0275478c-31ca-4719-8dcb-072bd3643a90
Content-Type: application/json

--- request body ---
{"handle":"qa-e2b5d23acb40","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-0275478c-31ca-4719-8dcb-072bd3643a90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf2c3095-6e70-458e-bf34-1c5973a2b6d2"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-493fa6e7-0dec-4fce-996f-d2c0d33975cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-493fa6e7-0dec-4fce-996f-d2c0d33975cb
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-493fa6e7-0dec-4fce-996f-d2c0d33975cb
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b21f2c76-0c71-4b79-8cc1-fd4fc390975a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b21f2c76-0c71-4b79-8cc1-fd4fc390975a
Content-Type: application/json

--- request body ---
{"handle":"qa-e2b5d23acb40","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b21f2c76-0c71-4b79-8cc1-fd4fc390975a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b21f2c76-0c71-4b79-8cc1-fd4fc390975a"}
```
