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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-4eb48941-61a8-49dc-be12-8340a84a8323` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-a4cf4f50-e63c-4782-b834-aca9dd8b3b54` |
| 3 | `GET /v1/accounts/me` | 503 | 6 | `qa-0934971e-e99e-4644-8cc2-dfafb2d27a4e` |
| 4 | `GET /v1/accounts/me` | 200 | 10 | `qa-e4cc9d0a-cbaa-40d8-9a16-388cadf96969` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-0dcb8863-6717-4cc6-8af2-96ee165d1d4c` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-164d25e3-ac96-458e-9326-21073e81e697` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4eb48941-61a8-49dc-be12-8340a84a8323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4eb48941-61a8-49dc-be12-8340a84a8323
Content-Type: application/json

--- request body ---
{"handle":"qa-4472f256766d","displayName":"QA 4472f256766d","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4eb48941-61a8-49dc-be12-8340a84a8323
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
Location: /v1/accounts/qa-4472f256766d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8e38e00b-d692-44c9-bb0f-587d42c37a00","handle":"qa-4472f256766d","displayName":"QA 4472f256766d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.593590183Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a4cf4f50-e63c-4782-b834-aca9dd8b3b54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4cf4f50-e63c-4782-b834-aca9dd8b3b54
Content-Type: application/json

--- request body ---
{"handle":"qa-4472f256766d","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4cf4f50-e63c-4782-b834-aca9dd8b3b54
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8e38e00b-d692-44c9-bb0f-587d42c37a00"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-0934971e-e99e-4644-8cc2-dfafb2d27a4e

--- request headers ---
Accept: application/json
X-Fault-Key: 58cb24f6-ba76-467a-bd0d-2ada5ea22f77
X-Fault: unavailable-once
X-Correlation-Id: qa-0934971e-e99e-4644-8cc2-dfafb2d27a4e
Content-Type: application/json

--- response: 503 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0934971e-e99e-4644-8cc2-dfafb2d27a4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-0934971e-e99e-4644-8cc2-dfafb2d27a4e"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4cc9d0a-cbaa-40d8-9a16-388cadf96969

--- request headers ---
Accept: application/json
X-Fault-Key: 58cb24f6-ba76-467a-bd0d-2ada5ea22f77
X-Fault: unavailable-once
X-Correlation-Id: qa-e4cc9d0a-cbaa-40d8-9a16-388cadf96969
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4cc9d0a-cbaa-40d8-9a16-388cadf96969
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

{"id":"acc_8e38e00b-d692-44c9-bb0f-587d42c37a00","handle":"qa-4472f256766d","displayName":"QA 4472f256766d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.593590183Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0dcb8863-6717-4cc6-8af2-96ee165d1d4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dcb8863-6717-4cc6-8af2-96ee165d1d4c
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0dcb8863-6717-4cc6-8af2-96ee165d1d4c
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
correlation: qa-164d25e3-ac96-458e-9326-21073e81e697

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-164d25e3-ac96-458e-9326-21073e81e697
Content-Type: application/json

--- request body ---
{"handle":"qa-4472f256766d","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-164d25e3-ac96-458e-9326-21073e81e697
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-164d25e3-ac96-458e-9326-21073e81e697"}
```
