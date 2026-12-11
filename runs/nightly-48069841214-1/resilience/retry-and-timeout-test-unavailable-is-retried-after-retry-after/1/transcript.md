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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-2b8fa001-d6dd-4988-8035-67c5e04db2c3` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-ccbd13f0-2b93-4dc7-b39a-654f00258136` |
| 3 | `GET /v1/accounts/me` | 503 | 13 | `qa-9b52b2b0-f529-4aa7-b4d4-64803ccf19be` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-ef0e2194-7fdc-4b12-86fe-3d8d3fe7802b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-cb8f3590-71d3-4288-888b-80e0ce3d92c2` |
| 6 | `POST /v1/auth/token` | 401 | 11 | `qa-4e7827a4-52b9-49ee-9242-98f9e388c604` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2b8fa001-d6dd-4988-8035-67c5e04db2c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b8fa001-d6dd-4988-8035-67c5e04db2c3
Content-Type: application/json

--- request body ---
{"handle":"qa-c1360f0f3ecb","displayName":"QA c1360f0f3ecb","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b8fa001-d6dd-4988-8035-67c5e04db2c3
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
Location: /v1/accounts/qa-c1360f0f3ecb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b6219a32-5a93-413b-9ee9-3df04a392f28","handle":"qa-c1360f0f3ecb","displayName":"QA c1360f0f3ecb","region":"eu","role":"user","createdAt":"2026-12-08T13:25:18.643771472Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ccbd13f0-2b93-4dc7-b39a-654f00258136

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccbd13f0-2b93-4dc7-b39a-654f00258136
Content-Type: application/json

--- request body ---
{"handle":"qa-c1360f0f3ecb","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccbd13f0-2b93-4dc7-b39a-654f00258136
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b6219a32-5a93-413b-9ee9-3df04a392f28"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9b52b2b0-f529-4aa7-b4d4-64803ccf19be

--- request headers ---
Accept: application/json
X-Fault-Key: 8aff39cb-ed4b-4356-bdf0-12610168cffc
X-Fault: unavailable-once
X-Correlation-Id: qa-9b52b2b0-f529-4aa7-b4d4-64803ccf19be
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b52b2b0-f529-4aa7-b4d4-64803ccf19be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-9b52b2b0-f529-4aa7-b4d4-64803ccf19be"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-ef0e2194-7fdc-4b12-86fe-3d8d3fe7802b

--- request headers ---
Accept: application/json
X-Fault-Key: 8aff39cb-ed4b-4356-bdf0-12610168cffc
X-Fault: unavailable-once
X-Correlation-Id: qa-ef0e2194-7fdc-4b12-86fe-3d8d3fe7802b
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef0e2194-7fdc-4b12-86fe-3d8d3fe7802b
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

{"id":"acc_b6219a32-5a93-413b-9ee9-3df04a392f28","handle":"qa-c1360f0f3ecb","displayName":"QA c1360f0f3ecb","region":"eu","role":"user","createdAt":"2026-12-08T13:25:18.643771472Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cb8f3590-71d3-4288-888b-80e0ce3d92c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb8f3590-71d3-4288-888b-80e0ce3d92c2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cb8f3590-71d3-4288-888b-80e0ce3d92c2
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
correlation: qa-4e7827a4-52b9-49ee-9242-98f9e388c604

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e7827a4-52b9-49ee-9242-98f9e388c604
Content-Type: application/json

--- request body ---
{"handle":"qa-c1360f0f3ecb","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e7827a4-52b9-49ee-9242-98f9e388c604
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e7827a4-52b9-49ee-9242-98f9e388c604"}
```
