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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-90772e56-ace1-4ac2-ae22-b6dc1ad9a8ba` |
| 2 | `POST /v1/accounts` | 409 | 13 | `qa-cabda8eb-2d14-441c-bee3-31ed21ec156c` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-f5440df9-8cbe-461f-b7a5-75181d7393a1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-9c5ab7f2-356f-416a-aed4-8ad7a7613d01` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-0a599043-a44c-455d-b56a-aab04f62f93f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-90772e56-ace1-4ac2-ae22-b6dc1ad9a8ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90772e56-ace1-4ac2-ae22-b6dc1ad9a8ba
Content-Type: application/json

--- request body ---
{"handle":"qa-665a19a73330","displayName":"QA 665a19a73330","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-90772e56-ace1-4ac2-ae22-b6dc1ad9a8ba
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
Location: /v1/accounts/qa-665a19a73330
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18644f46-739f-4091-af94-3796598011fe","handle":"qa-665a19a73330","displayName":"QA 665a19a73330","region":"eu","role":"user","createdAt":"2026-12-16T13:34:37.760442951Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cabda8eb-2d14-441c-bee3-31ed21ec156c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cabda8eb-2d14-441c-bee3-31ed21ec156c
Content-Type: application/json

--- request body ---
{"handle":"qa-665a19a73330","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cabda8eb-2d14-441c-bee3-31ed21ec156c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-665a19a73330' is in use.","instance":"/v1/accounts","correlationId":"qa-cabda8eb-2d14-441c-bee3-31ed21ec156c"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f5440df9-8cbe-461f-b7a5-75181d7393a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5440df9-8cbe-461f-b7a5-75181d7393a1
Content-Type: application/json

--- request body ---
{"handle":"qa-665a19a73330","password":"****"}

--- response: 200 in 26 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5440df9-8cbe-461f-b7a5-75181d7393a1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18644f46-739f-4091-af94-3796598011fe"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9c5ab7f2-356f-416a-aed4-8ad7a7613d01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c5ab7f2-356f-416a-aed4-8ad7a7613d01
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9c5ab7f2-356f-416a-aed4-8ad7a7613d01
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
correlation: qa-0a599043-a44c-455d-b56a-aab04f62f93f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a599043-a44c-455d-b56a-aab04f62f93f
Content-Type: application/json

--- request body ---
{"handle":"qa-665a19a73330","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a599043-a44c-455d-b56a-aab04f62f93f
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0a599043-a44c-455d-b56a-aab04f62f93f"}
```
