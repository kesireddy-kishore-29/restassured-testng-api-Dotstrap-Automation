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
| 1 | `POST /v1/accounts` | 201 | 297 | `qa-0ccea355-92cf-411f-b55b-9e57b5196eca` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-f07af4a0-e34f-494f-b388-a6c72cb2f644` |
| 3 | `POST /v1/accounts` | 201 | 29 | `qa-0120e4bd-8779-4699-8653-c1ca20db91ed` |
| 4 | `POST /v1/auth/token` | 200 | 27 | `qa-04033bbe-f095-4d1f-8e97-6ac8c358ef31` |
| 5 | `POST /v1/conversations` | 201 | 27 | `qa-6ad56d7a-5927-4b4d-9089-45709081dfce` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-3a5c2edf-85e2-41f6-908e-fe9400cde26e` |
| 7 | `GET /v1/conversations/{id}` | 403 | 17 | `qa-50b894d1-6e92-4497-97b9-1af6da021589` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 18 | `qa-6a681991-e1fb-4de2-884c-e8236b56748d` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 16 | `qa-eb90ea19-bdc5-462f-8eee-6e35ba29cb54` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-1873c536-71a0-4933-bd99-9469c932f724` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-46a27f3a-8fc2-460f-9d93-761d06899c5d` |
| 12 | `POST /v1/auth/token` | 200 | 21 | `qa-46f6a815-866a-4f9e-9b91-a94532059921` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d86c1c9c-1c09-4694-82b8-854cd3da47fb` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-66b7e97b-e413-45a3-bbdc-dc4a63a85448` |
| 15 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-882bc4ba-1472-4efb-88b7-883168105d41` |
| 16 | `POST /v1/auth/token` | 401 | 12 | `qa-790eee29-0393-4fe9-8198-dccf4bdeed5c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0ccea355-92cf-411f-b55b-9e57b5196eca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ccea355-92cf-411f-b55b-9e57b5196eca
Content-Type: application/json

--- request body ---
{"handle":"qa-3d861f867efd","displayName":"QA 3d861f867efd","password":"****","region":"eu"}

--- response: 201 in 297 ms ---
Date: Mon, 07 Dec 2026 11:44:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ccea355-92cf-411f-b55b-9e57b5196eca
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
Location: /v1/accounts/qa-3d861f867efd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_887b356b-01a9-4812-a1a3-edbc3f6eeb88","handle":"qa-3d861f867efd","displayName":"QA 3d861f867efd","region":"eu","role":"user","createdAt":"2026-12-07T11:44:42.546340483Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f07af4a0-e34f-494f-b388-a6c72cb2f644

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f07af4a0-e34f-494f-b388-a6c72cb2f644
Content-Type: application/json

--- request body ---
{"handle":"qa-ad9803485b15","displayName":"QA ad9803485b15","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f07af4a0-e34f-494f-b388-a6c72cb2f644
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-ad9803485b15
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3d8c791-4311-4345-ab9a-4d51e8689755","handle":"qa-ad9803485b15","displayName":"QA ad9803485b15","region":"eu","role":"user","createdAt":"2026-12-07T11:44:42.901176372Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-0120e4bd-8779-4699-8653-c1ca20db91ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0120e4bd-8779-4699-8653-c1ca20db91ed
Content-Type: application/json

--- request body ---
{"handle":"qa-d876ba6c300a","displayName":"QA d876ba6c300a","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-0120e4bd-8779-4699-8653-c1ca20db91ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-d876ba6c300a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6191ea2b-0a93-4a6e-89de-00776ab31df9","handle":"qa-d876ba6c300a","displayName":"QA d876ba6c300a","region":"eu","role":"user","createdAt":"2026-12-07T11:44:42.964716573Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-04033bbe-f095-4d1f-8e97-6ac8c358ef31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04033bbe-f095-4d1f-8e97-6ac8c358ef31
Content-Type: application/json

--- request body ---
{"handle":"qa-3d861f867efd","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-04033bbe-f095-4d1f-8e97-6ac8c358ef31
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_887b356b-01a9-4812-a1a3-edbc3f6eeb88"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-6ad56d7a-5927-4b4d-9089-45709081dfce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ad56d7a-5927-4b4d-9089-45709081dfce
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ad9803485b15","subject":"Private","message":"Just us"}

--- response: 201 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ad56d7a-5927-4b4d-9089-45709081dfce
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
Location: /v1/conversations/cnv_7626521d-f6be-4cd5-9d37-c8432e122394
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_7626521d-f6be-4cd5-9d37-c8432e122394","subject":"Private","status":"open","region":"eu","participants":["qa-3d861f867efd","qa-ad9803485b15"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:43.077816200Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3a5c2edf-85e2-41f6-908e-fe9400cde26e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a5c2edf-85e2-41f6-908e-fe9400cde26e
Content-Type: application/json

--- request body ---
{"handle":"qa-d876ba6c300a","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a5c2edf-85e2-41f6-908e-fe9400cde26e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6191ea2b-0a93-4a6e-89de-00776ab31df9"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_7626521d-f6be-4cd5-9d37-c8432e122394
correlation: qa-50b894d1-6e92-4497-97b9-1af6da021589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b894d1-6e92-4497-97b9-1af6da021589
Content-Type: application/json

--- response: 403 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50b894d1-6e92-4497-97b9-1af6da021589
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_7626521d-f6be-4cd5-9d37-c8432e122394","correlationId":"qa-50b894d1-6e92-4497-97b9-1af6da021589"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_7626521d-f6be-4cd5-9d37-c8432e122394/messages
correlation: qa-6a681991-e1fb-4de2-884c-e8236b56748d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a681991-e1fb-4de2-884c-e8236b56748d
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a681991-e1fb-4de2-884c-e8236b56748d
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_7626521d-f6be-4cd5-9d37-c8432e122394/messages","correlationId":"qa-6a681991-e1fb-4de2-884c-e8236b56748d"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_7626521d-f6be-4cd5-9d37-c8432e122394/messages
correlation: qa-eb90ea19-bdc5-462f-8eee-6e35ba29cb54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb90ea19-bdc5-462f-8eee-6e35ba29cb54
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb90ea19-bdc5-462f-8eee-6e35ba29cb54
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_7626521d-f6be-4cd5-9d37-c8432e122394/messages","correlationId":"qa-eb90ea19-bdc5-462f-8eee-6e35ba29cb54"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1873c536-71a0-4933-bd99-9469c932f724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1873c536-71a0-4933-bd99-9469c932f724
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1873c536-71a0-4933-bd99-9469c932f724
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
correlation: qa-46a27f3a-8fc2-460f-9d93-761d06899c5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46a27f3a-8fc2-460f-9d93-761d06899c5d
Content-Type: application/json

--- request body ---
{"handle":"qa-d876ba6c300a","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46a27f3a-8fc2-460f-9d93-761d06899c5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-46a27f3a-8fc2-460f-9d93-761d06899c5d"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-46f6a815-866a-4f9e-9b91-a94532059921

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46f6a815-866a-4f9e-9b91-a94532059921
Content-Type: application/json

--- request body ---
{"handle":"qa-ad9803485b15","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-46f6a815-866a-4f9e-9b91-a94532059921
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3d8c791-4311-4345-ab9a-4d51e8689755"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d86c1c9c-1c09-4694-82b8-854cd3da47fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d86c1c9c-1c09-4694-82b8-854cd3da47fb
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d86c1c9c-1c09-4694-82b8-854cd3da47fb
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
correlation: qa-66b7e97b-e413-45a3-bbdc-dc4a63a85448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66b7e97b-e413-45a3-bbdc-dc4a63a85448
Content-Type: application/json

--- request body ---
{"handle":"qa-ad9803485b15","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66b7e97b-e413-45a3-bbdc-dc4a63a85448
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-66b7e97b-e413-45a3-bbdc-dc4a63a85448"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-882bc4ba-1472-4efb-88b7-883168105d41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-882bc4ba-1472-4efb-88b7-883168105d41
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-882bc4ba-1472-4efb-88b7-883168105d41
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
correlation: qa-790eee29-0393-4fe9-8198-dccf4bdeed5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-790eee29-0393-4fe9-8198-dccf4bdeed5c
Content-Type: application/json

--- request body ---
{"handle":"qa-3d861f867efd","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-790eee29-0393-4fe9-8198-dccf4bdeed5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-790eee29-0393-4fe9-8198-dccf4bdeed5c"}
```
