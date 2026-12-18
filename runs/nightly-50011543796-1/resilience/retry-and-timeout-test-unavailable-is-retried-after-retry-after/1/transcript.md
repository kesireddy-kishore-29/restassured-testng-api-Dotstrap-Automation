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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-9bfc26fc-6315-4b0d-bf22-72c44436ed8c` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-6008217a-2b70-43ae-bde9-913ceea11bb5` |
| 3 | `GET /v1/accounts/me` | 503 | 7 | `qa-d7855260-b1be-4a7c-98d8-7c9149b00c60` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-52b57a3c-1469-49f6-815c-6e194d193346` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ef157763-94a1-45c9-b8fa-d7c600c8d401` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-9528ace0-601f-4b8b-9fc0-30125b1ae411` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9bfc26fc-6315-4b0d-bf22-72c44436ed8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bfc26fc-6315-4b0d-bf22-72c44436ed8c
Content-Type: application/json

--- request body ---
{"handle":"qa-a2ccfa3ef615","displayName":"QA a2ccfa3ef615","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bfc26fc-6315-4b0d-bf22-72c44436ed8c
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
Location: /v1/accounts/qa-a2ccfa3ef615
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14f8f64b-97af-4946-957c-1121764e0da4","handle":"qa-a2ccfa3ef615","displayName":"QA a2ccfa3ef615","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.910876830Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6008217a-2b70-43ae-bde9-913ceea11bb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6008217a-2b70-43ae-bde9-913ceea11bb5
Content-Type: application/json

--- request body ---
{"handle":"qa-a2ccfa3ef615","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-6008217a-2b70-43ae-bde9-913ceea11bb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14f8f64b-97af-4946-957c-1121764e0da4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7855260-b1be-4a7c-98d8-7c9149b00c60

--- request headers ---
Accept: application/json
X-Fault-Key: 947466cf-763d-4080-8848-12ad8e290a4c
X-Fault: unavailable-once
X-Correlation-Id: qa-d7855260-b1be-4a7c-98d8-7c9149b00c60
Content-Type: application/json

--- response: 503 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7855260-b1be-4a7c-98d8-7c9149b00c60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-d7855260-b1be-4a7c-98d8-7c9149b00c60"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-52b57a3c-1469-49f6-815c-6e194d193346

--- request headers ---
Accept: application/json
X-Fault-Key: 947466cf-763d-4080-8848-12ad8e290a4c
X-Fault: unavailable-once
X-Correlation-Id: qa-52b57a3c-1469-49f6-815c-6e194d193346
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-52b57a3c-1469-49f6-815c-6e194d193346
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

{"id":"acc_14f8f64b-97af-4946-957c-1121764e0da4","handle":"qa-a2ccfa3ef615","displayName":"QA a2ccfa3ef615","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.910876830Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ef157763-94a1-45c9-b8fa-d7c600c8d401

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef157763-94a1-45c9-b8fa-d7c600c8d401
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ef157763-94a1-45c9-b8fa-d7c600c8d401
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
correlation: qa-9528ace0-601f-4b8b-9fc0-30125b1ae411

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9528ace0-601f-4b8b-9fc0-30125b1ae411
Content-Type: application/json

--- request body ---
{"handle":"qa-a2ccfa3ef615","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9528ace0-601f-4b8b-9fc0-30125b1ae411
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9528ace0-601f-4b8b-9fc0-30125b1ae411"}
```
