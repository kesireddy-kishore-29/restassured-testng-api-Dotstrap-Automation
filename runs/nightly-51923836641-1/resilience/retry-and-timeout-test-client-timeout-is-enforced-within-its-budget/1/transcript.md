# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 337 | `qa-bb0d68a2-f041-42fb-929e-96e3dd3feabd` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-07d175cb-fb88-4fae-93a4-a0a7c2d1faa0` |
| 3 | `GET /v1/accounts/me` | error | 808 | `qa-e4d9e3ca-43ae-47f2-9483-811f42d947d3` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-c2323ec3-5693-4529-8a93-e98940f6f60b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-10e40741-7040-4f5a-aa73-0ab11b69b647` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-40868890-49ff-450e-9bcc-7a1a9e0778f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bb0d68a2-f041-42fb-929e-96e3dd3feabd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb0d68a2-f041-42fb-929e-96e3dd3feabd
Content-Type: application/json

--- request body ---
{"handle":"qa-658ddfa78c87","displayName":"QA 658ddfa78c87","password":"****","region":"eu"}

--- response: 201 in 337 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb0d68a2-f041-42fb-929e-96e3dd3feabd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-658ddfa78c87
X-Served-Region: eu
Content-Length: 181

{"id":"acc_15a9ad4f-c9b1-48b9-96bb-672aaa9c4505","handle":"qa-658ddfa78c87","displayName":"QA 658ddfa78c87","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.090572472Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-07d175cb-fb88-4fae-93a4-a0a7c2d1faa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07d175cb-fb88-4fae-93a4-a0a7c2d1faa0
Content-Type: application/json

--- request body ---
{"handle":"qa-658ddfa78c87","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-07d175cb-fb88-4fae-93a4-a0a7c2d1faa0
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15a9ad4f-c9b1-48b9-96bb-672aaa9c4505"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4d9e3ca-43ae-47f2-9483-811f42d947d3

--- request headers ---
Accept: application/json
X-Fault-Key: ecc5382f-27c4-45d9-8332-30be81f979f7
X-Fault: latency=4000
X-Correlation-Id: qa-e4d9e3ca-43ae-47f2-9483-811f42d947d3
Content-Type: application/json

--- response: none in 808 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2323ec3-5693-4529-8a93-e98940f6f60b

--- request headers ---
Accept: application/json
X-Fault-Key: ecc5382f-27c4-45d9-8332-30be81f979f7
X-Fault: latency=4000
X-Correlation-Id: qa-c2323ec3-5693-4529-8a93-e98940f6f60b
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10e40741-7040-4f5a-aa73-0ab11b69b647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10e40741-7040-4f5a-aa73-0ab11b69b647
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10e40741-7040-4f5a-aa73-0ab11b69b647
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-40868890-49ff-450e-9bcc-7a1a9e0778f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40868890-49ff-450e-9bcc-7a1a9e0778f6
Content-Type: application/json

--- request body ---
{"handle":"qa-658ddfa78c87","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40868890-49ff-450e-9bcc-7a1a9e0778f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40868890-49ff-450e-9bcc-7a1a9e0778f6"}
```
