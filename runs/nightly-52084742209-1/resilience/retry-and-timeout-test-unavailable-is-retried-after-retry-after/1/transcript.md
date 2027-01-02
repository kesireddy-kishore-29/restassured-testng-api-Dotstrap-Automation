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
| 1 | `POST /v1/accounts` | 201 | 425 | `qa-18ec8c06-0bdd-4dc6-8382-ab1394fb310a` |
| 2 | `POST /v1/auth/token` | 200 | 57 | `qa-ae079cbc-7b08-4af9-8082-38440f9524bc` |
| 3 | `GET /v1/accounts/me` | 503 | 84 | `qa-79397135-a147-45c0-9ba8-8cd506b6e709` |
| 4 | `GET /v1/accounts/me` | 200 | 20 | `qa-774f35aa-4dff-44e2-a43e-3fe0f324a50e` |
| 5 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d809001b-1599-4a08-a243-a1f9818525c9` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-9e925eae-8423-4070-aca2-44efbf172727` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-18ec8c06-0bdd-4dc6-8382-ab1394fb310a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18ec8c06-0bdd-4dc6-8382-ab1394fb310a
Content-Type: application/json

--- request body ---
{"handle":"qa-981d82dfbaab","displayName":"QA 981d82dfbaab","password":"****","region":"eu"}

--- response: 201 in 425 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-18ec8c06-0bdd-4dc6-8382-ab1394fb310a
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
Location: /v1/accounts/qa-981d82dfbaab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f154bb13-8d62-4ea0-a38b-e6de3fd7330c","handle":"qa-981d82dfbaab","displayName":"QA 981d82dfbaab","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.830184110Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ae079cbc-7b08-4af9-8082-38440f9524bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae079cbc-7b08-4af9-8082-38440f9524bc
Content-Type: application/json

--- request body ---
{"handle":"qa-981d82dfbaab","password":"****"}

--- response: 200 in 57 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae079cbc-7b08-4af9-8082-38440f9524bc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f154bb13-8d62-4ea0-a38b-e6de3fd7330c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-79397135-a147-45c0-9ba8-8cd506b6e709

--- request headers ---
Accept: application/json
X-Fault-Key: 87013a40-358a-4296-b7bf-7d93f2956949
X-Fault: unavailable-once
X-Correlation-Id: qa-79397135-a147-45c0-9ba8-8cd506b6e709
Content-Type: application/json

--- response: 503 in 84 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79397135-a147-45c0-9ba8-8cd506b6e709
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-79397135-a147-45c0-9ba8-8cd506b6e709"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-774f35aa-4dff-44e2-a43e-3fe0f324a50e

--- request headers ---
Accept: application/json
X-Fault-Key: 87013a40-358a-4296-b7bf-7d93f2956949
X-Fault: unavailable-once
X-Correlation-Id: qa-774f35aa-4dff-44e2-a43e-3fe0f324a50e
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-774f35aa-4dff-44e2-a43e-3fe0f324a50e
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

{"id":"acc_f154bb13-8d62-4ea0-a38b-e6de3fd7330c","handle":"qa-981d82dfbaab","displayName":"QA 981d82dfbaab","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.830184110Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d809001b-1599-4a08-a243-a1f9818525c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d809001b-1599-4a08-a243-a1f9818525c9
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d809001b-1599-4a08-a243-a1f9818525c9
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
correlation: qa-9e925eae-8423-4070-aca2-44efbf172727

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e925eae-8423-4070-aca2-44efbf172727
Content-Type: application/json

--- request body ---
{"handle":"qa-981d82dfbaab","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e925eae-8423-4070-aca2-44efbf172727
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e925eae-8423-4070-aca2-44efbf172727"}
```
