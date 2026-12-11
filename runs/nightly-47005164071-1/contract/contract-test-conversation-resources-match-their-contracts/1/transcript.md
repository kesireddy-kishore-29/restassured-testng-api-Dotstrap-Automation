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
| 1 | `POST /v1/accounts` | 201 | 313 | `qa-961f1e4b-79c0-42fd-bd09-ee274a538090` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-e2c31bcd-535a-4ad2-a678-cc6629df0f94` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-37bd830b-da9d-4ffd-8aca-ee3eb0018ef5` |
| 4 | `POST /v1/conversations` | 201 | 60 | `qa-5a37c225-1cd7-4ced-80bc-2e534d0f2367` |
| 5 | `GET /v1/conversations` | 200 | 25 | `qa-93db80a3-40ea-48b6-b16c-773fdd245e68` |
| 6 | `GET /v1/conversations/{id}` | 200 | 34 | `qa-750febf0-2e9c-47f1-a609-9afd9148b747` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-c27fb16b-2c87-40b3-b755-bacec300a059` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 12 | `qa-323a43f4-d112-4830-8cdd-a3c8978959e7` |
| 9 | `POST /v1/auth/token` | 200 | 9 | `qa-3cf17463-9a63-42b3-9925-545555d5f433` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-8986e9a0-ce6b-4e78-b709-8748e4924a11` |
| 11 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b0378b8f-e5cc-446b-8f4c-d84cb488bb29` |
| 12 | `POST /v1/auth/token` | 401 | 7 | `qa-3de6deef-9bcb-46a9-97bb-cfaf87fad307` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-47000078-ed9a-4791-9c16-476f953094ce` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-3a7d65de-620e-4c31-a40f-164e49e36ac8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-961f1e4b-79c0-42fd-bd09-ee274a538090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-961f1e4b-79c0-42fd-bd09-ee274a538090
Content-Type: application/json

--- request body ---
{"handle":"qa-6da658ea6426","displayName":"QA 6da658ea6426","password":"****","region":"eu"}

--- response: 201 in 313 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-961f1e4b-79c0-42fd-bd09-ee274a538090
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-6da658ea6426
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6be1bd8-f7ad-45f2-8b6e-27de4a5bcb9b","handle":"qa-6da658ea6426","displayName":"QA 6da658ea6426","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.107257293Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e2c31bcd-535a-4ad2-a678-cc6629df0f94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2c31bcd-535a-4ad2-a678-cc6629df0f94
Content-Type: application/json

--- request body ---
{"handle":"qa-7d5a1b699641","displayName":"QA 7d5a1b699641","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2c31bcd-535a-4ad2-a678-cc6629df0f94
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
Location: /v1/accounts/qa-7d5a1b699641
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd0869c9-4c5c-46d3-a65f-eedd2512d8ca","handle":"qa-7d5a1b699641","displayName":"QA 7d5a1b699641","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.417162385Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-37bd830b-da9d-4ffd-8aca-ee3eb0018ef5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37bd830b-da9d-4ffd-8aca-ee3eb0018ef5
Content-Type: application/json

--- request body ---
{"handle":"qa-6da658ea6426","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-37bd830b-da9d-4ffd-8aca-ee3eb0018ef5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6be1bd8-f7ad-45f2-8b6e-27de4a5bcb9b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5a37c225-1cd7-4ced-80bc-2e534d0f2367

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a37c225-1cd7-4ced-80bc-2e534d0f2367
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d5a1b699641","subject":"Contract check","message":"Hello"}

--- response: 201 in 60 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a37c225-1cd7-4ced-80bc-2e534d0f2367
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
Location: /v1/conversations/cnv_56446a0c-8679-410b-abe3-cc19b6e78192
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_56446a0c-8679-410b-abe3-cc19b6e78192","subject":"Contract check","status":"open","region":"eu","participants":["qa-6da658ea6426","qa-7d5a1b699641"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.525932893Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-93db80a3-40ea-48b6-b16c-773fdd245e68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93db80a3-40ea-48b6-b16c-773fdd245e68
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-93db80a3-40ea-48b6-b16c-773fdd245e68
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

{"items":[{"id":"cnv_56446a0c-8679-410b-abe3-cc19b6e78192","subject":"Contract check","status":"open","region":"eu","participants":["qa-6da658ea6426","qa-7d5a1b699641"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.525932893Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_56446a0c-8679-410b-abe3-cc19b6e78192
correlation: qa-750febf0-2e9c-47f1-a609-9afd9148b747

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-750febf0-2e9c-47f1-a609-9afd9148b747
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-750febf0-2e9c-47f1-a609-9afd9148b747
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

{"id":"cnv_56446a0c-8679-410b-abe3-cc19b6e78192","subject":"Contract check","status":"open","region":"eu","participants":["qa-6da658ea6426","qa-7d5a1b699641"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.525932893Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_56446a0c-8679-410b-abe3-cc19b6e78192/messages
correlation: qa-c27fb16b-2c87-40b3-b755-bacec300a059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c27fb16b-2c87-40b3-b755-bacec300a059
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-c27fb16b-2c87-40b3-b755-bacec300a059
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

{"id":"msg_d538a196-6f33-4707-85e1-8b1250c5075d","conversationId":"cnv_56446a0c-8679-410b-abe3-cc19b6e78192","sender":"qa-6da658ea6426","body":"Second","createdAt":"2026-12-03T00:40:39.687011992Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_56446a0c-8679-410b-abe3-cc19b6e78192/messages
correlation: qa-323a43f4-d112-4830-8cdd-a3c8978959e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-323a43f4-d112-4830-8cdd-a3c8978959e7
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-323a43f4-d112-4830-8cdd-a3c8978959e7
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

{"items":[{"id":"msg_73b6a44a-56d0-4dd6-a78e-fccefd05562a","conversationId":"cnv_56446a0c-8679-410b-abe3-cc19b6e78192","sender":"qa-6da658ea6426","body":"Hello","createdAt":"2026-12-03T00:40:39.526119391Z"},{"id":"msg_d538a196-6f33-4707-85e1-8b1250c5075d","conversationId":"cnv_56446a0c-8679-410b-abe3-cc19b6e78192","sender":"qa-6da658ea6426","body":"Second","createdAt":"2026-12-03T00:40:39.687011992Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3cf17463-9a63-42b3-9925-545555d5f433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cf17463-9a63-42b3-9925-545555d5f433
Content-Type: application/json

--- request body ---
{"handle":"qa-7d5a1b699641","password":"****"}

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cf17463-9a63-42b3-9925-545555d5f433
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd0869c9-4c5c-46d3-a65f-eedd2512d8ca"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_56446a0c-8679-410b-abe3-cc19b6e78192/read
correlation: qa-8986e9a0-ce6b-4e78-b709-8748e4924a11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8986e9a0-ce6b-4e78-b709-8748e4924a11
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-8986e9a0-ce6b-4e78-b709-8748e4924a11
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

{"conversationId":"cnv_56446a0c-8679-410b-abe3-cc19b6e78192","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0378b8f-e5cc-446b-8f4c-d84cb488bb29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0378b8f-e5cc-446b-8f4c-d84cb488bb29
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0378b8f-e5cc-446b-8f4c-d84cb488bb29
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
correlation: qa-3de6deef-9bcb-46a9-97bb-cfaf87fad307

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3de6deef-9bcb-46a9-97bb-cfaf87fad307
Content-Type: application/json

--- request body ---
{"handle":"qa-7d5a1b699641","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3de6deef-9bcb-46a9-97bb-cfaf87fad307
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3de6deef-9bcb-46a9-97bb-cfaf87fad307"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-47000078-ed9a-4791-9c16-476f953094ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47000078-ed9a-4791-9c16-476f953094ce
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-47000078-ed9a-4791-9c16-476f953094ce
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
correlation: qa-3a7d65de-620e-4c31-a40f-164e49e36ac8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a7d65de-620e-4c31-a40f-164e49e36ac8
Content-Type: application/json

--- request body ---
{"handle":"qa-6da658ea6426","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a7d65de-620e-4c31-a40f-164e49e36ac8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3a7d65de-620e-4c31-a40f-164e49e36ac8"}
```
