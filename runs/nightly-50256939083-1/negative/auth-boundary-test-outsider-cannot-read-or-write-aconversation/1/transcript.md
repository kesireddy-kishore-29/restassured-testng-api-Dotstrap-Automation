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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-7a68ce34-fd51-4846-bb59-50afcd82bceb` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-92fb0b90-1129-4a17-95d2-12f51f6e888c` |
| 3 | `POST /v1/accounts` | 201 | 22 | `qa-db440e00-cda6-4330-b77e-31a93c0ded1c` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-7d5dbb98-f996-4fc7-a0b7-bed86991354d` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-4ea8dbe3-951b-4221-8123-ece1753f92ed` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-031baead-3ca9-47a8-94ae-2e13eb40d233` |
| 7 | `GET /v1/conversations/{id}` | 403 | 9 | `qa-1c2f9448-fd76-4927-bb96-3896a8d5805e` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 8 | `qa-bb7f957f-54e2-44cf-ab8c-d4d9f92f161a` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-aa7ab664-abb6-4718-844c-91612b9e3a52` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-49798a10-9e14-44ea-9c00-58f7f2cd8311` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-a9cd010b-e9bc-4555-9f9e-b51e42241d04` |
| 12 | `POST /v1/auth/token` | 200 | 8 | `qa-640f099e-1d95-4e07-8bd5-146f7b1393c7` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-522d322a-64a9-4e3e-bb85-fd4cf6f9e573` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-a2d6dc99-3c32-40f7-af2d-cf154379afad` |
| 15 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b3622f33-3805-4b4d-8b93-75a2f9235aa4` |
| 16 | `POST /v1/auth/token` | 401 | 9 | `qa-17eb95ab-6b14-4887-ae97-5c8c4ac0b26e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7a68ce34-fd51-4846-bb59-50afcd82bceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a68ce34-fd51-4846-bb59-50afcd82bceb
Content-Type: application/json

--- request body ---
{"handle":"qa-c90b702b3e3f","displayName":"QA c90b702b3e3f","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a68ce34-fd51-4846-bb59-50afcd82bceb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Location: /v1/accounts/qa-c90b702b3e3f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0a74dbba-53b4-424b-9eb4-57206195ff7a","handle":"qa-c90b702b3e3f","displayName":"QA c90b702b3e3f","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.575023071Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-92fb0b90-1129-4a17-95d2-12f51f6e888c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92fb0b90-1129-4a17-95d2-12f51f6e888c
Content-Type: application/json

--- request body ---
{"handle":"qa-7c424c09870e","displayName":"QA 7c424c09870e","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-92fb0b90-1129-4a17-95d2-12f51f6e888c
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
Location: /v1/accounts/qa-7c424c09870e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_41b3eede-3a7b-444e-bea9-6fa4d16c8dc0","handle":"qa-7c424c09870e","displayName":"QA 7c424c09870e","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.628933110Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-db440e00-cda6-4330-b77e-31a93c0ded1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db440e00-cda6-4330-b77e-31a93c0ded1c
Content-Type: application/json

--- request body ---
{"handle":"qa-ef42a428cd11","displayName":"QA ef42a428cd11","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-db440e00-cda6-4330-b77e-31a93c0ded1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-ef42a428cd11
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d78bf5d8-562f-400d-b9d7-7a1ffc91242d","handle":"qa-ef42a428cd11","displayName":"QA ef42a428cd11","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.679806011Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-7d5dbb98-f996-4fc7-a0b7-bed86991354d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d5dbb98-f996-4fc7-a0b7-bed86991354d
Content-Type: application/json

--- request body ---
{"handle":"qa-c90b702b3e3f","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d5dbb98-f996-4fc7-a0b7-bed86991354d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a74dbba-53b4-424b-9eb4-57206195ff7a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4ea8dbe3-951b-4221-8123-ece1753f92ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ea8dbe3-951b-4221-8123-ece1753f92ed
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7c424c09870e","subject":"Private","message":"Just us"}

--- response: 201 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ea8dbe3-951b-4221-8123-ece1753f92ed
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
Location: /v1/conversations/cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62","subject":"Private","status":"open","region":"eu","participants":["qa-c90b702b3e3f","qa-7c424c09870e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:00.744720444Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-031baead-3ca9-47a8-94ae-2e13eb40d233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-031baead-3ca9-47a8-94ae-2e13eb40d233
Content-Type: application/json

--- request body ---
{"handle":"qa-ef42a428cd11","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-031baead-3ca9-47a8-94ae-2e13eb40d233
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d78bf5d8-562f-400d-b9d7-7a1ffc91242d"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62
correlation: qa-1c2f9448-fd76-4927-bb96-3896a8d5805e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c2f9448-fd76-4927-bb96-3896a8d5805e
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c2f9448-fd76-4927-bb96-3896a8d5805e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62","correlationId":"qa-1c2f9448-fd76-4927-bb96-3896a8d5805e"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62/messages
correlation: qa-bb7f957f-54e2-44cf-ab8c-d4d9f92f161a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb7f957f-54e2-44cf-ab8c-d4d9f92f161a
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb7f957f-54e2-44cf-ab8c-d4d9f92f161a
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62/messages","correlationId":"qa-bb7f957f-54e2-44cf-ab8c-d4d9f92f161a"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62/messages
correlation: qa-aa7ab664-abb6-4718-844c-91612b9e3a52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa7ab664-abb6-4718-844c-91612b9e3a52
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa7ab664-abb6-4718-844c-91612b9e3a52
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_8fa55320-8290-4b2c-97b7-0edfec9f9a62/messages","correlationId":"qa-aa7ab664-abb6-4718-844c-91612b9e3a52"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-49798a10-9e14-44ea-9c00-58f7f2cd8311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49798a10-9e14-44ea-9c00-58f7f2cd8311
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-49798a10-9e14-44ea-9c00-58f7f2cd8311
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
correlation: qa-a9cd010b-e9bc-4555-9f9e-b51e42241d04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9cd010b-e9bc-4555-9f9e-b51e42241d04
Content-Type: application/json

--- request body ---
{"handle":"qa-ef42a428cd11","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9cd010b-e9bc-4555-9f9e-b51e42241d04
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a9cd010b-e9bc-4555-9f9e-b51e42241d04"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-640f099e-1d95-4e07-8bd5-146f7b1393c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-640f099e-1d95-4e07-8bd5-146f7b1393c7
Content-Type: application/json

--- request body ---
{"handle":"qa-7c424c09870e","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-640f099e-1d95-4e07-8bd5-146f7b1393c7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_41b3eede-3a7b-444e-bea9-6fa4d16c8dc0"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-522d322a-64a9-4e3e-bb85-fd4cf6f9e573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-522d322a-64a9-4e3e-bb85-fd4cf6f9e573
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-522d322a-64a9-4e3e-bb85-fd4cf6f9e573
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
correlation: qa-a2d6dc99-3c32-40f7-af2d-cf154379afad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2d6dc99-3c32-40f7-af2d-cf154379afad
Content-Type: application/json

--- request body ---
{"handle":"qa-7c424c09870e","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2d6dc99-3c32-40f7-af2d-cf154379afad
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2d6dc99-3c32-40f7-af2d-cf154379afad"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3622f33-3805-4b4d-8b93-75a2f9235aa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3622f33-3805-4b4d-8b93-75a2f9235aa4
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3622f33-3805-4b4d-8b93-75a2f9235aa4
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
correlation: qa-17eb95ab-6b14-4887-ae97-5c8c4ac0b26e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17eb95ab-6b14-4887-ae97-5c8c4ac0b26e
Content-Type: application/json

--- request body ---
{"handle":"qa-c90b702b3e3f","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17eb95ab-6b14-4887-ae97-5c8c4ac0b26e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17eb95ab-6b14-4887-ae97-5c8c4ac0b26e"}
```
