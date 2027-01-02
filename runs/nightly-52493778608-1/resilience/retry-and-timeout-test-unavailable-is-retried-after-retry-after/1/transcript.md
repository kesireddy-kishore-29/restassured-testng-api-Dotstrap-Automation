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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-e6c4839f-94dc-4ec0-b41d-1b8ffd376e6b` |
| 2 | `POST /v1/auth/token` | 200 | 77 | `qa-858364a6-e3ab-4520-99c7-90416911959d` |
| 3 | `GET /v1/accounts/me` | 503 | 92 | `qa-6472465c-63e8-4194-91f5-676f57ad4c74` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-2d1d08f1-5033-4139-ad71-db36deb5e4de` |
| 5 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f9ab1ef7-59eb-4d25-a3c9-7510e3078f8d` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-19118dbd-d952-46d4-9503-8f8afe0964d8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6c4839f-94dc-4ec0-b41d-1b8ffd376e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6c4839f-94dc-4ec0-b41d-1b8ffd376e6b
Content-Type: application/json

--- request body ---
{"handle":"qa-701f72f044a2","displayName":"QA 701f72f044a2","password":"****","region":"eu"}

--- response: 201 in 484 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6c4839f-94dc-4ec0-b41d-1b8ffd376e6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-701f72f044a2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7c297381-9744-4af3-b6ba-3e06b37867dd","handle":"qa-701f72f044a2","displayName":"QA 701f72f044a2","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.277616517Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-858364a6-e3ab-4520-99c7-90416911959d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-858364a6-e3ab-4520-99c7-90416911959d
Content-Type: application/json

--- request body ---
{"handle":"qa-701f72f044a2","password":"****"}

--- response: 200 in 77 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-858364a6-e3ab-4520-99c7-90416911959d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c297381-9744-4af3-b6ba-3e06b37867dd"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6472465c-63e8-4194-91f5-676f57ad4c74

--- request headers ---
Accept: application/json
X-Fault-Key: 7b272626-5d16-4b92-9c5a-470c7415f981
X-Fault: unavailable-once
X-Correlation-Id: qa-6472465c-63e8-4194-91f5-676f57ad4c74
Content-Type: application/json

--- response: 503 in 92 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6472465c-63e8-4194-91f5-676f57ad4c74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-6472465c-63e8-4194-91f5-676f57ad4c74"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d1d08f1-5033-4139-ad71-db36deb5e4de

--- request headers ---
Accept: application/json
X-Fault-Key: 7b272626-5d16-4b92-9c5a-470c7415f981
X-Fault: unavailable-once
X-Correlation-Id: qa-2d1d08f1-5033-4139-ad71-db36deb5e4de
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d1d08f1-5033-4139-ad71-db36deb5e4de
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

{"id":"acc_7c297381-9744-4af3-b6ba-3e06b37867dd","handle":"qa-701f72f044a2","displayName":"QA 701f72f044a2","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.277616517Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9ab1ef7-59eb-4d25-a3c9-7510e3078f8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9ab1ef7-59eb-4d25-a3c9-7510e3078f8d
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9ab1ef7-59eb-4d25-a3c9-7510e3078f8d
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
correlation: qa-19118dbd-d952-46d4-9503-8f8afe0964d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19118dbd-d952-46d4-9503-8f8afe0964d8
Content-Type: application/json

--- request body ---
{"handle":"qa-701f72f044a2","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19118dbd-d952-46d4-9503-8f8afe0964d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19118dbd-d952-46d4-9503-8f8afe0964d8"}
```
