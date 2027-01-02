# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 500 | `qa-3ef2151b-63ea-4c70-b48d-0c89407bd131` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-86a649bb-6587-4c60-b4c1-88b709650604` |
| 3 | `POST /v1/auth/token` | 200 | 70 | `qa-ab5d14c8-f411-463c-afe7-73e367339f7e` |
| 4 | `POST /v1/conversations` | 201 | 74 | `qa-54aa00ac-cc9d-4bdf-9c41-41c50e667db0` |
| 5 | `GET /v1/accounts/me` | 503 | 34 | `qa-9773acdc-d62e-46d4-848d-29bfaa11c100` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-d368b0ef-0eed-45f4-8e06-8d1d2aa382aa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-45b705d5-2520-41e6-a7e0-c2c14df455d8` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-d6238e80-7536-4a4f-9c72-8df827bcbe11` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-87ef4b5c-8da8-47ef-b2b4-82c200e63f7e` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-3a958f11-e2e6-458a-a1c1-ff5da85de625` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3ef2151b-63ea-4c70-b48d-0c89407bd131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ef2151b-63ea-4c70-b48d-0c89407bd131
Content-Type: application/json

--- request body ---
{"handle":"qa-6a86155e67c0","displayName":"QA 6a86155e67c0","password":"****","region":"eu"}

--- response: 201 in 500 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ef2151b-63ea-4c70-b48d-0c89407bd131
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-6a86155e67c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6e50282-ef28-4b09-bc0a-0254d059bcb2","handle":"qa-6a86155e67c0","displayName":"QA 6a86155e67c0","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.731174668Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-86a649bb-6587-4c60-b4c1-88b709650604

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86a649bb-6587-4c60-b4c1-88b709650604
Content-Type: application/json

--- request body ---
{"handle":"qa-8871bd3aafc0","displayName":"QA 8871bd3aafc0","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-86a649bb-6587-4c60-b4c1-88b709650604
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-8871bd3aafc0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_45a0dfb9-09ea-45b4-90c5-23c32f0126b0","handle":"qa-8871bd3aafc0","displayName":"QA 8871bd3aafc0","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.191638439Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ab5d14c8-f411-463c-afe7-73e367339f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab5d14c8-f411-463c-afe7-73e367339f7e
Content-Type: application/json

--- request body ---
{"handle":"qa-6a86155e67c0","password":"****"}

--- response: 200 in 70 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab5d14c8-f411-463c-afe7-73e367339f7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6e50282-ef28-4b09-bc0a-0254d059bcb2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-54aa00ac-cc9d-4bdf-9c41-41c50e667db0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54aa00ac-cc9d-4bdf-9c41-41c50e667db0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8871bd3aafc0","subject":"Error contract","message":"Hi"}

--- response: 201 in 74 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-54aa00ac-cc9d-4bdf-9c41-41c50e667db0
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
Location: /v1/conversations/cnv_3c1d776a-db8e-475b-b685-660b0a4cfe92
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3c1d776a-db8e-475b-b685-660b0a4cfe92","subject":"Error contract","status":"open","region":"eu","participants":["qa-6a86155e67c0","qa-8871bd3aafc0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.471309512Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-9773acdc-d62e-46d4-848d-29bfaa11c100

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 8001e455-e0c1-4c0f-b06a-add052898f1b
X-Correlation-Id: qa-9773acdc-d62e-46d4-848d-29bfaa11c100
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9773acdc-d62e-46d4-848d-29bfaa11c100
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-9773acdc-d62e-46d4-848d-29bfaa11c100"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d368b0ef-0eed-45f4-8e06-8d1d2aa382aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d368b0ef-0eed-45f4-8e06-8d1d2aa382aa
Content-Type: application/json

--- request body ---
{"handle":"qa-8871bd3aafc0","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d368b0ef-0eed-45f4-8e06-8d1d2aa382aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_45a0dfb9-09ea-45b4-90c5-23c32f0126b0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45b705d5-2520-41e6-a7e0-c2c14df455d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45b705d5-2520-41e6-a7e0-c2c14df455d8
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45b705d5-2520-41e6-a7e0-c2c14df455d8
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-d6238e80-7536-4a4f-9c72-8df827bcbe11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6238e80-7536-4a4f-9c72-8df827bcbe11
Content-Type: application/json

--- request body ---
{"handle":"qa-8871bd3aafc0","password":"****"}

--- response: 401 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6238e80-7536-4a4f-9c72-8df827bcbe11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6238e80-7536-4a4f-9c72-8df827bcbe11"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87ef4b5c-8da8-47ef-b2b4-82c200e63f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87ef4b5c-8da8-47ef-b2b4-82c200e63f7e
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87ef4b5c-8da8-47ef-b2b4-82c200e63f7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3a958f11-e2e6-458a-a1c1-ff5da85de625

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a958f11-e2e6-458a-a1c1-ff5da85de625
Content-Type: application/json

--- request body ---
{"handle":"qa-6a86155e67c0","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a958f11-e2e6-458a-a1c1-ff5da85de625
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3a958f11-e2e6-458a-a1c1-ff5da85de625"}
```
