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
| 1 | `POST /v1/accounts` | 201 | 373 | `qa-2fa02358-6935-4ae6-8cb8-37159963c00f` |
| 2 | `POST /v1/auth/token` | 200 | 68 | `qa-408e8f39-0711-468a-ae0b-3d8d9e71a709` |
| 3 | `GET /v1/accounts/me` | 503 | 45 | `qa-44f6a9cb-17cc-4922-ba8d-d381a684cb50` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-6667c6dd-c571-4f31-8a2e-662728e0c9ab` |
| 5 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-356fca2f-f33e-4ad8-8325-7a6d3d1eb87b` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-d36ad1dc-de6a-4d60-a213-4739a880efb0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2fa02358-6935-4ae6-8cb8-37159963c00f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fa02358-6935-4ae6-8cb8-37159963c00f
Content-Type: application/json

--- request body ---
{"handle":"qa-78be882473ac","displayName":"QA 78be882473ac","password":"****","region":"eu"}

--- response: 201 in 373 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fa02358-6935-4ae6-8cb8-37159963c00f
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
Location: /v1/accounts/qa-78be882473ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce44e896-a4df-45a7-8b42-74d924d9268f","handle":"qa-78be882473ac","displayName":"QA 78be882473ac","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.889234553Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-408e8f39-0711-468a-ae0b-3d8d9e71a709

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-408e8f39-0711-468a-ae0b-3d8d9e71a709
Content-Type: application/json

--- request body ---
{"handle":"qa-78be882473ac","password":"****"}

--- response: 200 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-408e8f39-0711-468a-ae0b-3d8d9e71a709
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce44e896-a4df-45a7-8b42-74d924d9268f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-44f6a9cb-17cc-4922-ba8d-d381a684cb50

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 762ffbf2-0e3a-4445-b98b-0e2619b2c0a4
X-Correlation-Id: qa-44f6a9cb-17cc-4922-ba8d-d381a684cb50
Content-Type: application/json

--- response: 503 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44f6a9cb-17cc-4922-ba8d-d381a684cb50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-44f6a9cb-17cc-4922-ba8d-d381a684cb50"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6667c6dd-c571-4f31-8a2e-662728e0c9ab

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 762ffbf2-0e3a-4445-b98b-0e2619b2c0a4
X-Correlation-Id: qa-6667c6dd-c571-4f31-8a2e-662728e0c9ab
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-6667c6dd-c571-4f31-8a2e-662728e0c9ab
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

{"id":"acc_ce44e896-a4df-45a7-8b42-74d924d9268f","handle":"qa-78be882473ac","displayName":"QA 78be882473ac","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.889234553Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-356fca2f-f33e-4ad8-8325-7a6d3d1eb87b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-356fca2f-f33e-4ad8-8325-7a6d3d1eb87b
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-356fca2f-f33e-4ad8-8325-7a6d3d1eb87b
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
correlation: qa-d36ad1dc-de6a-4d60-a213-4739a880efb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d36ad1dc-de6a-4d60-a213-4739a880efb0
Content-Type: application/json

--- request body ---
{"handle":"qa-78be882473ac","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d36ad1dc-de6a-4d60-a213-4739a880efb0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d36ad1dc-de6a-4d60-a213-4739a880efb0"}
```
