# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-64c53b9a-091c-4c00-b9c8-65b2041f1384` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-bfb5ba50-7e86-4ec2-9e14-e13c068048fd` |
| 3 | `POST /v1/accounts` | 201 | 9 | `qa-90dbd8cc-e8bd-47df-9d20-2a32d05c0675` |
| 4 | `POST /v1/auth/token` | 200 | 10 | `qa-982b1040-6ae6-4121-a9fe-6d5eb53859ed` |
| 5 | `POST /v1/conversations` | 201 | 4 | `qa-e323db21-fd48-41c5-85e7-53624ad8fc6f` |
| 6 | `POST /v1/auth/token` | 200 | 7 | `qa-2e90b93d-1495-4ef1-8d06-a615817d4fa4` |
| 7 | `GET /v1/conversations/{id}` | 403 | 5 | `qa-cb1adadc-c0da-407d-a7bc-62639659a3a6` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 5 | `qa-6c87b7df-38b3-461e-b5c5-8fbde26b617c` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-6dcb9c49-b328-4d6b-803e-2f00ddd6b1e9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-aede1cf7-bd4c-451a-b5c5-ab0d05392207` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-0c2ada7c-0b8c-4c92-b146-0be3067b6067` |
| 12 | `POST /v1/auth/token` | 200 | 5 | `qa-31a22893-39ef-4d62-80ca-648241586b9c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-b7b66f42-2cc4-4ea2-91b7-84cca0c78c89` |
| 14 | `POST /v1/auth/token` | 401 | 3 | `qa-496e9c03-5581-44e0-abef-3bb397b86461` |
| 15 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-2429d315-3a31-4710-b179-692025f1c305` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-55b45a87-6ab6-4162-b4b8-e0ae71d27dae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-64c53b9a-091c-4c00-b9c8-65b2041f1384

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64c53b9a-091c-4c00-b9c8-65b2041f1384
Content-Type: application/json

--- request body ---
{"handle":"qa-863349766fe8","displayName":"QA 863349766fe8","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-64c53b9a-091c-4c00-b9c8-65b2041f1384
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-863349766fe8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d7f21d4-7574-4aa7-985e-d8d31b8b7a01","handle":"qa-863349766fe8","displayName":"QA 863349766fe8","region":"eu","role":"user","createdAt":"2026-12-26T08:48:00.054990586Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bfb5ba50-7e86-4ec2-9e14-e13c068048fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfb5ba50-7e86-4ec2-9e14-e13c068048fd
Content-Type: application/json

--- request body ---
{"handle":"qa-8d40e8a9e83b","displayName":"QA 8d40e8a9e83b","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfb5ba50-7e86-4ec2-9e14-e13c068048fd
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
Location: /v1/accounts/qa-8d40e8a9e83b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13c2d6df-9166-401d-9584-3b59e4e54340","handle":"qa-8d40e8a9e83b","displayName":"QA 8d40e8a9e83b","region":"eu","role":"user","createdAt":"2026-12-26T08:48:00.080459479Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-90dbd8cc-e8bd-47df-9d20-2a32d05c0675

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90dbd8cc-e8bd-47df-9d20-2a32d05c0675
Content-Type: application/json

--- request body ---
{"handle":"qa-1ae9ac0a4775","displayName":"QA 1ae9ac0a4775","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-90dbd8cc-e8bd-47df-9d20-2a32d05c0675
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-1ae9ac0a4775
X-Served-Region: eu
Content-Length: 181

{"id":"acc_711146a8-43f3-4153-b6cf-24a9c0b67bdb","handle":"qa-1ae9ac0a4775","displayName":"QA 1ae9ac0a4775","region":"eu","role":"user","createdAt":"2026-12-26T08:48:00.102864475Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-982b1040-6ae6-4121-a9fe-6d5eb53859ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-982b1040-6ae6-4121-a9fe-6d5eb53859ed
Content-Type: application/json

--- request body ---
{"handle":"qa-863349766fe8","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-982b1040-6ae6-4121-a9fe-6d5eb53859ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d7f21d4-7574-4aa7-985e-d8d31b8b7a01"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e323db21-fd48-41c5-85e7-53624ad8fc6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e323db21-fd48-41c5-85e7-53624ad8fc6f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8d40e8a9e83b","subject":"Private","message":"Just us"}

--- response: 201 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e323db21-fd48-41c5-85e7-53624ad8fc6f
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
Location: /v1/conversations/cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b","subject":"Private","status":"open","region":"eu","participants":["qa-863349766fe8","qa-8d40e8a9e83b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:48:00.127138038Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2e90b93d-1495-4ef1-8d06-a615817d4fa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e90b93d-1495-4ef1-8d06-a615817d4fa4
Content-Type: application/json

--- request body ---
{"handle":"qa-1ae9ac0a4775","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e90b93d-1495-4ef1-8d06-a615817d4fa4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_711146a8-43f3-4153-b6cf-24a9c0b67bdb"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b
correlation: qa-cb1adadc-c0da-407d-a7bc-62639659a3a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb1adadc-c0da-407d-a7bc-62639659a3a6
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb1adadc-c0da-407d-a7bc-62639659a3a6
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b","correlationId":"qa-cb1adadc-c0da-407d-a7bc-62639659a3a6"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b/messages
correlation: qa-6c87b7df-38b3-461e-b5c5-8fbde26b617c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c87b7df-38b3-461e-b5c5-8fbde26b617c
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c87b7df-38b3-461e-b5c5-8fbde26b617c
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b/messages","correlationId":"qa-6c87b7df-38b3-461e-b5c5-8fbde26b617c"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b/messages
correlation: qa-6dcb9c49-b328-4d6b-803e-2f00ddd6b1e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dcb9c49-b328-4d6b-803e-2f00ddd6b1e9
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 6 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6dcb9c49-b328-4d6b-803e-2f00ddd6b1e9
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_dea3ebe4-b5ba-4e8f-bf80-6b2299559d3b/messages","correlationId":"qa-6dcb9c49-b328-4d6b-803e-2f00ddd6b1e9"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aede1cf7-bd4c-451a-b5c5-ab0d05392207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aede1cf7-bd4c-451a-b5c5-ab0d05392207
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aede1cf7-bd4c-451a-b5c5-ab0d05392207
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-0c2ada7c-0b8c-4c92-b146-0be3067b6067

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2ada7c-0b8c-4c92-b146-0be3067b6067
Content-Type: application/json

--- request body ---
{"handle":"qa-1ae9ac0a4775","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c2ada7c-0b8c-4c92-b146-0be3067b6067
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c2ada7c-0b8c-4c92-b146-0be3067b6067"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-31a22893-39ef-4d62-80ca-648241586b9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31a22893-39ef-4d62-80ca-648241586b9c
Content-Type: application/json

--- request body ---
{"handle":"qa-8d40e8a9e83b","password":"****"}

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-31a22893-39ef-4d62-80ca-648241586b9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13c2d6df-9166-401d-9584-3b59e4e54340"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b7b66f42-2cc4-4ea2-91b7-84cca0c78c89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7b66f42-2cc4-4ea2-91b7-84cca0c78c89
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b7b66f42-2cc4-4ea2-91b7-84cca0c78c89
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-496e9c03-5581-44e0-abef-3bb397b86461

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-496e9c03-5581-44e0-abef-3bb397b86461
Content-Type: application/json

--- request body ---
{"handle":"qa-8d40e8a9e83b","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-496e9c03-5581-44e0-abef-3bb397b86461
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-496e9c03-5581-44e0-abef-3bb397b86461"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2429d315-3a31-4710-b179-692025f1c305

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2429d315-3a31-4710-b179-692025f1c305
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2429d315-3a31-4710-b179-692025f1c305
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-55b45a87-6ab6-4162-b4b8-e0ae71d27dae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55b45a87-6ab6-4162-b4b8-e0ae71d27dae
Content-Type: application/json

--- request body ---
{"handle":"qa-863349766fe8","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55b45a87-6ab6-4162-b4b8-e0ae71d27dae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-55b45a87-6ab6-4162-b4b8-e0ae71d27dae"}
```
