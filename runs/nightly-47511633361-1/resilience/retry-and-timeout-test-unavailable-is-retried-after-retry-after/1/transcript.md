# Transcript: A 503 with Retry-After is retried after the wait

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#unavailableIsRetriedAfterRetryAfter` |
| Features | FEAT-RES-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-d9aa4a91-9c52-4c2f-ac45-47d1d9eb860c` |
| 2 | `POST /v1/auth/token` | 200 | 32 | `qa-0f16cf97-dae9-47c3-996a-f69ef064b5bb` |
| 3 | `GET /v1/accounts/me` | 503 | 15 | `qa-f76f2d7d-ed54-43d0-a983-196f30e1216f` |
| 4 | `GET /v1/accounts/me` | 200 | 6 | `qa-31ceffa0-2355-4a18-a8e8-35d8921ac61d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-28fe63bc-09f7-46da-8bd4-ca83ce1735c8` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-8bf0351d-14f1-419e-9093-799ddcc7d0fd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d9aa4a91-9c52-4c2f-ac45-47d1d9eb860c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9aa4a91-9c52-4c2f-ac45-47d1d9eb860c
Content-Type: application/json

--- request body ---
{"handle":"qa-f62d1d235647","displayName":"QA f62d1d235647","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9aa4a91-9c52-4c2f-ac45-47d1d9eb860c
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
Location: /v1/accounts/qa-f62d1d235647
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ad5aab32-c089-4c0e-ab68-73889413f4ab","handle":"qa-f62d1d235647","displayName":"QA f62d1d235647","region":"eu","role":"user","createdAt":"2026-12-05T10:53:42.663184261Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0f16cf97-dae9-47c3-996a-f69ef064b5bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f16cf97-dae9-47c3-996a-f69ef064b5bb
Content-Type: application/json

--- request body ---
{"handle":"qa-f62d1d235647","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f16cf97-dae9-47c3-996a-f69ef064b5bb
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ad5aab32-c089-4c0e-ab68-73889413f4ab"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f76f2d7d-ed54-43d0-a983-196f30e1216f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ddd90aca-0902-4aa7-911e-a66ff4aa5b36
X-Correlation-Id: qa-f76f2d7d-ed54-43d0-a983-196f30e1216f
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f76f2d7d-ed54-43d0-a983-196f30e1216f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-f76f2d7d-ed54-43d0-a983-196f30e1216f"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-31ceffa0-2355-4a18-a8e8-35d8921ac61d

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ddd90aca-0902-4aa7-911e-a66ff4aa5b36
X-Correlation-Id: qa-31ceffa0-2355-4a18-a8e8-35d8921ac61d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-31ceffa0-2355-4a18-a8e8-35d8921ac61d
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

{"id":"acc_ad5aab32-c089-4c0e-ab68-73889413f4ab","handle":"qa-f62d1d235647","displayName":"QA f62d1d235647","region":"eu","role":"user","createdAt":"2026-12-05T10:53:42.663184261Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28fe63bc-09f7-46da-8bd4-ca83ce1735c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28fe63bc-09f7-46da-8bd4-ca83ce1735c8
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28fe63bc-09f7-46da-8bd4-ca83ce1735c8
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8bf0351d-14f1-419e-9093-799ddcc7d0fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf0351d-14f1-419e-9093-799ddcc7d0fd
Content-Type: application/json

--- request body ---
{"handle":"qa-f62d1d235647","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bf0351d-14f1-419e-9093-799ddcc7d0fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8bf0351d-14f1-419e-9093-799ddcc7d0fd"}
```
