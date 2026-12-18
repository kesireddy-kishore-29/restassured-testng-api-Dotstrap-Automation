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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-01f427ae-1086-4a10-85e1-7791e895f4dd` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-4e09313e-f4ac-4938-93d6-edaf1e1af102` |
| 3 | `POST /v1/auth/token` | 200 | 5 | `qa-2af47794-1c44-456b-afea-1711aa8a22ae` |
| 4 | `POST /v1/conversations` | 201 | 3 | `qa-34ef7d0e-baee-4750-a50c-4f04f86aef12` |
| 5 | `GET /v1/conversations` | 200 | 22 | `qa-f0dd82bf-c03f-41fe-bb65-978c98306093` |
| 6 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-b2f9bebd-d5dd-4b6a-9ca8-3e09b6787ecf` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-9082499d-565a-4295-8449-3ec0f901b9dc` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-c456dd22-ed78-4ab8-845b-224e616d7fd7` |
| 9 | `POST /v1/auth/token` | 200 | 5 | `qa-b8a76b49-f72b-4b2c-a6ee-706ddd8f1dff` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 6 | `qa-3d126f0a-dbc0-4aaa-adc7-2d498d7c936a` |
| 11 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-36c56593-5a16-4be8-aae6-2c071e2ebc0b` |
| 12 | `POST /v1/auth/token` | 401 | 6 | `qa-8aae530e-b977-4741-8af7-a0b3eb13cfde` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-10a4ccde-ef87-4d23-b926-5152334ec25a` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-ba1db165-a61e-4865-b4fb-7e1bb1852070` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-01f427ae-1086-4a10-85e1-7791e895f4dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01f427ae-1086-4a10-85e1-7791e895f4dd
Content-Type: application/json

--- request body ---
{"handle":"qa-9275c1a05d95","displayName":"QA 9275c1a05d95","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-01f427ae-1086-4a10-85e1-7791e895f4dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Location: /v1/accounts/qa-9275c1a05d95
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2ee73c7-43f8-4979-9bf2-85c573e674ee","handle":"qa-9275c1a05d95","displayName":"QA 9275c1a05d95","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.403869102Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4e09313e-f4ac-4938-93d6-edaf1e1af102

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e09313e-f4ac-4938-93d6-edaf1e1af102
Content-Type: application/json

--- request body ---
{"handle":"qa-9a9944a7187b","displayName":"QA 9a9944a7187b","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e09313e-f4ac-4938-93d6-edaf1e1af102
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Location: /v1/accounts/qa-9a9944a7187b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_10f3de6b-985e-4fa9-b490-ceba7248b5da","handle":"qa-9a9944a7187b","displayName":"QA 9a9944a7187b","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.418720911Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2af47794-1c44-456b-afea-1711aa8a22ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2af47794-1c44-456b-afea-1711aa8a22ae
Content-Type: application/json

--- request body ---
{"handle":"qa-9275c1a05d95","password":"****"}

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2af47794-1c44-456b-afea-1711aa8a22ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2ee73c7-43f8-4979-9bf2-85c573e674ee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-34ef7d0e-baee-4750-a50c-4f04f86aef12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34ef7d0e-baee-4750-a50c-4f04f86aef12
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9a9944a7187b","subject":"Contract check","message":"Hello"}

--- response: 201 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-34ef7d0e-baee-4750-a50c-4f04f86aef12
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
Location: /v1/conversations/cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8","subject":"Contract check","status":"open","region":"eu","participants":["qa-9275c1a05d95","qa-9a9944a7187b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.437669580Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-f0dd82bf-c03f-41fe-bb65-978c98306093

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0dd82bf-c03f-41fe-bb65-978c98306093
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0dd82bf-c03f-41fe-bb65-978c98306093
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

{"items":[{"id":"cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8","subject":"Contract check","status":"open","region":"eu","participants":["qa-9275c1a05d95","qa-9a9944a7187b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.437669580Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8
correlation: qa-b2f9bebd-d5dd-4b6a-9ca8-3e09b6787ecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2f9bebd-d5dd-4b6a-9ca8-3e09b6787ecf
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2f9bebd-d5dd-4b6a-9ca8-3e09b6787ecf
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

{"id":"cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8","subject":"Contract check","status":"open","region":"eu","participants":["qa-9275c1a05d95","qa-9a9944a7187b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.437669580Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8/messages
correlation: qa-9082499d-565a-4295-8449-3ec0f901b9dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9082499d-565a-4295-8449-3ec0f901b9dc
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9082499d-565a-4295-8449-3ec0f901b9dc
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

{"id":"msg_300e514d-429e-4fec-a0e9-210ba4cf0513","conversationId":"cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8","sender":"qa-9275c1a05d95","body":"Second","createdAt":"2026-12-18T08:28:20.515089998Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8/messages
correlation: qa-c456dd22-ed78-4ab8-845b-224e616d7fd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c456dd22-ed78-4ab8-845b-224e616d7fd7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c456dd22-ed78-4ab8-845b-224e616d7fd7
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

{"items":[{"id":"msg_8f264336-e1d8-4c4a-8b80-dfbcee3b5818","conversationId":"cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8","sender":"qa-9275c1a05d95","body":"Hello","createdAt":"2026-12-18T08:28:20.437674625Z"},{"id":"msg_300e514d-429e-4fec-a0e9-210ba4cf0513","conversationId":"cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8","sender":"qa-9275c1a05d95","body":"Second","createdAt":"2026-12-18T08:28:20.515089998Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-b8a76b49-f72b-4b2c-a6ee-706ddd8f1dff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8a76b49-f72b-4b2c-a6ee-706ddd8f1dff
Content-Type: application/json

--- request body ---
{"handle":"qa-9a9944a7187b","password":"****"}

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8a76b49-f72b-4b2c-a6ee-706ddd8f1dff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_10f3de6b-985e-4fa9-b490-ceba7248b5da"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8/read
correlation: qa-3d126f0a-dbc0-4aaa-adc7-2d498d7c936a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d126f0a-dbc0-4aaa-adc7-2d498d7c936a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d126f0a-dbc0-4aaa-adc7-2d498d7c936a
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

{"conversationId":"cnv_ad60dde6-0b87-4ea8-88cb-8ca7662510d8","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-36c56593-5a16-4be8-aae6-2c071e2ebc0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36c56593-5a16-4be8-aae6-2c071e2ebc0b
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-36c56593-5a16-4be8-aae6-2c071e2ebc0b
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
correlation: qa-8aae530e-b977-4741-8af7-a0b3eb13cfde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aae530e-b977-4741-8af7-a0b3eb13cfde
Content-Type: application/json

--- request body ---
{"handle":"qa-9a9944a7187b","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8aae530e-b977-4741-8af7-a0b3eb13cfde
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8aae530e-b977-4741-8af7-a0b3eb13cfde"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10a4ccde-ef87-4d23-b926-5152334ec25a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10a4ccde-ef87-4d23-b926-5152334ec25a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10a4ccde-ef87-4d23-b926-5152334ec25a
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
correlation: qa-ba1db165-a61e-4865-b4fb-7e1bb1852070

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba1db165-a61e-4865-b4fb-7e1bb1852070
Content-Type: application/json

--- request body ---
{"handle":"qa-9275c1a05d95","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba1db165-a61e-4865-b4fb-7e1bb1852070
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba1db165-a61e-4865-b4fb-7e1bb1852070"}
```
