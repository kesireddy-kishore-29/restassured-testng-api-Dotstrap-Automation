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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-3b68ca91-c836-477e-ae62-4a2dfc4da061` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-8d750f43-626b-4b9e-b46e-210fed89af47` |
| 3 | `GET /v1/accounts/me` | 503 | 9 | `qa-5fbbd2eb-40b3-42ee-a63e-2253cf222dc2` |
| 4 | `GET /v1/accounts/me` | 200 | 7 | `qa-2824aa67-a2de-4801-bc5d-641a8f0331fa` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-e9340b55-64ec-48c4-8e25-ed70ec9ae69c` |
| 6 | `POST /v1/auth/token` | 401 | 14 | `qa-6dc2e056-318d-4429-8eeb-67f831442997` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3b68ca91-c836-477e-ae62-4a2dfc4da061

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b68ca91-c836-477e-ae62-4a2dfc4da061
Content-Type: application/json

--- request body ---
{"handle":"qa-59175ec6d29e","displayName":"QA 59175ec6d29e","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b68ca91-c836-477e-ae62-4a2dfc4da061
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
Location: /v1/accounts/qa-59175ec6d29e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae5baa63-b9da-4f48-8671-07102ab69609","handle":"qa-59175ec6d29e","displayName":"QA 59175ec6d29e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.187296957Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8d750f43-626b-4b9e-b46e-210fed89af47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d750f43-626b-4b9e-b46e-210fed89af47
Content-Type: application/json

--- request body ---
{"handle":"qa-59175ec6d29e","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d750f43-626b-4b9e-b46e-210fed89af47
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae5baa63-b9da-4f48-8671-07102ab69609"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-5fbbd2eb-40b3-42ee-a63e-2253cf222dc2

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d1202c04-a39f-464d-a2cf-85797aa4ef36
X-Correlation-Id: qa-5fbbd2eb-40b3-42ee-a63e-2253cf222dc2
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fbbd2eb-40b3-42ee-a63e-2253cf222dc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-5fbbd2eb-40b3-42ee-a63e-2253cf222dc2"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-2824aa67-a2de-4801-bc5d-641a8f0331fa

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d1202c04-a39f-464d-a2cf-85797aa4ef36
X-Correlation-Id: qa-2824aa67-a2de-4801-bc5d-641a8f0331fa
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2824aa67-a2de-4801-bc5d-641a8f0331fa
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

{"id":"acc_ae5baa63-b9da-4f48-8671-07102ab69609","handle":"qa-59175ec6d29e","displayName":"QA 59175ec6d29e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.187296957Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e9340b55-64ec-48c4-8e25-ed70ec9ae69c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9340b55-64ec-48c4-8e25-ed70ec9ae69c
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e9340b55-64ec-48c4-8e25-ed70ec9ae69c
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
correlation: qa-6dc2e056-318d-4429-8eeb-67f831442997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dc2e056-318d-4429-8eeb-67f831442997
Content-Type: application/json

--- request body ---
{"handle":"qa-59175ec6d29e","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6dc2e056-318d-4429-8eeb-67f831442997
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6dc2e056-318d-4429-8eeb-67f831442997"}
```
