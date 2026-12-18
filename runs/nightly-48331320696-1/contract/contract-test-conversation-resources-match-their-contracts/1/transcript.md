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
| 1 | `POST /v1/accounts` | 201 | 353 | `qa-f3190aad-37bb-464a-a146-c6f32bcd7c0e` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-1d12d77c-11e4-4e20-bc7c-f06594fa1a73` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-24ff12cd-c406-4597-b013-8a61074ebdb6` |
| 4 | `POST /v1/conversations` | 201 | 45 | `qa-9aa013d8-77e8-4e4b-a466-76a6072d81f3` |
| 5 | `GET /v1/conversations` | 200 | 29 | `qa-56170fa2-5658-4fb2-9784-f22f2f6d8ac2` |
| 6 | `GET /v1/conversations/{id}` | 200 | 25 | `qa-0830e458-9fd3-429f-a3dc-58ee978c6cd3` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-c9757ce8-c7ff-4225-88b4-bc32b679e62c` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 13 | `qa-138b8360-1916-4c81-9437-59a5a5d98051` |
| 9 | `POST /v1/auth/token` | 200 | 22 | `qa-436b2d97-3f5c-41e2-908e-706bb9286fe7` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 11 | `qa-3ba8ce0f-d4aa-428c-b0fb-eb30f758b191` |
| 11 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-7ca4b9e7-aae5-4bea-ae8e-42e28ea65f4a` |
| 12 | `POST /v1/auth/token` | 401 | 8 | `qa-373fa361-3146-480c-af71-07a771c27963` |
| 13 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-600fa44f-43a5-478c-801a-e50fe460d065` |
| 14 | `POST /v1/auth/token` | 401 | 13 | `qa-3e4ff963-cd60-4d82-ad51-4b951f84dd8b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f3190aad-37bb-464a-a146-c6f32bcd7c0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3190aad-37bb-464a-a146-c6f32bcd7c0e
Content-Type: application/json

--- request body ---
{"handle":"qa-734570763bd5","displayName":"QA 734570763bd5","password":"****","region":"eu"}

--- response: 201 in 353 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3190aad-37bb-464a-a146-c6f32bcd7c0e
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
Location: /v1/accounts/qa-734570763bd5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0ab6e94d-81fb-4e67-8fd2-93557eff3ab0","handle":"qa-734570763bd5","displayName":"QA 734570763bd5","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.073913511Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1d12d77c-11e4-4e20-bc7c-f06594fa1a73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d12d77c-11e4-4e20-bc7c-f06594fa1a73
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd2011c049e","displayName":"QA 9fd2011c049e","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d12d77c-11e4-4e20-bc7c-f06594fa1a73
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
Location: /v1/accounts/qa-9fd2011c049e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_853cc33c-5fe3-4806-9eb6-5afba4e79ea9","handle":"qa-9fd2011c049e","displayName":"QA 9fd2011c049e","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.365729093Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-24ff12cd-c406-4597-b013-8a61074ebdb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24ff12cd-c406-4597-b013-8a61074ebdb6
Content-Type: application/json

--- request body ---
{"handle":"qa-734570763bd5","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-24ff12cd-c406-4597-b013-8a61074ebdb6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0ab6e94d-81fb-4e67-8fd2-93557eff3ab0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9aa013d8-77e8-4e4b-a466-76a6072d81f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aa013d8-77e8-4e4b-a466-76a6072d81f3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9fd2011c049e","subject":"Contract check","message":"Hello"}

--- response: 201 in 45 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aa013d8-77e8-4e4b-a466-76a6072d81f3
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
Location: /v1/conversations/cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f","subject":"Contract check","status":"open","region":"eu","participants":["qa-734570763bd5","qa-9fd2011c049e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:18.494920170Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-56170fa2-5658-4fb2-9784-f22f2f6d8ac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56170fa2-5658-4fb2-9784-f22f2f6d8ac2
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-56170fa2-5658-4fb2-9784-f22f2f6d8ac2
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

{"items":[{"id":"cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f","subject":"Contract check","status":"open","region":"eu","participants":["qa-734570763bd5","qa-9fd2011c049e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:18.494920170Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f
correlation: qa-0830e458-9fd3-429f-a3dc-58ee978c6cd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0830e458-9fd3-429f-a3dc-58ee978c6cd3
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0830e458-9fd3-429f-a3dc-58ee978c6cd3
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

{"id":"cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f","subject":"Contract check","status":"open","region":"eu","participants":["qa-734570763bd5","qa-9fd2011c049e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:18.494920170Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f/messages
correlation: qa-c9757ce8-c7ff-4225-88b4-bc32b679e62c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9757ce8-c7ff-4225-88b4-bc32b679e62c
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9757ce8-c7ff-4225-88b4-bc32b679e62c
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

{"id":"msg_63d6fd42-482f-45ef-b138-ede717eddca7","conversationId":"cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f","sender":"qa-734570763bd5","body":"Second","createdAt":"2026-12-09T15:03:18.660889365Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f/messages
correlation: qa-138b8360-1916-4c81-9437-59a5a5d98051

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-138b8360-1916-4c81-9437-59a5a5d98051
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-138b8360-1916-4c81-9437-59a5a5d98051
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

{"items":[{"id":"msg_42975aef-9a75-46c6-a08d-84d250466e1e","conversationId":"cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f","sender":"qa-734570763bd5","body":"Hello","createdAt":"2026-12-09T15:03:18.495218516Z"},{"id":"msg_63d6fd42-482f-45ef-b138-ede717eddca7","conversationId":"cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f","sender":"qa-734570763bd5","body":"Second","createdAt":"2026-12-09T15:03:18.660889365Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-436b2d97-3f5c-41e2-908e-706bb9286fe7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-436b2d97-3f5c-41e2-908e-706bb9286fe7
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd2011c049e","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-436b2d97-3f5c-41e2-908e-706bb9286fe7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_853cc33c-5fe3-4806-9eb6-5afba4e79ea9"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f/read
correlation: qa-3ba8ce0f-d4aa-428c-b0fb-eb30f758b191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ba8ce0f-d4aa-428c-b0fb-eb30f758b191
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ba8ce0f-d4aa-428c-b0fb-eb30f758b191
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

{"conversationId":"cnv_a05db8b9-5487-4c69-84b0-b2355e186b1f","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ca4b9e7-aae5-4bea-ae8e-42e28ea65f4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ca4b9e7-aae5-4bea-ae8e-42e28ea65f4a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ca4b9e7-aae5-4bea-ae8e-42e28ea65f4a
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
correlation: qa-373fa361-3146-480c-af71-07a771c27963

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-373fa361-3146-480c-af71-07a771c27963
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd2011c049e","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-373fa361-3146-480c-af71-07a771c27963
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-373fa361-3146-480c-af71-07a771c27963"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-600fa44f-43a5-478c-801a-e50fe460d065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-600fa44f-43a5-478c-801a-e50fe460d065
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-600fa44f-43a5-478c-801a-e50fe460d065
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
correlation: qa-3e4ff963-cd60-4d82-ad51-4b951f84dd8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e4ff963-cd60-4d82-ad51-4b951f84dd8b
Content-Type: application/json

--- request body ---
{"handle":"qa-734570763bd5","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e4ff963-cd60-4d82-ad51-4b951f84dd8b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3e4ff963-cd60-4d82-ad51-4b951f84dd8b"}
```
