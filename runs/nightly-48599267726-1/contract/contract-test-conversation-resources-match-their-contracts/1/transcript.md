# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 448 | `qa-415af161-89a1-48b9-b8e6-b1331c0c6f82` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-2442cf6b-30e0-4943-aa64-62da749d1dc5` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-b5d0907d-81c2-4d6d-b8ff-45b11ce10165` |
| 4 | `POST /v1/conversations` | 201 | 71 | `qa-7dcda015-3a4a-4fcc-99ac-2cb7e5311619` |
| 5 | `GET /v1/conversations` | 200 | 39 | `qa-0ca3df82-ec3b-48bd-866c-c7293e6c516f` |
| 6 | `GET /v1/conversations/{id}` | 200 | 18 | `qa-8a64625e-cfd0-4707-b88f-c5150d808157` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-71feb98b-f35c-4383-a809-3491b9bcd682` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-1b069a23-b5d6-42bf-b24e-975f21e7faec` |
| 9 | `POST /v1/auth/token` | 200 | 12 | `qa-a2e97c25-63b1-45af-ac36-e5966cf94d5d` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 9 | `qa-95313503-b59e-49d8-aa87-2729700d41ef` |
| 11 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-602f32e2-329b-4bb3-8e3e-0a83eeaa8624` |
| 12 | `POST /v1/auth/token` | 401 | 12 | `qa-20ae192e-279f-498f-aab3-541500919802` |
| 13 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-eb115bb6-4a6e-4b26-ad35-40497c957d39` |
| 14 | `POST /v1/auth/token` | 401 | 18 | `qa-0565f177-b4fd-433e-8aa3-7cbf8e7ac4d8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-415af161-89a1-48b9-b8e6-b1331c0c6f82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-415af161-89a1-48b9-b8e6-b1331c0c6f82
Content-Type: application/json

--- request body ---
{"handle":"qa-cd585548ed81","displayName":"QA cd585548ed81","password":"****","region":"eu"}

--- response: 201 in 448 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-415af161-89a1-48b9-b8e6-b1331c0c6f82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-cd585548ed81
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96a819ed-707c-4aeb-8b49-2f79b1e031a1","handle":"qa-cd585548ed81","displayName":"QA cd585548ed81","region":"eu","role":"user","createdAt":"2026-12-10T16:58:18.529786689Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2442cf6b-30e0-4943-aa64-62da749d1dc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2442cf6b-30e0-4943-aa64-62da749d1dc5
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2caf7ae057","displayName":"QA 3a2caf7ae057","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2442cf6b-30e0-4943-aa64-62da749d1dc5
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
Location: /v1/accounts/qa-3a2caf7ae057
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb717b8c-9adb-40b6-b2d3-14d77a0d6bef","handle":"qa-3a2caf7ae057","displayName":"QA 3a2caf7ae057","region":"eu","role":"user","createdAt":"2026-12-10T16:58:18.939224992Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b5d0907d-81c2-4d6d-b8ff-45b11ce10165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5d0907d-81c2-4d6d-b8ff-45b11ce10165
Content-Type: application/json

--- request body ---
{"handle":"qa-cd585548ed81","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5d0907d-81c2-4d6d-b8ff-45b11ce10165
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96a819ed-707c-4aeb-8b49-2f79b1e031a1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7dcda015-3a4a-4fcc-99ac-2cb7e5311619

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dcda015-3a4a-4fcc-99ac-2cb7e5311619
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3a2caf7ae057","subject":"Contract check","message":"Hello"}

--- response: 201 in 71 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dcda015-3a4a-4fcc-99ac-2cb7e5311619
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
Location: /v1/conversations/cnv_e4846202-ca68-4472-af98-c6f86de18430
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e4846202-ca68-4472-af98-c6f86de18430","subject":"Contract check","status":"open","region":"eu","participants":["qa-cd585548ed81","qa-3a2caf7ae057"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.082511352Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-0ca3df82-ec3b-48bd-866c-c7293e6c516f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ca3df82-ec3b-48bd-866c-c7293e6c516f
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ca3df82-ec3b-48bd-866c-c7293e6c516f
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
Content-Length: 259

{"items":[{"id":"cnv_e4846202-ca68-4472-af98-c6f86de18430","subject":"Contract check","status":"open","region":"eu","participants":["qa-cd585548ed81","qa-3a2caf7ae057"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.082511352Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_e4846202-ca68-4472-af98-c6f86de18430
correlation: qa-8a64625e-cfd0-4707-b88f-c5150d808157

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a64625e-cfd0-4707-b88f-c5150d808157
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a64625e-cfd0-4707-b88f-c5150d808157
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e4846202-ca68-4472-af98-c6f86de18430","subject":"Contract check","status":"open","region":"eu","participants":["qa-cd585548ed81","qa-3a2caf7ae057"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.082511352Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_e4846202-ca68-4472-af98-c6f86de18430/messages
correlation: qa-71feb98b-f35c-4383-a809-3491b9bcd682

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71feb98b-f35c-4383-a809-3491b9bcd682
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-71feb98b-f35c-4383-a809-3491b9bcd682
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 197

{"id":"msg_ff4ae991-c75f-4c14-957f-4543c398ebb4","conversationId":"cnv_e4846202-ca68-4472-af98-c6f86de18430","sender":"qa-cd585548ed81","body":"Second","createdAt":"2026-12-10T16:58:19.288341654Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_e4846202-ca68-4472-af98-c6f86de18430/messages
correlation: qa-1b069a23-b5d6-42bf-b24e-975f21e7faec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b069a23-b5d6-42bf-b24e-975f21e7faec
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b069a23-b5d6-42bf-b24e-975f21e7faec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_442a501b-cc3a-4c80-85f5-55363aa0d08a","conversationId":"cnv_e4846202-ca68-4472-af98-c6f86de18430","sender":"qa-cd585548ed81","body":"Hello","createdAt":"2026-12-10T16:58:19.087132981Z"},{"id":"msg_ff4ae991-c75f-4c14-957f-4543c398ebb4","conversationId":"cnv_e4846202-ca68-4472-af98-c6f86de18430","sender":"qa-cd585548ed81","body":"Second","createdAt":"2026-12-10T16:58:19.288341654Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a2e97c25-63b1-45af-ac36-e5966cf94d5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2e97c25-63b1-45af-ac36-e5966cf94d5d
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2caf7ae057","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2e97c25-63b1-45af-ac36-e5966cf94d5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb717b8c-9adb-40b6-b2d3-14d77a0d6bef"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_e4846202-ca68-4472-af98-c6f86de18430/read
correlation: qa-95313503-b59e-49d8-aa87-2729700d41ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95313503-b59e-49d8-aa87-2729700d41ef
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-95313503-b59e-49d8-aa87-2729700d41ef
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
Content-Length: 77

{"conversationId":"cnv_e4846202-ca68-4472-af98-c6f86de18430","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-602f32e2-329b-4bb3-8e3e-0a83eeaa8624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-602f32e2-329b-4bb3-8e3e-0a83eeaa8624
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-602f32e2-329b-4bb3-8e3e-0a83eeaa8624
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-20ae192e-279f-498f-aab3-541500919802

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20ae192e-279f-498f-aab3-541500919802
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2caf7ae057","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20ae192e-279f-498f-aab3-541500919802
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20ae192e-279f-498f-aab3-541500919802"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb115bb6-4a6e-4b26-ad35-40497c957d39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb115bb6-4a6e-4b26-ad35-40497c957d39
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb115bb6-4a6e-4b26-ad35-40497c957d39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-0565f177-b4fd-433e-8aa3-7cbf8e7ac4d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0565f177-b4fd-433e-8aa3-7cbf8e7ac4d8
Content-Type: application/json

--- request body ---
{"handle":"qa-cd585548ed81","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0565f177-b4fd-433e-8aa3-7cbf8e7ac4d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0565f177-b4fd-433e-8aa3-7cbf8e7ac4d8"}
```
