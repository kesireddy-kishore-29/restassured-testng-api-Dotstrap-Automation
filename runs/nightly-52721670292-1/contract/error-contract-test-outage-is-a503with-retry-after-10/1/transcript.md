# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-952e7c62-9927-4492-8056-a5a177382deb` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-b2d392c4-5bfb-4f16-ab0e-43a99c168f12` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-bacb4236-a322-47f9-bda5-893099d0f921` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-b48e22c0-ee56-4aca-b2fc-53693efed3c4` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 16 | `qa-dca47407-e2b5-403c-b318-3e5794d5f883` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-ef14f056-8e63-4be7-be89-4b3be34eabc3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f72e86e7-28a5-4543-a8ac-6b48127fdd0f` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-8544b0cd-4dbb-4498-8f55-76296a409ffa` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-d60c0506-1bd7-4251-8635-93cdfe18dd9a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-8e5e1b3b-789e-4d06-bde4-304822c27bfe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-952e7c62-9927-4492-8056-a5a177382deb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-952e7c62-9927-4492-8056-a5a177382deb
Content-Type: application/json

--- request body ---
{"handle":"qa-181332b4fcdd","displayName":"QA 181332b4fcdd","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-952e7c62-9927-4492-8056-a5a177382deb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Location: /v1/accounts/qa-181332b4fcdd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c4f7121-1f2d-42b3-b443-351b7fd332ca","handle":"qa-181332b4fcdd","displayName":"QA 181332b4fcdd","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.577206309Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b2d392c4-5bfb-4f16-ab0e-43a99c168f12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d392c4-5bfb-4f16-ab0e-43a99c168f12
Content-Type: application/json

--- request body ---
{"handle":"qa-cbbc958f36ea","displayName":"QA cbbc958f36ea","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d392c4-5bfb-4f16-ab0e-43a99c168f12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Location: /v1/accounts/qa-cbbc958f36ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1f1d199-e700-4bab-9c68-b709eec04bc8","handle":"qa-cbbc958f36ea","displayName":"QA cbbc958f36ea","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.612032211Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bacb4236-a322-47f9-bda5-893099d0f921

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bacb4236-a322-47f9-bda5-893099d0f921
Content-Type: application/json

--- request body ---
{"handle":"qa-181332b4fcdd","password":"****"}

--- response: 200 in 37 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bacb4236-a322-47f9-bda5-893099d0f921
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c4f7121-1f2d-42b3-b443-351b7fd332ca"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b48e22c0-ee56-4aca-b2fc-53693efed3c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b48e22c0-ee56-4aca-b2fc-53693efed3c4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cbbc958f36ea","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b48e22c0-ee56-4aca-b2fc-53693efed3c4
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
Location: /v1/conversations/cnv_78a6c743-6cb2-479e-be51-45fb46145e71
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_78a6c743-6cb2-479e-be51-45fb46145e71","subject":"Error contract","status":"open","region":"eu","participants":["qa-181332b4fcdd","qa-cbbc958f36ea"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.688712399Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_78a6c743-6cb2-479e-be51-45fb46145e71/messages
correlation: qa-dca47407-e2b5-403c-b318-3e5794d5f883

--- request headers ---
Accept: application/json
X-Fault-Key: b1de791a-8d8b-40c2-b30c-260979b16548
X-Fault: unavailable-once
X-Correlation-Id: qa-dca47407-e2b5-403c-b318-3e5794d5f883
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dca47407-e2b5-403c-b318-3e5794d5f883
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_78a6c743-6cb2-479e-be51-45fb46145e71/messages","correlationId":"qa-dca47407-e2b5-403c-b318-3e5794d5f883"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ef14f056-8e63-4be7-be89-4b3be34eabc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef14f056-8e63-4be7-be89-4b3be34eabc3
Content-Type: application/json

--- request body ---
{"handle":"qa-cbbc958f36ea","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef14f056-8e63-4be7-be89-4b3be34eabc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1f1d199-e700-4bab-9c68-b709eec04bc8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f72e86e7-28a5-4543-a8ac-6b48127fdd0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f72e86e7-28a5-4543-a8ac-6b48127fdd0f
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f72e86e7-28a5-4543-a8ac-6b48127fdd0f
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
correlation: qa-8544b0cd-4dbb-4498-8f55-76296a409ffa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8544b0cd-4dbb-4498-8f55-76296a409ffa
Content-Type: application/json

--- request body ---
{"handle":"qa-cbbc958f36ea","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8544b0cd-4dbb-4498-8f55-76296a409ffa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8544b0cd-4dbb-4498-8f55-76296a409ffa"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d60c0506-1bd7-4251-8635-93cdfe18dd9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d60c0506-1bd7-4251-8635-93cdfe18dd9a
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d60c0506-1bd7-4251-8635-93cdfe18dd9a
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
correlation: qa-8e5e1b3b-789e-4d06-bde4-304822c27bfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e5e1b3b-789e-4d06-bde4-304822c27bfe
Content-Type: application/json

--- request body ---
{"handle":"qa-181332b4fcdd","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e5e1b3b-789e-4d06-bde4-304822c27bfe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e5e1b3b-789e-4d06-bde4-304822c27bfe"}
```
