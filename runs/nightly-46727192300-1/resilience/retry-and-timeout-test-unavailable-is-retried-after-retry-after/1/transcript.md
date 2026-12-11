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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-405f57e0-310d-44ea-8e76-49c806a79c26` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-a7a9268f-50ca-4686-aa97-04674814af72` |
| 3 | `GET /v1/accounts/me` | 503 | 6 | `qa-50898ebc-78f5-4b17-80d6-93039397be78` |
| 4 | `GET /v1/accounts/me` | 200 | 24 | `qa-68092f65-4460-4c0d-96a6-083e9cccce6a` |
| 5 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-5cf303c4-8582-4634-8c8b-1169bf970399` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-6dbaeaa3-48cc-4aea-b947-e64085ce3964` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-405f57e0-310d-44ea-8e76-49c806a79c26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-405f57e0-310d-44ea-8e76-49c806a79c26
Content-Type: application/json

--- request body ---
{"handle":"qa-4d7c06cb6dab","displayName":"QA 4d7c06cb6dab","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-405f57e0-310d-44ea-8e76-49c806a79c26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-4d7c06cb6dab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cbb0ea5e-2d4e-4153-acff-116f294825b4","handle":"qa-4d7c06cb6dab","displayName":"QA 4d7c06cb6dab","region":"eu","role":"user","createdAt":"2026-12-01T19:31:28.169042360Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a7a9268f-50ca-4686-aa97-04674814af72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7a9268f-50ca-4686-aa97-04674814af72
Content-Type: application/json

--- request body ---
{"handle":"qa-4d7c06cb6dab","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7a9268f-50ca-4686-aa97-04674814af72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cbb0ea5e-2d4e-4153-acff-116f294825b4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-50898ebc-78f5-4b17-80d6-93039397be78

--- request headers ---
Accept: application/json
X-Fault-Key: 2b5a17d9-97d8-40b7-a5bf-536993346bfb
X-Fault: unavailable-once
X-Correlation-Id: qa-50898ebc-78f5-4b17-80d6-93039397be78
Content-Type: application/json

--- response: 503 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50898ebc-78f5-4b17-80d6-93039397be78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-50898ebc-78f5-4b17-80d6-93039397be78"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-68092f65-4460-4c0d-96a6-083e9cccce6a

--- request headers ---
Accept: application/json
X-Fault-Key: 2b5a17d9-97d8-40b7-a5bf-536993346bfb
X-Fault: unavailable-once
X-Correlation-Id: qa-68092f65-4460-4c0d-96a6-083e9cccce6a
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-68092f65-4460-4c0d-96a6-083e9cccce6a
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

{"id":"acc_cbb0ea5e-2d4e-4153-acff-116f294825b4","handle":"qa-4d7c06cb6dab","displayName":"QA 4d7c06cb6dab","region":"eu","role":"user","createdAt":"2026-12-01T19:31:28.169042360Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5cf303c4-8582-4634-8c8b-1169bf970399

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cf303c4-8582-4634-8c8b-1169bf970399
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5cf303c4-8582-4634-8c8b-1169bf970399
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
correlation: qa-6dbaeaa3-48cc-4aea-b947-e64085ce3964

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dbaeaa3-48cc-4aea-b947-e64085ce3964
Content-Type: application/json

--- request body ---
{"handle":"qa-4d7c06cb6dab","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6dbaeaa3-48cc-4aea-b947-e64085ce3964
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6dbaeaa3-48cc-4aea-b947-e64085ce3964"}
```
