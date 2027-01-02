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
| 1 | `POST /v1/accounts` | 201 | 335 | `qa-d2456143-da1e-4a90-a3c5-789fc39a5d35` |
| 2 | `POST /v1/auth/token` | 200 | 48 | `qa-0e8de850-f207-4035-9fcd-d4893dd49293` |
| 3 | `GET /v1/accounts/me` | 503 | 65 | `qa-1f4800b6-771f-48d1-9ecd-06c71de3c1f1` |
| 4 | `GET /v1/accounts/me` | 200 | 6 | `qa-120d09d4-a2c0-4720-ba47-2083108918f4` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-475a0cf2-ce94-47ad-a72a-33258bb73448` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-76165821-39e1-47eb-9f0a-b955c93593af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d2456143-da1e-4a90-a3c5-789fc39a5d35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2456143-da1e-4a90-a3c5-789fc39a5d35
Content-Type: application/json

--- request body ---
{"handle":"qa-e364d18ad352","displayName":"QA e364d18ad352","password":"****","region":"eu"}

--- response: 201 in 335 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2456143-da1e-4a90-a3c5-789fc39a5d35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-e364d18ad352
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d426c77-b9bc-4374-8c88-49b70dfad2d2","handle":"qa-e364d18ad352","displayName":"QA e364d18ad352","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.139026865Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0e8de850-f207-4035-9fcd-d4893dd49293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e8de850-f207-4035-9fcd-d4893dd49293
Content-Type: application/json

--- request body ---
{"handle":"qa-e364d18ad352","password":"****"}

--- response: 200 in 48 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e8de850-f207-4035-9fcd-d4893dd49293
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d426c77-b9bc-4374-8c88-49b70dfad2d2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f4800b6-771f-48d1-9ecd-06c71de3c1f1

--- request headers ---
Accept: application/json
X-Fault-Key: 2f70e49a-47d9-43ac-b4ec-8c721a769163
X-Fault: unavailable-once
X-Correlation-Id: qa-1f4800b6-771f-48d1-9ecd-06c71de3c1f1
Content-Type: application/json

--- response: 503 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f4800b6-771f-48d1-9ecd-06c71de3c1f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-1f4800b6-771f-48d1-9ecd-06c71de3c1f1"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-120d09d4-a2c0-4720-ba47-2083108918f4

--- request headers ---
Accept: application/json
X-Fault-Key: 2f70e49a-47d9-43ac-b4ec-8c721a769163
X-Fault: unavailable-once
X-Correlation-Id: qa-120d09d4-a2c0-4720-ba47-2083108918f4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-120d09d4-a2c0-4720-ba47-2083108918f4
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

{"id":"acc_4d426c77-b9bc-4374-8c88-49b70dfad2d2","handle":"qa-e364d18ad352","displayName":"QA e364d18ad352","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.139026865Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-475a0cf2-ce94-47ad-a72a-33258bb73448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-475a0cf2-ce94-47ad-a72a-33258bb73448
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-475a0cf2-ce94-47ad-a72a-33258bb73448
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
correlation: qa-76165821-39e1-47eb-9f0a-b955c93593af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76165821-39e1-47eb-9f0a-b955c93593af
Content-Type: application/json

--- request body ---
{"handle":"qa-e364d18ad352","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76165821-39e1-47eb-9f0a-b955c93593af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-76165821-39e1-47eb-9f0a-b955c93593af"}
```
