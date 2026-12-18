# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 468 | `qa-4d7af581-74da-4355-b294-5ace48a9e990` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-a052c24b-3767-427f-a6dc-10b32088109e` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-b34165c7-5d00-4ee6-a561-7b36f285c4b1` |
| 4 | `POST /v1/conversations` | 201 | 65 | `qa-8ec0adcb-ec55-46af-9d92-fe612af8066b` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 54 | `qa-f63bde70-0fc7-4e9d-9011-6de4a3c511e4` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-42d90dcd-647c-4a74-8d1d-ad4edb75ed9a` |
| 7 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-602d5102-4f00-4374-81ba-7db51963ed08` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 32 | `qa-b4f58d7d-9971-449d-a53e-6e1254078ad9` |
| 9 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-e1e19503-448a-458c-ba4e-eed7a7daa1ec` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-83cd733a-406f-4aec-b144-6d0ac7ece570` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-21e27849-bfc7-4005-9a42-a3b3b243412e` |
| 12 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ea27bb8f-8dbd-4f4e-a168-32edcd9ed626` |
| 13 | `POST /v1/auth/token` | 401 | 15 | `qa-ef9e6703-d948-493c-a29a-9b58aa578cec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4d7af581-74da-4355-b294-5ace48a9e990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d7af581-74da-4355-b294-5ace48a9e990
Content-Type: application/json

--- request body ---
{"handle":"qa-523e5c7686f9","displayName":"QA 523e5c7686f9","password":"****","region":"eu"}

--- response: 201 in 468 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d7af581-74da-4355-b294-5ace48a9e990
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-523e5c7686f9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9b31302-0a95-4238-81b0-54f1af0b915d","handle":"qa-523e5c7686f9","displayName":"QA 523e5c7686f9","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.467742810Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a052c24b-3767-427f-a6dc-10b32088109e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a052c24b-3767-427f-a6dc-10b32088109e
Content-Type: application/json

--- request body ---
{"handle":"qa-ef92811869cf","displayName":"QA ef92811869cf","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-a052c24b-3767-427f-a6dc-10b32088109e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-ef92811869cf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81cab76a-4b8c-47ea-be17-304958d54c7e","handle":"qa-ef92811869cf","displayName":"QA ef92811869cf","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.848248138Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b34165c7-5d00-4ee6-a561-7b36f285c4b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b34165c7-5d00-4ee6-a561-7b36f285c4b1
Content-Type: application/json

--- request body ---
{"handle":"qa-523e5c7686f9","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-b34165c7-5d00-4ee6-a561-7b36f285c4b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9b31302-0a95-4238-81b0-54f1af0b915d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8ec0adcb-ec55-46af-9d92-fe612af8066b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ec0adcb-ec55-46af-9d92-fe612af8066b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ef92811869cf","subject":"Updates","message":"First"}

--- response: 201 in 65 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ec0adcb-ec55-46af-9d92-fe612af8066b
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
Location: /v1/conversations/cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6","subject":"Updates","status":"open","region":"eu","participants":["qa-523e5c7686f9","qa-ef92811869cf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:07.991948933Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6/messages
correlation: qa-f63bde70-0fc7-4e9d-9011-6de4a3c511e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f63bde70-0fc7-4e9d-9011-6de4a3c511e4
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 54 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f63bde70-0fc7-4e9d-9011-6de4a3c511e4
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
Content-Length: 197

{"id":"msg_6469db0b-a164-4b1c-851d-9a6ed1a319ff","conversationId":"cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6","sender":"qa-523e5c7686f9","body":"Second","createdAt":"2026-12-18T08:28:08.150850092Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-42d90dcd-647c-4a74-8d1d-ad4edb75ed9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42d90dcd-647c-4a74-8d1d-ad4edb75ed9a
Content-Type: application/json

--- request body ---
{"handle":"qa-ef92811869cf","password":"****"}

--- response: 200 in 41 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-42d90dcd-647c-4a74-8d1d-ad4edb75ed9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81cab76a-4b8c-47ea-be17-304958d54c7e"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6
correlation: qa-602d5102-4f00-4374-81ba-7db51963ed08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-602d5102-4f00-4374-81ba-7db51963ed08
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-602d5102-4f00-4374-81ba-7db51963ed08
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6","subject":"Updates","status":"open","region":"eu","participants":["qa-523e5c7686f9","qa-ef92811869cf"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-18T08:28:07.991948933Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6/read
correlation: qa-b4f58d7d-9971-449d-a53e-6e1254078ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4f58d7d-9971-449d-a53e-6e1254078ad9
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4f58d7d-9971-449d-a53e-6e1254078ad9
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
Content-Length: 77

{"conversationId":"cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6
correlation: qa-e1e19503-448a-458c-ba4e-eed7a7daa1ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1e19503-448a-458c-ba4e-eed7a7daa1ec
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1e19503-448a-458c-ba4e-eed7a7daa1ec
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
Content-Length: 230

{"id":"cnv_3ac86b71-4576-427c-a5cf-9cf59b6846a6","subject":"Updates","status":"open","region":"eu","participants":["qa-523e5c7686f9","qa-ef92811869cf"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-18T08:28:07.991948933Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83cd733a-406f-4aec-b144-6d0ac7ece570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83cd733a-406f-4aec-b144-6d0ac7ece570
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83cd733a-406f-4aec-b144-6d0ac7ece570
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-21e27849-bfc7-4005-9a42-a3b3b243412e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21e27849-bfc7-4005-9a42-a3b3b243412e
Content-Type: application/json

--- request body ---
{"handle":"qa-ef92811869cf","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21e27849-bfc7-4005-9a42-a3b3b243412e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21e27849-bfc7-4005-9a42-a3b3b243412e"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea27bb8f-8dbd-4f4e-a168-32edcd9ed626

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea27bb8f-8dbd-4f4e-a168-32edcd9ed626
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea27bb8f-8dbd-4f4e-a168-32edcd9ed626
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-ef9e6703-d948-493c-a29a-9b58aa578cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef9e6703-d948-493c-a29a-9b58aa578cec
Content-Type: application/json

--- request body ---
{"handle":"qa-523e5c7686f9","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef9e6703-d948-493c-a29a-9b58aa578cec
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef9e6703-d948-493c-a29a-9b58aa578cec"}
```
