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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-c04af21c-85e6-46a9-90af-2b3764e07a3d` |
| 2 | `POST /v1/auth/token` | 200 | 30 | `qa-e681a762-ab42-4307-810c-f79b45076dcd` |
| 3 | `GET /v1/accounts/me` | 503 | 9 | `qa-72325711-4d3b-4248-8d45-d60af8d5ddb5` |
| 4 | `GET /v1/accounts/me` | 200 | 7 | `qa-44574d3f-41b8-4718-ada6-8beeb19a0ace` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6c362222-7b69-484b-9e53-70d298a086d5` |
| 6 | `POST /v1/auth/token` | 401 | 14 | `qa-21947ef7-2fad-4de0-a478-390c32d677be` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c04af21c-85e6-46a9-90af-2b3764e07a3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c04af21c-85e6-46a9-90af-2b3764e07a3d
Content-Type: application/json

--- request body ---
{"handle":"qa-3a0d0137415e","displayName":"QA 3a0d0137415e","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-c04af21c-85e6-46a9-90af-2b3764e07a3d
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
Location: /v1/accounts/qa-3a0d0137415e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b339b7be-9466-4956-949c-1e137d731f8f","handle":"qa-3a0d0137415e","displayName":"QA 3a0d0137415e","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.920410852Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e681a762-ab42-4307-810c-f79b45076dcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e681a762-ab42-4307-810c-f79b45076dcd
Content-Type: application/json

--- request body ---
{"handle":"qa-3a0d0137415e","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e681a762-ab42-4307-810c-f79b45076dcd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b339b7be-9466-4956-949c-1e137d731f8f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-72325711-4d3b-4248-8d45-d60af8d5ddb5

--- request headers ---
Accept: application/json
X-Fault-Key: 681c5b2e-8d3e-47c0-b331-9e3296e91bfc
X-Fault: unavailable-once
X-Correlation-Id: qa-72325711-4d3b-4248-8d45-d60af8d5ddb5
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72325711-4d3b-4248-8d45-d60af8d5ddb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-72325711-4d3b-4248-8d45-d60af8d5ddb5"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-44574d3f-41b8-4718-ada6-8beeb19a0ace

--- request headers ---
Accept: application/json
X-Fault-Key: 681c5b2e-8d3e-47c0-b331-9e3296e91bfc
X-Fault: unavailable-once
X-Correlation-Id: qa-44574d3f-41b8-4718-ada6-8beeb19a0ace
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-44574d3f-41b8-4718-ada6-8beeb19a0ace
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

{"id":"acc_b339b7be-9466-4956-949c-1e137d731f8f","handle":"qa-3a0d0137415e","displayName":"QA 3a0d0137415e","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.920410852Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c362222-7b69-484b-9e53-70d298a086d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c362222-7b69-484b-9e53-70d298a086d5
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c362222-7b69-484b-9e53-70d298a086d5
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
correlation: qa-21947ef7-2fad-4de0-a478-390c32d677be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21947ef7-2fad-4de0-a478-390c32d677be
Content-Type: application/json

--- request body ---
{"handle":"qa-3a0d0137415e","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21947ef7-2fad-4de0-a478-390c32d677be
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21947ef7-2fad-4de0-a478-390c32d677be"}
```
