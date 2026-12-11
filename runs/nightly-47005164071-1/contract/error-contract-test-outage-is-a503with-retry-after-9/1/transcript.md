# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-3ae7f7da-8854-42ff-a9e3-b3bfb946fe9f` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-d1b01e64-a815-48cd-aeeb-83d677394852` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-ca2b3d52-6c5c-4184-abfe-951d3cd325d2` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-3adfb56d-db28-4605-ae70-15436cd6f8cf` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 12 | `qa-c3984d7e-ff8d-44c1-9730-2bc1391313d2` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-e141ce48-c8d3-43f9-aa32-69cad4852a40` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-10dee332-73cc-4437-91f4-5428b0481064` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-072324b8-02c2-4865-b4c5-c15a0d641de8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-26823d41-686a-4b09-8cd4-052be9d3ac4c` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-b27c32e5-2a7a-45c4-92b0-a48d3f4da2dc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3ae7f7da-8854-42ff-a9e3-b3bfb946fe9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ae7f7da-8854-42ff-a9e3-b3bfb946fe9f
Content-Type: application/json

--- request body ---
{"handle":"qa-e0883774481b","displayName":"QA e0883774481b","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ae7f7da-8854-42ff-a9e3-b3bfb946fe9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Location: /v1/accounts/qa-e0883774481b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7c737872-ceaf-442e-b6ea-f8631dadce62","handle":"qa-e0883774481b","displayName":"QA e0883774481b","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.452539525Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d1b01e64-a815-48cd-aeeb-83d677394852

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1b01e64-a815-48cd-aeeb-83d677394852
Content-Type: application/json

--- request body ---
{"handle":"qa-1943a4312e7a","displayName":"QA 1943a4312e7a","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1b01e64-a815-48cd-aeeb-83d677394852
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Location: /v1/accounts/qa-1943a4312e7a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b39118b7-4f93-4db7-ad52-0d85314c5fbc","handle":"qa-1943a4312e7a","displayName":"QA 1943a4312e7a","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.488090558Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ca2b3d52-6c5c-4184-abfe-951d3cd325d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca2b3d52-6c5c-4184-abfe-951d3cd325d2
Content-Type: application/json

--- request body ---
{"handle":"qa-e0883774481b","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca2b3d52-6c5c-4184-abfe-951d3cd325d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c737872-ceaf-442e-b6ea-f8631dadce62"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3adfb56d-db28-4605-ae70-15436cd6f8cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3adfb56d-db28-4605-ae70-15436cd6f8cf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1943a4312e7a","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3adfb56d-db28-4605-ae70-15436cd6f8cf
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
Location: /v1/conversations/cnv_e937b36a-56d7-40bf-b388-536d50b0000a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e937b36a-56d7-40bf-b388-536d50b0000a","subject":"Error contract","status":"open","region":"eu","participants":["qa-e0883774481b","qa-1943a4312e7a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.587735720Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_e937b36a-56d7-40bf-b388-536d50b0000a/messages
correlation: qa-c3984d7e-ff8d-44c1-9730-2bc1391313d2

--- request headers ---
Accept: application/json
X-Fault-Key: c8bcc21e-2a9b-40fd-b41f-d5d2b6ca250c
X-Fault: unavailable-once
X-Correlation-Id: qa-c3984d7e-ff8d-44c1-9730-2bc1391313d2
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3984d7e-ff8d-44c1-9730-2bc1391313d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_e937b36a-56d7-40bf-b388-536d50b0000a/messages","correlationId":"qa-c3984d7e-ff8d-44c1-9730-2bc1391313d2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e141ce48-c8d3-43f9-aa32-69cad4852a40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e141ce48-c8d3-43f9-aa32-69cad4852a40
Content-Type: application/json

--- request body ---
{"handle":"qa-1943a4312e7a","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e141ce48-c8d3-43f9-aa32-69cad4852a40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b39118b7-4f93-4db7-ad52-0d85314c5fbc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10dee332-73cc-4437-91f4-5428b0481064

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10dee332-73cc-4437-91f4-5428b0481064
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10dee332-73cc-4437-91f4-5428b0481064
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
correlation: qa-072324b8-02c2-4865-b4c5-c15a0d641de8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-072324b8-02c2-4865-b4c5-c15a0d641de8
Content-Type: application/json

--- request body ---
{"handle":"qa-1943a4312e7a","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-072324b8-02c2-4865-b4c5-c15a0d641de8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-072324b8-02c2-4865-b4c5-c15a0d641de8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26823d41-686a-4b09-8cd4-052be9d3ac4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26823d41-686a-4b09-8cd4-052be9d3ac4c
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26823d41-686a-4b09-8cd4-052be9d3ac4c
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
correlation: qa-b27c32e5-2a7a-45c4-92b0-a48d3f4da2dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b27c32e5-2a7a-45c4-92b0-a48d3f4da2dc
Content-Type: application/json

--- request body ---
{"handle":"qa-e0883774481b","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b27c32e5-2a7a-45c4-92b0-a48d3f4da2dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b27c32e5-2a7a-45c4-92b0-a48d3f4da2dc"}
```
