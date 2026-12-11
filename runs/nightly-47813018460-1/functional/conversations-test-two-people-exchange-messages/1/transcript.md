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
| 1 | `POST /v1/accounts` | 201 | 386 | `qa-cda4965c-24d0-4e6f-a2ac-b99f8cec50ff` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-3f6975ef-4178-49d6-925a-c7481d40075f` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-bbf7e7f7-cae1-428b-a3ea-61224c05a793` |
| 4 | `POST /v1/conversations` | 201 | 69 | `qa-e4b231d3-b3b2-4bf8-910a-1cedf8d5c49b` |
| 5 | `POST /v1/auth/token` | 200 | 22 | `qa-44fa4063-8810-4694-b394-77043fd3a945` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 40 | `qa-d967e572-2c5c-4960-a982-3e9e09f408e9` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 27 | `qa-94eba571-c3ca-4f79-8488-06ecfbed1304` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-be3a4d90-cea1-4334-a2e9-d2cbc0786cbf` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-777b80bc-9e23-402e-9bad-14a33c34e414` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-edbc6aad-07ed-49ea-8a83-f06e977faf90` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-f664b40f-fd1d-477d-aeec-91a4febf94e8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cda4965c-24d0-4e6f-a2ac-b99f8cec50ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cda4965c-24d0-4e6f-a2ac-b99f8cec50ff
Content-Type: application/json

--- request body ---
{"handle":"qa-0942e78cf215","displayName":"QA 0942e78cf215","password":"****","region":"eu"}

--- response: 201 in 386 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-cda4965c-24d0-4e6f-a2ac-b99f8cec50ff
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
Location: /v1/accounts/qa-0942e78cf215
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bcbc5c3d-0297-4d1b-bc53-4eae2c4f9bb7","handle":"qa-0942e78cf215","displayName":"QA 0942e78cf215","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.603138594Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3f6975ef-4178-49d6-925a-c7481d40075f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f6975ef-4178-49d6-925a-c7481d40075f
Content-Type: application/json

--- request body ---
{"handle":"qa-8efa7c4e7f84","displayName":"QA 8efa7c4e7f84","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f6975ef-4178-49d6-925a-c7481d40075f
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
Location: /v1/accounts/qa-8efa7c4e7f84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f92f170d-2169-4510-ba67-05698f8842ff","handle":"qa-8efa7c4e7f84","displayName":"QA 8efa7c4e7f84","region":"eu","role":"user","createdAt":"2026-12-07T11:44:46.069139777Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bbf7e7f7-cae1-428b-a3ea-61224c05a793

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbf7e7f7-cae1-428b-a3ea-61224c05a793
Content-Type: application/json

--- request body ---
{"handle":"qa-0942e78cf215","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbf7e7f7-cae1-428b-a3ea-61224c05a793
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bcbc5c3d-0297-4d1b-bc53-4eae2c4f9bb7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e4b231d3-b3b2-4bf8-910a-1cedf8d5c49b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4b231d3-b3b2-4bf8-910a-1cedf8d5c49b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8efa7c4e7f84","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 69 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4b231d3-b3b2-4bf8-910a-1cedf8d5c49b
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
Location: /v1/conversations/cnv_32837427-3bfe-41b7-84fb-195880b7278a
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_32837427-3bfe-41b7-84fb-195880b7278a","subject":"Lunch?","status":"open","region":"eu","participants":["qa-0942e78cf215","qa-8efa7c4e7f84"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:46.241616424Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-44fa4063-8810-4694-b394-77043fd3a945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44fa4063-8810-4694-b394-77043fd3a945
Content-Type: application/json

--- request body ---
{"handle":"qa-8efa7c4e7f84","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-44fa4063-8810-4694-b394-77043fd3a945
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f92f170d-2169-4510-ba67-05698f8842ff"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_32837427-3bfe-41b7-84fb-195880b7278a/messages
correlation: qa-d967e572-2c5c-4960-a982-3e9e09f408e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d967e572-2c5c-4960-a982-3e9e09f408e9
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-d967e572-2c5c-4960-a982-3e9e09f408e9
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

{"id":"msg_2456d21c-3c70-4093-892f-a2be3097961a","conversationId":"cnv_32837427-3bfe-41b7-84fb-195880b7278a","sender":"qa-8efa7c4e7f84","body":"Friday works","createdAt":"2026-12-07T11:44:46.410564895Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_32837427-3bfe-41b7-84fb-195880b7278a/messages
correlation: qa-94eba571-c3ca-4f79-8488-06ecfbed1304

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94eba571-c3ca-4f79-8488-06ecfbed1304
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-94eba571-c3ca-4f79-8488-06ecfbed1304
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

{"items":[{"id":"msg_ed741bf8-225c-42a0-8f1a-dbbf0432b636","conversationId":"cnv_32837427-3bfe-41b7-84fb-195880b7278a","sender":"qa-0942e78cf215","body":"Free on Friday?","createdAt":"2026-12-07T11:44:46.241859231Z"},{"id":"msg_2456d21c-3c70-4093-892f-a2be3097961a","conversationId":"cnv_32837427-3bfe-41b7-84fb-195880b7278a","sender":"qa-8efa7c4e7f84","body":"Friday works","createdAt":"2026-12-07T11:44:46.410564895Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be3a4d90-cea1-4334-a2e9-d2cbc0786cbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be3a4d90-cea1-4334-a2e9-d2cbc0786cbf
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be3a4d90-cea1-4334-a2e9-d2cbc0786cbf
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
correlation: qa-777b80bc-9e23-402e-9bad-14a33c34e414

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-777b80bc-9e23-402e-9bad-14a33c34e414
Content-Type: application/json

--- request body ---
{"handle":"qa-8efa7c4e7f84","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-777b80bc-9e23-402e-9bad-14a33c34e414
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-777b80bc-9e23-402e-9bad-14a33c34e414"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-edbc6aad-07ed-49ea-8a83-f06e977faf90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edbc6aad-07ed-49ea-8a83-f06e977faf90
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-edbc6aad-07ed-49ea-8a83-f06e977faf90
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
correlation: qa-f664b40f-fd1d-477d-aeec-91a4febf94e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f664b40f-fd1d-477d-aeec-91a4febf94e8
Content-Type: application/json

--- request body ---
{"handle":"qa-0942e78cf215","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f664b40f-fd1d-477d-aeec-91a4febf94e8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f664b40f-fd1d-477d-aeec-91a4febf94e8"}
```
