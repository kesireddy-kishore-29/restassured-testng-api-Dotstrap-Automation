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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-6732ae58-2e8d-407d-b995-b0cefc5653d1` |
| 2 | `POST /v1/accounts` | 409 | 16 | `qa-6ac712f4-e346-4827-99d8-1834083209e2` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-19c2443a-5775-434e-9965-8bfe003696a8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-77d4c0ee-fdf4-4f79-a766-d416b62dc7c7` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-5acd2372-4290-438c-b713-6d43140f7a8c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6732ae58-2e8d-407d-b995-b0cefc5653d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6732ae58-2e8d-407d-b995-b0cefc5653d1
Content-Type: application/json

--- request body ---
{"handle":"qa-c827125563c9","displayName":"QA c827125563c9","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6732ae58-2e8d-407d-b995-b0cefc5653d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-c827125563c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7502e0f5-b5a2-43e7-8a4a-62436d38da7e","handle":"qa-c827125563c9","displayName":"QA c827125563c9","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.507405837Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6ac712f4-e346-4827-99d8-1834083209e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ac712f4-e346-4827-99d8-1834083209e2
Content-Type: application/json

--- request body ---
{"handle":"qa-c827125563c9","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ac712f4-e346-4827-99d8-1834083209e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-c827125563c9' is in use.","instance":"/v1/accounts","correlationId":"qa-6ac712f4-e346-4827-99d8-1834083209e2"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-19c2443a-5775-434e-9965-8bfe003696a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19c2443a-5775-434e-9965-8bfe003696a8
Content-Type: application/json

--- request body ---
{"handle":"qa-c827125563c9","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-19c2443a-5775-434e-9965-8bfe003696a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7502e0f5-b5a2-43e7-8a4a-62436d38da7e"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-77d4c0ee-fdf4-4f79-a766-d416b62dc7c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77d4c0ee-fdf4-4f79-a766-d416b62dc7c7
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-77d4c0ee-fdf4-4f79-a766-d416b62dc7c7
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
correlation: qa-5acd2372-4290-438c-b713-6d43140f7a8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5acd2372-4290-438c-b713-6d43140f7a8c
Content-Type: application/json

--- request body ---
{"handle":"qa-c827125563c9","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5acd2372-4290-438c-b713-6d43140f7a8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5acd2372-4290-438c-b713-6d43140f7a8c"}
```
