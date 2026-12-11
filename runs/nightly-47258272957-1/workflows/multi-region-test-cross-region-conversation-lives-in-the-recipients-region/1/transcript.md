# Transcript: A cross-region conversation is stored in the recipient's region, for both sides

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#crossRegionConversationLivesInTheRecipientsRegion` |
| Features | FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 354 | `qa-e59d309f-6838-45f2-8c28-d7c03d2ddbcd` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-1ae9a11f-51e6-4b3e-a7a7-784ce954b7b7` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-688d9254-5ac4-428d-b620-84eb3188f763` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-7c697334-561b-4990-9feb-d7cea56d26f7` |
| 5 | `GET /v1/conversations/{id}` | 200 | 36 | `qa-7fc49147-22c3-45bf-922b-0917d37bc746` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-8e6fa432-c0ee-422f-8303-a469a40a7970` |
| 7 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-626a5037-9d34-4719-b97a-dbec23da2b4a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a18e0f44-1761-4831-9a61-ad229edc5349` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-646da3b5-dc5f-4d96-a6a4-18794621dd22` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-413fedd7-59a7-46ab-93ff-a0e90f1dd54f` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-a7078bff-da81-4a0e-a380-00793c81bb7e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e59d309f-6838-45f2-8c28-d7c03d2ddbcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e59d309f-6838-45f2-8c28-d7c03d2ddbcd
Content-Type: application/json

--- request body ---
{"handle":"qa-00b2214cb1dc","displayName":"QA 00b2214cb1dc","password":"****","region":"in"}

--- response: 201 in 354 ms ---
Date: Fri, 04 Dec 2026 03:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e59d309f-6838-45f2-8c28-d7c03d2ddbcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-00b2214cb1dc
X-Served-Region: in
Content-Length: 181

{"id":"acc_c389a469-851d-4278-9281-08fd06104f0b","handle":"qa-00b2214cb1dc","displayName":"QA 00b2214cb1dc","region":"in","role":"user","createdAt":"2026-12-04T03:19:43.017240881Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1ae9a11f-51e6-4b3e-a7a7-784ce954b7b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ae9a11f-51e6-4b3e-a7a7-784ce954b7b7
Content-Type: application/json

--- request body ---
{"handle":"qa-38ba2c100529","displayName":"QA 38ba2c100529","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ae9a11f-51e6-4b3e-a7a7-784ce954b7b7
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
Location: /v1/accounts/qa-38ba2c100529
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7875c5d2-b877-421e-a5bd-e36659ba4f46","handle":"qa-38ba2c100529","displayName":"QA 38ba2c100529","region":"eu","role":"user","createdAt":"2026-12-04T03:19:43.390997808Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-688d9254-5ac4-428d-b620-84eb3188f763

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-688d9254-5ac4-428d-b620-84eb3188f763
Content-Type: application/json

--- request body ---
{"handle":"qa-00b2214cb1dc","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-688d9254-5ac4-428d-b620-84eb3188f763
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c389a469-851d-4278-9281-08fd06104f0b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7c697334-561b-4990-9feb-d7cea56d26f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c697334-561b-4990-9feb-d7cea56d26f7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-38ba2c100529","subject":"Across regions","message":"Namaste"}

--- response: 201 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c697334-561b-4990-9feb-d7cea56d26f7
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
X-Served-Region: in
Location: /v1/conversations/cnv_1f080c96-4f3d-41c4-b132-f966cb8cac53
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1f080c96-4f3d-41c4-b132-f966cb8cac53","subject":"Across regions","status":"open","region":"eu","participants":["qa-00b2214cb1dc","qa-38ba2c100529"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:43.486480536Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_1f080c96-4f3d-41c4-b132-f966cb8cac53
correlation: qa-7fc49147-22c3-45bf-922b-0917d37bc746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fc49147-22c3-45bf-922b-0917d37bc746
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fc49147-22c3-45bf-922b-0917d37bc746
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
X-Served-Region: in
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1f080c96-4f3d-41c4-b132-f966cb8cac53","subject":"Across regions","status":"open","region":"eu","participants":["qa-00b2214cb1dc","qa-38ba2c100529"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:43.486480536Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8e6fa432-c0ee-422f-8303-a469a40a7970

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e6fa432-c0ee-422f-8303-a469a40a7970
Content-Type: application/json

--- request body ---
{"handle":"qa-38ba2c100529","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e6fa432-c0ee-422f-8303-a469a40a7970
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7875c5d2-b877-421e-a5bd-e36659ba4f46"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_1f080c96-4f3d-41c4-b132-f966cb8cac53
correlation: qa-626a5037-9d34-4719-b97a-dbec23da2b4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-626a5037-9d34-4719-b97a-dbec23da2b4a
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-626a5037-9d34-4719-b97a-dbec23da2b4a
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
Content-Length: 237

{"id":"cnv_1f080c96-4f3d-41c4-b132-f966cb8cac53","subject":"Across regions","status":"open","region":"eu","participants":["qa-00b2214cb1dc","qa-38ba2c100529"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-04T03:19:43.486480536Z"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a18e0f44-1761-4831-9a61-ad229edc5349

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a18e0f44-1761-4831-9a61-ad229edc5349
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a18e0f44-1761-4831-9a61-ad229edc5349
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
correlation: qa-646da3b5-dc5f-4d96-a6a4-18794621dd22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-646da3b5-dc5f-4d96-a6a4-18794621dd22
Content-Type: application/json

--- request body ---
{"handle":"qa-38ba2c100529","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-646da3b5-dc5f-4d96-a6a4-18794621dd22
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-646da3b5-dc5f-4d96-a6a4-18794621dd22"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-413fedd7-59a7-46ab-93ff-a0e90f1dd54f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-413fedd7-59a7-46ab-93ff-a0e90f1dd54f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-413fedd7-59a7-46ab-93ff-a0e90f1dd54f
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
X-Served-Region: in
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-a7078bff-da81-4a0e-a380-00793c81bb7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7078bff-da81-4a0e-a380-00793c81bb7e
Content-Type: application/json

--- request body ---
{"handle":"qa-00b2214cb1dc","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7078bff-da81-4a0e-a380-00793c81bb7e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7078bff-da81-4a0e-a380-00793c81bb7e"}
```
