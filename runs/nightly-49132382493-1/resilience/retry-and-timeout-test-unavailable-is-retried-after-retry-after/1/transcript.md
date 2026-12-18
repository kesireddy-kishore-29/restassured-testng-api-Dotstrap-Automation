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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-54c46589-a8c9-4ba6-b1cb-f9c77e66c3bb` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-e1e37c33-2055-41e9-b5f1-cd75f5bb8118` |
| 3 | `GET /v1/accounts/me` | 503 | 9 | `qa-ae1aead5-d943-4d16-a46f-8b82fb6f4210` |
| 4 | `GET /v1/accounts/me` | 200 | 5 | `qa-5f185dc8-a1ed-41d4-b0ae-b1234afc7441` |
| 5 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-f3d2ee67-9d32-4544-81b6-76e6cf1738c9` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-45dc3d5c-2585-43ad-8151-9bceb7006a37` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-54c46589-a8c9-4ba6-b1cb-f9c77e66c3bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54c46589-a8c9-4ba6-b1cb-f9c77e66c3bb
Content-Type: application/json

--- request body ---
{"handle":"qa-efc313b4b07e","displayName":"QA efc313b4b07e","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-54c46589-a8c9-4ba6-b1cb-f9c77e66c3bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-efc313b4b07e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73ca87cf-6916-40e7-81d9-893d77534480","handle":"qa-efc313b4b07e","displayName":"QA efc313b4b07e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.955382803Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e1e37c33-2055-41e9-b5f1-cd75f5bb8118

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1e37c33-2055-41e9-b5f1-cd75f5bb8118
Content-Type: application/json

--- request body ---
{"handle":"qa-efc313b4b07e","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1e37c33-2055-41e9-b5f1-cd75f5bb8118
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73ca87cf-6916-40e7-81d9-893d77534480"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ae1aead5-d943-4d16-a46f-8b82fb6f4210

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 7946a866-13b5-4e9c-b2f6-305421ec9e58
X-Correlation-Id: qa-ae1aead5-d943-4d16-a46f-8b82fb6f4210
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae1aead5-d943-4d16-a46f-8b82fb6f4210
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-ae1aead5-d943-4d16-a46f-8b82fb6f4210"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5f185dc8-a1ed-41d4-b0ae-b1234afc7441

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 7946a866-13b5-4e9c-b2f6-305421ec9e58
X-Correlation-Id: qa-5f185dc8-a1ed-41d4-b0ae-b1234afc7441
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f185dc8-a1ed-41d4-b0ae-b1234afc7441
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

{"id":"acc_73ca87cf-6916-40e7-81d9-893d77534480","handle":"qa-efc313b4b07e","displayName":"QA efc313b4b07e","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.955382803Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3d2ee67-9d32-4544-81b6-76e6cf1738c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3d2ee67-9d32-4544-81b6-76e6cf1738c9
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3d2ee67-9d32-4544-81b6-76e6cf1738c9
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
correlation: qa-45dc3d5c-2585-43ad-8151-9bceb7006a37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45dc3d5c-2585-43ad-8151-9bceb7006a37
Content-Type: application/json

--- request body ---
{"handle":"qa-efc313b4b07e","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45dc3d5c-2585-43ad-8151-9bceb7006a37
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45dc3d5c-2585-43ad-8151-9bceb7006a37"}
```
