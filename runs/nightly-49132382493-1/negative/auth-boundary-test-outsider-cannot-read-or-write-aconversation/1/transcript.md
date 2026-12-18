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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-2a11c7b2-e068-4097-83a9-9437cf59401e` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-a6500345-2411-4b23-bb07-44a04769ef50` |
| 3 | `POST /v1/accounts` | 201 | 23 | `qa-87a00618-28cf-44f3-b7c9-53e9666635b7` |
| 4 | `POST /v1/auth/token` | 200 | 19 | `qa-3ccd2fc1-85f7-4937-980b-e2d6b80d97ce` |
| 5 | `POST /v1/conversations` | 201 | 24 | `qa-2dbfe3fc-a466-4764-92f4-51547b31911f` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-7fe096fa-50e4-487e-a245-d92c276038ec` |
| 7 | `GET /v1/conversations/{id}` | 403 | 19 | `qa-6df245fb-9e05-407e-8deb-fdc6cc08148c` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 32 | `qa-cdab2a47-9839-47bb-b000-f731a4d78ed6` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 10 | `qa-ba695ec1-1108-41a4-ad2e-04bd0451d1f1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-954c5475-13d4-4b3b-85d4-106de68f8973` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-4d6d9abd-baac-48ee-a4db-d470635b1da5` |
| 12 | `POST /v1/auth/token` | 200 | 7 | `qa-c5733ebc-154a-41ea-ad11-b8465f375477` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-9909b1e5-218d-4f41-ac3c-02188af1c4f1` |
| 14 | `POST /v1/auth/token` | 401 | 4 | `qa-c13613bf-34e8-4e28-b7a1-4d7dc04c5da2` |
| 15 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-a68e9e7c-aba4-46d5-b080-6a5ae7bbdb47` |
| 16 | `POST /v1/auth/token` | 401 | 4 | `qa-3ebb8bdd-858f-4eaf-ba4d-d75952447067` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2a11c7b2-e068-4097-83a9-9437cf59401e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a11c7b2-e068-4097-83a9-9437cf59401e
Content-Type: application/json

--- request body ---
{"handle":"qa-c6e9e257e707","displayName":"QA c6e9e257e707","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a11c7b2-e068-4097-83a9-9437cf59401e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-c6e9e257e707
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d3af0d8-b075-4615-8f03-5e3d8b45660d","handle":"qa-c6e9e257e707","displayName":"QA c6e9e257e707","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.058192346Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a6500345-2411-4b23-bb07-44a04769ef50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6500345-2411-4b23-bb07-44a04769ef50
Content-Type: application/json

--- request body ---
{"handle":"qa-beb7dace28d7","displayName":"QA beb7dace28d7","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6500345-2411-4b23-bb07-44a04769ef50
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
Location: /v1/accounts/qa-beb7dace28d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18d2d988-d19c-454e-9cf7-c984159897dc","handle":"qa-beb7dace28d7","displayName":"QA beb7dace28d7","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.095671508Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-87a00618-28cf-44f3-b7c9-53e9666635b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a00618-28cf-44f3-b7c9-53e9666635b7
Content-Type: application/json

--- request body ---
{"handle":"qa-e79f37b36478","displayName":"QA e79f37b36478","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-87a00618-28cf-44f3-b7c9-53e9666635b7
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
Location: /v1/accounts/qa-e79f37b36478
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96a7e055-4272-4777-b69b-b8acc4d743ec","handle":"qa-e79f37b36478","displayName":"QA e79f37b36478","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.129274650Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-3ccd2fc1-85f7-4937-980b-e2d6b80d97ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ccd2fc1-85f7-4937-980b-e2d6b80d97ce
Content-Type: application/json

--- request body ---
{"handle":"qa-c6e9e257e707","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ccd2fc1-85f7-4937-980b-e2d6b80d97ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d3af0d8-b075-4615-8f03-5e3d8b45660d"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-2dbfe3fc-a466-4764-92f4-51547b31911f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dbfe3fc-a466-4764-92f4-51547b31911f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-beb7dace28d7","subject":"Private","message":"Just us"}

--- response: 201 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dbfe3fc-a466-4764-92f4-51547b31911f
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
Location: /v1/conversations/cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3","subject":"Private","status":"open","region":"eu","participants":["qa-c6e9e257e707","qa-beb7dace28d7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:34.217258456Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7fe096fa-50e4-487e-a245-d92c276038ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fe096fa-50e4-487e-a245-d92c276038ec
Content-Type: application/json

--- request body ---
{"handle":"qa-e79f37b36478","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fe096fa-50e4-487e-a245-d92c276038ec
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96a7e055-4272-4777-b69b-b8acc4d743ec"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3
correlation: qa-6df245fb-9e05-407e-8deb-fdc6cc08148c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6df245fb-9e05-407e-8deb-fdc6cc08148c
Content-Type: application/json

--- response: 403 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6df245fb-9e05-407e-8deb-fdc6cc08148c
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3","correlationId":"qa-6df245fb-9e05-407e-8deb-fdc6cc08148c"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3/messages
correlation: qa-cdab2a47-9839-47bb-b000-f731a4d78ed6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdab2a47-9839-47bb-b000-f731a4d78ed6
Content-Type: application/json

--- response: 403 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdab2a47-9839-47bb-b000-f731a4d78ed6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3/messages","correlationId":"qa-cdab2a47-9839-47bb-b000-f731a4d78ed6"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3/messages
correlation: qa-ba695ec1-1108-41a4-ad2e-04bd0451d1f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba695ec1-1108-41a4-ad2e-04bd0451d1f1
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba695ec1-1108-41a4-ad2e-04bd0451d1f1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1c4fe93e-3cfb-4cea-8a7b-b8f8e83781b3/messages","correlationId":"qa-ba695ec1-1108-41a4-ad2e-04bd0451d1f1"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-954c5475-13d4-4b3b-85d4-106de68f8973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-954c5475-13d4-4b3b-85d4-106de68f8973
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-954c5475-13d4-4b3b-85d4-106de68f8973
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
correlation: qa-4d6d9abd-baac-48ee-a4db-d470635b1da5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d6d9abd-baac-48ee-a4db-d470635b1da5
Content-Type: application/json

--- request body ---
{"handle":"qa-e79f37b36478","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d6d9abd-baac-48ee-a4db-d470635b1da5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d6d9abd-baac-48ee-a4db-d470635b1da5"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-c5733ebc-154a-41ea-ad11-b8465f375477

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5733ebc-154a-41ea-ad11-b8465f375477
Content-Type: application/json

--- request body ---
{"handle":"qa-beb7dace28d7","password":"****"}

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5733ebc-154a-41ea-ad11-b8465f375477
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18d2d988-d19c-454e-9cf7-c984159897dc"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9909b1e5-218d-4f41-ac3c-02188af1c4f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9909b1e5-218d-4f41-ac3c-02188af1c4f1
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9909b1e5-218d-4f41-ac3c-02188af1c4f1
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
correlation: qa-c13613bf-34e8-4e28-b7a1-4d7dc04c5da2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13613bf-34e8-4e28-b7a1-4d7dc04c5da2
Content-Type: application/json

--- request body ---
{"handle":"qa-beb7dace28d7","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c13613bf-34e8-4e28-b7a1-4d7dc04c5da2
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c13613bf-34e8-4e28-b7a1-4d7dc04c5da2"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a68e9e7c-aba4-46d5-b080-6a5ae7bbdb47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68e9e7c-aba4-46d5-b080-6a5ae7bbdb47
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a68e9e7c-aba4-46d5-b080-6a5ae7bbdb47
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
correlation: qa-3ebb8bdd-858f-4eaf-ba4d-d75952447067

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ebb8bdd-858f-4eaf-ba4d-d75952447067
Content-Type: application/json

--- request body ---
{"handle":"qa-c6e9e257e707","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ebb8bdd-858f-4eaf-ba4d-d75952447067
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ebb8bdd-858f-4eaf-ba4d-d75952447067"}
```
