# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-ef4fcd5f-bf33-4e8a-a723-ad8a5fb48779` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-58e5f0b5-48de-4fe2-96e7-f72c211f5925` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-58fd2c65-2b17-493a-9b98-743e88480e14` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-e6278b32-645f-45be-8311-6777086e4d70` |
| 5 | `POST /v1/conversations` | 503 | 41 | `qa-ca2bbcf6-ee7d-4db5-8742-af38dc0d35d1` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-45e7c9d5-92ae-48ce-9237-1b41c7c7f000` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-56c58e4b-3b36-4563-a051-5a10a3e3225f` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-6b25c921-aca6-46d2-a112-6b86a57f9c92` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-70799db3-1bf6-465b-8acd-de48b81c3a36` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-806297e9-57d5-4343-b825-4376d803a56d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef4fcd5f-bf33-4e8a-a723-ad8a5fb48779

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef4fcd5f-bf33-4e8a-a723-ad8a5fb48779
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a8fa8d9834","displayName":"QA e4a8fa8d9834","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef4fcd5f-bf33-4e8a-a723-ad8a5fb48779
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 7
Location: /v1/accounts/qa-e4a8fa8d9834
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1280c9b0-b457-4a78-b457-f2834d50fb11","handle":"qa-e4a8fa8d9834","displayName":"QA e4a8fa8d9834","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.833861375Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-58e5f0b5-48de-4fe2-96e7-f72c211f5925

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e5f0b5-48de-4fe2-96e7-f72c211f5925
Content-Type: application/json

--- request body ---
{"handle":"qa-ee1862b2aff6","displayName":"QA ee1862b2aff6","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e5f0b5-48de-4fe2-96e7-f72c211f5925
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 7
Location: /v1/accounts/qa-ee1862b2aff6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e882475c-22bf-4340-8d29-1157f321d3f7","handle":"qa-ee1862b2aff6","displayName":"QA ee1862b2aff6","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.906626840Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-58fd2c65-2b17-493a-9b98-743e88480e14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58fd2c65-2b17-493a-9b98-743e88480e14
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a8fa8d9834","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-58fd2c65-2b17-493a-9b98-743e88480e14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1280c9b0-b457-4a78-b457-f2834d50fb11"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e6278b32-645f-45be-8311-6777086e4d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6278b32-645f-45be-8311-6777086e4d70
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ee1862b2aff6","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6278b32-645f-45be-8311-6777086e4d70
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
Location: /v1/conversations/cnv_4cf68cfd-b760-47d5-b6c4-fe8c685340c4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4cf68cfd-b760-47d5-b6c4-fe8c685340c4","subject":"Error contract","status":"open","region":"eu","participants":["qa-e4a8fa8d9834","qa-ee1862b2aff6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.016807361Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ca2bbcf6-ee7d-4db5-8742-af38dc0d35d1

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 6db9e795-1293-42f0-8c64-c0aa308dcbd8
X-Correlation-Id: qa-ca2bbcf6-ee7d-4db5-8742-af38dc0d35d1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e4a8fa8d9834","subject":"Probe","message":"Hi"}

--- response: 503 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca2bbcf6-ee7d-4db5-8742-af38dc0d35d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-ca2bbcf6-ee7d-4db5-8742-af38dc0d35d1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-45e7c9d5-92ae-48ce-9237-1b41c7c7f000

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45e7c9d5-92ae-48ce-9237-1b41c7c7f000
Content-Type: application/json

--- request body ---
{"handle":"qa-ee1862b2aff6","password":"****"}

--- response: 200 in 45 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-45e7c9d5-92ae-48ce-9237-1b41c7c7f000
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e882475c-22bf-4340-8d29-1157f321d3f7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56c58e4b-3b36-4563-a051-5a10a3e3225f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56c58e4b-3b36-4563-a051-5a10a3e3225f
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56c58e4b-3b36-4563-a051-5a10a3e3225f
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
correlation: qa-6b25c921-aca6-46d2-a112-6b86a57f9c92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b25c921-aca6-46d2-a112-6b86a57f9c92
Content-Type: application/json

--- request body ---
{"handle":"qa-ee1862b2aff6","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b25c921-aca6-46d2-a112-6b86a57f9c92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b25c921-aca6-46d2-a112-6b86a57f9c92"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70799db3-1bf6-465b-8acd-de48b81c3a36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70799db3-1bf6-465b-8acd-de48b81c3a36
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70799db3-1bf6-465b-8acd-de48b81c3a36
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-806297e9-57d5-4343-b825-4376d803a56d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-806297e9-57d5-4343-b825-4376d803a56d
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a8fa8d9834","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-806297e9-57d5-4343-b825-4376d803a56d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-806297e9-57d5-4343-b825-4376d803a56d"}
```
