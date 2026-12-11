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
| 1 | `POST /v1/accounts` | 201 | 372 | `qa-4d3c3830-fb7d-49cf-a44f-d3c3616d7614` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-bdaa1720-19c5-4109-b880-39eb5f526031` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-6ac13e22-0505-4a10-96b5-ed4db961dc23` |
| 4 | `POST /v1/conversations` | 201 | 54 | `qa-8c2184ff-55cf-43e3-9648-c23f630a83a2` |
| 5 | `GET /v1/conversations` | 200 | 19 | `qa-0fca0a31-9fc5-439e-bc96-1dde45b1e336` |
| 6 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-8b3b8b09-f285-4e35-80bb-32afd5a7632d` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-99f0ba47-12eb-48f5-8a04-8fb75a6b6cc1` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 14 | `qa-657820e2-9561-4d7e-be9d-73e7ad88e6ab` |
| 9 | `POST /v1/auth/token` | 200 | 12 | `qa-a5f324df-3204-4040-b4f2-a44b3c1b3efa` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 16 | `qa-09962df5-ee02-4712-a011-1159e66a517b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-fb806814-bec2-486b-96a4-e0823b00f628` |
| 12 | `POST /v1/auth/token` | 401 | 16 | `qa-956089fc-9688-4a35-9cf1-dff116fdf29b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-773848f9-87ff-4c5e-9a77-c0e89423b61d` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-4b6534c0-b3b1-4e70-ac37-846e3df3fff2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4d3c3830-fb7d-49cf-a44f-d3c3616d7614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d3c3830-fb7d-49cf-a44f-d3c3616d7614
Content-Type: application/json

--- request body ---
{"handle":"qa-775216f0bd30","displayName":"QA 775216f0bd30","password":"****","region":"eu"}

--- response: 201 in 372 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d3c3830-fb7d-49cf-a44f-d3c3616d7614
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-775216f0bd30
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2afeb3e8-67f6-418c-aa94-54d3db7b2d56","handle":"qa-775216f0bd30","displayName":"QA 775216f0bd30","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.121353745Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bdaa1720-19c5-4109-b880-39eb5f526031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdaa1720-19c5-4109-b880-39eb5f526031
Content-Type: application/json

--- request body ---
{"handle":"qa-51a21e944cff","displayName":"QA 51a21e944cff","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdaa1720-19c5-4109-b880-39eb5f526031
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
Location: /v1/accounts/qa-51a21e944cff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dfb3fbbc-d166-4ac1-8137-54fb3656e843","handle":"qa-51a21e944cff","displayName":"QA 51a21e944cff","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.447383690Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ac13e22-0505-4a10-96b5-ed4db961dc23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ac13e22-0505-4a10-96b5-ed4db961dc23
Content-Type: application/json

--- request body ---
{"handle":"qa-775216f0bd30","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ac13e22-0505-4a10-96b5-ed4db961dc23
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2afeb3e8-67f6-418c-aa94-54d3db7b2d56"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8c2184ff-55cf-43e3-9648-c23f630a83a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c2184ff-55cf-43e3-9648-c23f630a83a2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-51a21e944cff","subject":"Contract check","message":"Hello"}

--- response: 201 in 54 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c2184ff-55cf-43e3-9648-c23f630a83a2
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
Location: /v1/conversations/cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83","subject":"Contract check","status":"open","region":"eu","participants":["qa-775216f0bd30","qa-51a21e944cff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:00.559650245Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-0fca0a31-9fc5-439e-bc96-1dde45b1e336

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fca0a31-9fc5-439e-bc96-1dde45b1e336
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fca0a31-9fc5-439e-bc96-1dde45b1e336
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

{"items":[{"id":"cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83","subject":"Contract check","status":"open","region":"eu","participants":["qa-775216f0bd30","qa-51a21e944cff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:00.559650245Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83
correlation: qa-8b3b8b09-f285-4e35-80bb-32afd5a7632d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b3b8b09-f285-4e35-80bb-32afd5a7632d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b3b8b09-f285-4e35-80bb-32afd5a7632d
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

{"id":"cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83","subject":"Contract check","status":"open","region":"eu","participants":["qa-775216f0bd30","qa-51a21e944cff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:00.559650245Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83/messages
correlation: qa-99f0ba47-12eb-48f5-8a04-8fb75a6b6cc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99f0ba47-12eb-48f5-8a04-8fb75a6b6cc1
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-99f0ba47-12eb-48f5-8a04-8fb75a6b6cc1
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

{"id":"msg_850e6513-6413-4add-aca8-7d4a6f05c766","conversationId":"cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83","sender":"qa-775216f0bd30","body":"Second","createdAt":"2026-12-06T10:33:00.699178804Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83/messages
correlation: qa-657820e2-9561-4d7e-be9d-73e7ad88e6ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-657820e2-9561-4d7e-be9d-73e7ad88e6ab
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-657820e2-9561-4d7e-be9d-73e7ad88e6ab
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

{"items":[{"id":"msg_c51f0c30-d0aa-4535-8781-4147ffc01213","conversationId":"cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83","sender":"qa-775216f0bd30","body":"Hello","createdAt":"2026-12-06T10:33:00.568922256Z"},{"id":"msg_850e6513-6413-4add-aca8-7d4a6f05c766","conversationId":"cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83","sender":"qa-775216f0bd30","body":"Second","createdAt":"2026-12-06T10:33:00.699178804Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a5f324df-3204-4040-b4f2-a44b3c1b3efa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5f324df-3204-4040-b4f2-a44b3c1b3efa
Content-Type: application/json

--- request body ---
{"handle":"qa-51a21e944cff","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5f324df-3204-4040-b4f2-a44b3c1b3efa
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dfb3fbbc-d166-4ac1-8137-54fb3656e843"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83/read
correlation: qa-09962df5-ee02-4712-a011-1159e66a517b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09962df5-ee02-4712-a011-1159e66a517b
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-09962df5-ee02-4712-a011-1159e66a517b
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

{"conversationId":"cnv_e0cf03b2-df6f-4ddc-9d99-a2a1de7e9a83","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fb806814-bec2-486b-96a4-e0823b00f628

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb806814-bec2-486b-96a4-e0823b00f628
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fb806814-bec2-486b-96a4-e0823b00f628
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
correlation: qa-956089fc-9688-4a35-9cf1-dff116fdf29b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-956089fc-9688-4a35-9cf1-dff116fdf29b
Content-Type: application/json

--- request body ---
{"handle":"qa-51a21e944cff","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-956089fc-9688-4a35-9cf1-dff116fdf29b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-956089fc-9688-4a35-9cf1-dff116fdf29b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-773848f9-87ff-4c5e-9a77-c0e89423b61d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-773848f9-87ff-4c5e-9a77-c0e89423b61d
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-773848f9-87ff-4c5e-9a77-c0e89423b61d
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
correlation: qa-4b6534c0-b3b1-4e70-ac37-846e3df3fff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b6534c0-b3b1-4e70-ac37-846e3df3fff2
Content-Type: application/json

--- request body ---
{"handle":"qa-775216f0bd30","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b6534c0-b3b1-4e70-ac37-846e3df3fff2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4b6534c0-b3b1-4e70-ac37-846e3df3fff2"}
```
