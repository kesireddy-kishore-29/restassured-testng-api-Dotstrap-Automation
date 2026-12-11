# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 71 | `qa-34e233fb-292e-4585-a8db-a08ba1723fbe` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-962c6cea-c8e9-4949-8a26-c3281e2c3a66` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-3d270ca6-4f90-45b0-9d89-7c7083c6f1df` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-c6e71c1b-f886-4422-b081-0282d78edb30` |
| 5 | `POST /v1/accounts` | 503 | 18 | `qa-a0eeb16a-a788-4c22-a398-1687d893f520` |
| 6 | `POST /v1/auth/token` | 200 | 66 | `qa-e81472a7-3556-4569-b11d-593bbe83eb5f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-1bff58ce-e09d-4a80-98b2-1c9cde03cef8` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-78acc98c-616f-4d8d-bb29-0fad243165ec` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-c72dde71-02a0-49b3-ac79-dc79ce4ec60f` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-1f8021dc-3ee7-4db1-8d69-8c25897d87fe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34e233fb-292e-4585-a8db-a08ba1723fbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34e233fb-292e-4585-a8db-a08ba1723fbe
Content-Type: application/json

--- request body ---
{"handle":"qa-7a90c4169e74","displayName":"QA 7a90c4169e74","password":"****","region":"eu"}

--- response: 201 in 71 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-34e233fb-292e-4585-a8db-a08ba1723fbe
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
Location: /v1/accounts/qa-7a90c4169e74
X-Served-Region: eu
Content-Length: 181

{"id":"acc_edd29cf9-8fb8-484e-b29b-16e0f9a850ed","handle":"qa-7a90c4169e74","displayName":"QA 7a90c4169e74","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.673491621Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-962c6cea-c8e9-4949-8a26-c3281e2c3a66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-962c6cea-c8e9-4949-8a26-c3281e2c3a66
Content-Type: application/json

--- request body ---
{"handle":"qa-7a57095920bf","displayName":"QA 7a57095920bf","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-962c6cea-c8e9-4949-8a26-c3281e2c3a66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-7a57095920bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_080171e5-034c-4198-a9c4-3b8ca0395c8f","handle":"qa-7a57095920bf","displayName":"QA 7a57095920bf","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.761751487Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3d270ca6-4f90-45b0-9d89-7c7083c6f1df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d270ca6-4f90-45b0-9d89-7c7083c6f1df
Content-Type: application/json

--- request body ---
{"handle":"qa-7a90c4169e74","password":"****"}

--- response: 200 in 55 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d270ca6-4f90-45b0-9d89-7c7083c6f1df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_edd29cf9-8fb8-484e-b29b-16e0f9a850ed"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c6e71c1b-f886-4422-b081-0282d78edb30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6e71c1b-f886-4422-b081-0282d78edb30
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7a57095920bf","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6e71c1b-f886-4422-b081-0282d78edb30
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
Location: /v1/conversations/cnv_d4a3c0d9-8ad8-4caa-b5bc-f42a55e55551
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d4a3c0d9-8ad8-4caa-b5bc-f42a55e55551","subject":"Error contract","status":"open","region":"eu","participants":["qa-7a90c4169e74","qa-7a57095920bf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.909615887Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-a0eeb16a-a788-4c22-a398-1687d893f520

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 107a4335-e09b-42b7-9104-3d049a19fae0
X-Correlation-Id: qa-a0eeb16a-a788-4c22-a398-1687d893f520
Content-Type: application/json

--- request body ---
{"handle":"qa-1b3806c186d8","displayName":"QA 1b3806c186d8","password":"****","region":"eu"}

--- response: 503 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0eeb16a-a788-4c22-a398-1687d893f520
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-a0eeb16a-a788-4c22-a398-1687d893f520"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e81472a7-3556-4569-b11d-593bbe83eb5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e81472a7-3556-4569-b11d-593bbe83eb5f
Content-Type: application/json

--- request body ---
{"handle":"qa-7a57095920bf","password":"****"}

--- response: 200 in 66 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e81472a7-3556-4569-b11d-593bbe83eb5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_080171e5-034c-4198-a9c4-3b8ca0395c8f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1bff58ce-e09d-4a80-98b2-1c9cde03cef8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bff58ce-e09d-4a80-98b2-1c9cde03cef8
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1bff58ce-e09d-4a80-98b2-1c9cde03cef8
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
correlation: qa-78acc98c-616f-4d8d-bb29-0fad243165ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78acc98c-616f-4d8d-bb29-0fad243165ec
Content-Type: application/json

--- request body ---
{"handle":"qa-7a57095920bf","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78acc98c-616f-4d8d-bb29-0fad243165ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78acc98c-616f-4d8d-bb29-0fad243165ec"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c72dde71-02a0-49b3-ac79-dc79ce4ec60f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c72dde71-02a0-49b3-ac79-dc79ce4ec60f
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c72dde71-02a0-49b3-ac79-dc79ce4ec60f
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
correlation: qa-1f8021dc-3ee7-4db1-8d69-8c25897d87fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f8021dc-3ee7-4db1-8d69-8c25897d87fe
Content-Type: application/json

--- request body ---
{"handle":"qa-7a90c4169e74","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f8021dc-3ee7-4db1-8d69-8c25897d87fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f8021dc-3ee7-4db1-8d69-8c25897d87fe"}
```
