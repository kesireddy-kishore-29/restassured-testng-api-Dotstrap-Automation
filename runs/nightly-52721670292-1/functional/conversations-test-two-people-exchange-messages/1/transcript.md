# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 412 | `qa-9d0c643c-48f6-4c2e-8232-62c0fd5a0c6d` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-2decd3c9-c091-4a7e-b504-c1a2c0864d65` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-4f2a4fb9-f458-475b-b791-66d64bd099fd` |
| 4 | `POST /v1/conversations` | 201 | 89 | `qa-89b6bac7-b9d9-4574-a40a-dd32d8f8f287` |
| 5 | `POST /v1/auth/token` | 200 | 39 | `qa-14a5df0d-e6f9-44c6-81de-46e07a25d12e` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 45 | `qa-78cdf1f7-eab6-4a4c-b5ae-5f4c96905f30` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 27 | `qa-1dfd2bc3-e43c-4cd7-90a6-4a034a96931b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3603de51-aba1-4bfa-a085-55e61e1b713f` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-731ecb26-c645-42de-837d-e5fab366df18` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ab5a4f73-debd-4bd3-acd4-0759dbe315b6` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-f43ae618-ca46-46de-85bc-1f0bbafbce79` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9d0c643c-48f6-4c2e-8232-62c0fd5a0c6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d0c643c-48f6-4c2e-8232-62c0fd5a0c6d
Content-Type: application/json

--- request body ---
{"handle":"qa-936a7ed8042f","displayName":"QA 936a7ed8042f","password":"****","region":"eu"}

--- response: 201 in 412 ms ---
Date: Wed, 30 Dec 2026 09:31:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d0c643c-48f6-4c2e-8232-62c0fd5a0c6d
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
Location: /v1/accounts/qa-936a7ed8042f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7239e658-d5b7-49fe-90f5-da610d3ab956","handle":"qa-936a7ed8042f","displayName":"QA 936a7ed8042f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:26.841485683Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2decd3c9-c091-4a7e-b504-c1a2c0864d65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2decd3c9-c091-4a7e-b504-c1a2c0864d65
Content-Type: application/json

--- request body ---
{"handle":"qa-09855ba3b1bd","displayName":"QA 09855ba3b1bd","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2decd3c9-c091-4a7e-b504-c1a2c0864d65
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
Location: /v1/accounts/qa-09855ba3b1bd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ce75207-5684-4cea-b61c-dff86ee24123","handle":"qa-09855ba3b1bd","displayName":"QA 09855ba3b1bd","region":"eu","role":"user","createdAt":"2026-12-30T09:31:27.272869444Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4f2a4fb9-f458-475b-b791-66d64bd099fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f2a4fb9-f458-475b-b791-66d64bd099fd
Content-Type: application/json

--- request body ---
{"handle":"qa-936a7ed8042f","password":"****"}

--- response: 200 in 46 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f2a4fb9-f458-475b-b791-66d64bd099fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7239e658-d5b7-49fe-90f5-da610d3ab956"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-89b6bac7-b9d9-4574-a40a-dd32d8f8f287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89b6bac7-b9d9-4574-a40a-dd32d8f8f287
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-09855ba3b1bd","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 89 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-89b6bac7-b9d9-4574-a40a-dd32d8f8f287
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
Location: /v1/conversations/cnv_e3649103-6b40-4e25-9ad7-05b921f6d0c7
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_e3649103-6b40-4e25-9ad7-05b921f6d0c7","subject":"Lunch?","status":"open","region":"eu","participants":["qa-936a7ed8042f","qa-09855ba3b1bd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:27.477687710Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-14a5df0d-e6f9-44c6-81de-46e07a25d12e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14a5df0d-e6f9-44c6-81de-46e07a25d12e
Content-Type: application/json

--- request body ---
{"handle":"qa-09855ba3b1bd","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-14a5df0d-e6f9-44c6-81de-46e07a25d12e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ce75207-5684-4cea-b61c-dff86ee24123"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_e3649103-6b40-4e25-9ad7-05b921f6d0c7/messages
correlation: qa-78cdf1f7-eab6-4a4c-b5ae-5f4c96905f30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78cdf1f7-eab6-4a4c-b5ae-5f4c96905f30
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 45 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-78cdf1f7-eab6-4a4c-b5ae-5f4c96905f30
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
Content-Length: 203

{"id":"msg_9da3f6ae-0ff5-4214-b023-188b1201d869","conversationId":"cnv_e3649103-6b40-4e25-9ad7-05b921f6d0c7","sender":"qa-09855ba3b1bd","body":"Friday works","createdAt":"2026-12-30T09:31:27.636370247Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_e3649103-6b40-4e25-9ad7-05b921f6d0c7/messages
correlation: qa-1dfd2bc3-e43c-4cd7-90a6-4a034a96931b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dfd2bc3-e43c-4cd7-90a6-4a034a96931b
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dfd2bc3-e43c-4cd7-90a6-4a034a96931b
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
Content-Length: 432

{"items":[{"id":"msg_044fefa9-0acf-4e4a-bc3f-8bfd80f4b658","conversationId":"cnv_e3649103-6b40-4e25-9ad7-05b921f6d0c7","sender":"qa-936a7ed8042f","body":"Free on Friday?","createdAt":"2026-12-30T09:31:27.478087927Z"},{"id":"msg_9da3f6ae-0ff5-4214-b023-188b1201d869","conversationId":"cnv_e3649103-6b40-4e25-9ad7-05b921f6d0c7","sender":"qa-09855ba3b1bd","body":"Friday works","createdAt":"2026-12-30T09:31:27.636370247Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3603de51-aba1-4bfa-a085-55e61e1b713f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3603de51-aba1-4bfa-a085-55e61e1b713f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3603de51-aba1-4bfa-a085-55e61e1b713f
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-731ecb26-c645-42de-837d-e5fab366df18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-731ecb26-c645-42de-837d-e5fab366df18
Content-Type: application/json

--- request body ---
{"handle":"qa-09855ba3b1bd","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-731ecb26-c645-42de-837d-e5fab366df18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-731ecb26-c645-42de-837d-e5fab366df18"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ab5a4f73-debd-4bd3-acd4-0759dbe315b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab5a4f73-debd-4bd3-acd4-0759dbe315b6
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ab5a4f73-debd-4bd3-acd4-0759dbe315b6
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
correlation: qa-f43ae618-ca46-46de-85bc-1f0bbafbce79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f43ae618-ca46-46de-85bc-1f0bbafbce79
Content-Type: application/json

--- request body ---
{"handle":"qa-936a7ed8042f","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f43ae618-ca46-46de-85bc-1f0bbafbce79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f43ae618-ca46-46de-85bc-1f0bbafbce79"}
```
