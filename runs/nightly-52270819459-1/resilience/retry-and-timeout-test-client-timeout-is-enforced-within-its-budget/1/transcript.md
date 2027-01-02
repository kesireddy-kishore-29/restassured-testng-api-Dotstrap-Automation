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
| 1 | `POST /v1/accounts` | 201 | 333 | `qa-074b7b5e-449c-41aa-9469-0b111bcc7a71` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-6660554d-0b36-419a-84d4-95b080b88024` |
| 3 | `GET /v1/accounts/me` | error | 824 | `qa-8235ecc8-61e4-4993-87da-8a024ff4d52f` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-2e535293-1b98-4acb-8bf9-2feb0339de83` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-af89573e-f1d9-4129-8cc5-429aa3728212` |
| 6 | `POST /v1/auth/token` | 401 | 3 | `qa-564654b0-423d-4e1d-9f85-bfc7f8056352` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-074b7b5e-449c-41aa-9469-0b111bcc7a71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-074b7b5e-449c-41aa-9469-0b111bcc7a71
Content-Type: application/json

--- request body ---
{"handle":"qa-1eec091be592","displayName":"QA 1eec091be592","password":"****","region":"eu"}

--- response: 201 in 333 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-074b7b5e-449c-41aa-9469-0b111bcc7a71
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
Location: /v1/accounts/qa-1eec091be592
X-Served-Region: eu
Content-Length: 181

{"id":"acc_32c87403-e5d2-4f39-b33f-16bd417fffc6","handle":"qa-1eec091be592","displayName":"QA 1eec091be592","region":"eu","role":"user","createdAt":"2026-12-28T09:57:29.070477967Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6660554d-0b36-419a-84d4-95b080b88024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6660554d-0b36-419a-84d4-95b080b88024
Content-Type: application/json

--- request body ---
{"handle":"qa-1eec091be592","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-6660554d-0b36-419a-84d4-95b080b88024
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_32c87403-e5d2-4f39-b33f-16bd417fffc6"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8235ecc8-61e4-4993-87da-8a024ff4d52f

--- request headers ---
Accept: application/json
X-Fault-Key: 9af209c1-5449-41d9-9ba4-429fb4067385
X-Fault: latency=4000
X-Correlation-Id: qa-8235ecc8-61e4-4993-87da-8a024ff4d52f
Content-Type: application/json

--- response: none in 824 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e535293-1b98-4acb-8bf9-2feb0339de83

--- request headers ---
Accept: application/json
X-Fault-Key: 9af209c1-5449-41d9-9ba4-429fb4067385
X-Fault: latency=4000
X-Correlation-Id: qa-2e535293-1b98-4acb-8bf9-2feb0339de83
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af89573e-f1d9-4129-8cc5-429aa3728212

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af89573e-f1d9-4129-8cc5-429aa3728212
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af89573e-f1d9-4129-8cc5-429aa3728212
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
correlation: qa-564654b0-423d-4e1d-9f85-bfc7f8056352

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-564654b0-423d-4e1d-9f85-bfc7f8056352
Content-Type: application/json

--- request body ---
{"handle":"qa-1eec091be592","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-564654b0-423d-4e1d-9f85-bfc7f8056352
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-564654b0-423d-4e1d-9f85-bfc7f8056352"}
```
