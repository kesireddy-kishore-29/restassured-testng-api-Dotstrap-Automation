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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-7632a0a5-e14b-4246-a2aa-e52a327f5e39` |
| 2 | `POST /v1/auth/token` | 200 | 26 | `qa-39ea852e-e41a-47ab-8945-d197dc3a183c` |
| 3 | `GET /v1/accounts/me` | 503 | 11 | `qa-d8ca8154-df70-4594-90b9-8b6c21194171` |
| 4 | `GET /v1/accounts/me` | 200 | 10 | `qa-a298cb13-f76b-4bc4-bdac-e404e7f8ab4b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c1d94838-40d8-4595-bd33-c7d33062c37d` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-6626d916-c454-4f69-93ca-1403debd03d0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7632a0a5-e14b-4246-a2aa-e52a327f5e39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7632a0a5-e14b-4246-a2aa-e52a327f5e39
Content-Type: application/json

--- request body ---
{"handle":"qa-abb2a6eed0d7","displayName":"QA abb2a6eed0d7","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7632a0a5-e14b-4246-a2aa-e52a327f5e39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-abb2a6eed0d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f8f48203-fc7d-4a79-b172-708cb738d651","handle":"qa-abb2a6eed0d7","displayName":"QA abb2a6eed0d7","region":"eu","role":"user","createdAt":"2026-12-12T17:00:00.626522691Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-39ea852e-e41a-47ab-8945-d197dc3a183c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39ea852e-e41a-47ab-8945-d197dc3a183c
Content-Type: application/json

--- request body ---
{"handle":"qa-abb2a6eed0d7","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-39ea852e-e41a-47ab-8945-d197dc3a183c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f8f48203-fc7d-4a79-b172-708cb738d651"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8ca8154-df70-4594-90b9-8b6c21194171

--- request headers ---
Accept: application/json
X-Fault-Key: 3b3b0f53-6b85-4c26-8ff7-b213fc81c45f
X-Fault: unavailable-once
X-Correlation-Id: qa-d8ca8154-df70-4594-90b9-8b6c21194171
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8ca8154-df70-4594-90b9-8b6c21194171
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-d8ca8154-df70-4594-90b9-8b6c21194171"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-a298cb13-f76b-4bc4-bdac-e404e7f8ab4b

--- request headers ---
Accept: application/json
X-Fault-Key: 3b3b0f53-6b85-4c26-8ff7-b213fc81c45f
X-Fault: unavailable-once
X-Correlation-Id: qa-a298cb13-f76b-4bc4-bdac-e404e7f8ab4b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a298cb13-f76b-4bc4-bdac-e404e7f8ab4b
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

{"id":"acc_f8f48203-fc7d-4a79-b172-708cb738d651","handle":"qa-abb2a6eed0d7","displayName":"QA abb2a6eed0d7","region":"eu","role":"user","createdAt":"2026-12-12T17:00:00.626522691Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1d94838-40d8-4595-bd33-c7d33062c37d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1d94838-40d8-4595-bd33-c7d33062c37d
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1d94838-40d8-4595-bd33-c7d33062c37d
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
correlation: qa-6626d916-c454-4f69-93ca-1403debd03d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6626d916-c454-4f69-93ca-1403debd03d0
Content-Type: application/json

--- request body ---
{"handle":"qa-abb2a6eed0d7","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6626d916-c454-4f69-93ca-1403debd03d0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6626d916-c454-4f69-93ca-1403debd03d0"}
```
