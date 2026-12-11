# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 348 | `qa-03127ec6-2f50-4066-923d-ec5bea67770f` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-ecc5376b-a695-4c5f-a67e-b484fbff2c63` |
| 3 | `POST /v1/accounts` | 201 | 33 | `qa-309827e3-25eb-4113-8a17-25fe2bdd89fd` |
| 4 | `POST /v1/auth/token` | 200 | 20 | `qa-454e9138-bb76-4b13-a40b-80d2bcb5ec90` |
| 5 | `POST /v1/conversations` | 201 | 15 | `qa-4cadc964-2fa0-4c76-b532-dce7f9147502` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-0719b4d9-d81f-4f63-9658-714e72bc97b6` |
| 7 | `GET /v1/conversations` | 200 | 17 | `qa-40595e7f-586f-415b-a313-fc391f5eb47f` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 20 | `qa-4a2e2eff-9b2e-4f4c-bd59-d640d3c9fc1f` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 23 | `qa-707df7a1-9f7b-4054-bd2d-c249a4ef4c63` |
| 10 | `GET /v1/conversations/{id}` | 200 | 24 | `qa-13e78de3-efcf-4d82-8a79-c8251fb6c2e3` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 23 | `qa-17396e8e-9e43-42f7-afe4-4b463fd65d7f` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-e78da4f1-fb16-4bad-8c9a-75ea8aec8a59` |
| 13 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-131fddcd-cb2d-4caf-91cb-511abe3bb140` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-e630d033-fff6-4128-a205-0c1f81e4b3b0` |
| 15 | `GET /v1/credits/balance` | 200 | 16 | `qa-67bf62a6-3165-41fa-a555-68ed602180c2` |
| 16 | `GET /v1/credits/balance` | 200 | 19 | `qa-e2792fcf-bcd1-440b-94a0-b1a6b7e22ec4` |
| 17 | `POST /v1/auth/token` | 200 | 15 | `qa-814dc8f4-b573-429d-bb72-bdba83db3ac9` |
| 18 | `GET /v1/conversations/{id}` | 403 | 6 | `qa-ebc6ba5e-c29e-4336-86b1-5c1eb9feb48e` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 10 | `qa-378dca8d-59bc-4c32-b9f4-9c930f6605e5` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 10 | `qa-27ee85b5-8307-468b-aa85-d96aa31def96` |
| 21 | `GET /v1/conversations` | 200 | 5 | `qa-8581e97e-320c-475d-a170-8d18880337e9` |
| 22 | `GET /v1/credits/balance` | 200 | 5 | `qa-0c496c05-e8f1-4b60-8cd0-c76a62e79e54` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-6800a708-60ba-4db7-bae5-49503e36ba4c` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-a28acd2c-770b-4a01-9141-40246ab2619d` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-c7a32fc8-f9aa-4514-a42a-c9a23e4c9b34` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-f8332d89-db00-42c0-8d89-32b24a22a31b` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-4bea817a-256d-4c49-a1fe-88ec18d7ce85` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-60369735-cdb8-41cf-83c1-1ea583c35ebc` |
| 29 | `POST /v1/auth/token` | 401 | 9 | `qa-7d5ef9de-6111-4885-a00f-be88e4d918c7` |
| 30 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b6cc7c9a-92d7-44b8-88d2-b633f44f2c54` |
| 31 | `POST /v1/auth/token` | 401 | 8 | `qa-eda19f6e-2f32-4c66-b200-846eccb557b1` |
| 32 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-6a6e2a2b-63a9-47f3-8f7d-32430f7f46d5` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-67400503-6a78-495c-91e2-3d69d55214d2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-03127ec6-2f50-4066-923d-ec5bea67770f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03127ec6-2f50-4066-923d-ec5bea67770f
Content-Type: application/json

--- request body ---
{"handle":"qa-5ac869d00412","displayName":"QA 5ac869d00412","password":"****","region":"eu"}

--- response: 201 in 348 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-03127ec6-2f50-4066-923d-ec5bea67770f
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
Location: /v1/accounts/qa-5ac869d00412
X-Served-Region: eu
Content-Length: 181

{"id":"acc_357ee336-2e14-401e-8145-76772457e2f4","handle":"qa-5ac869d00412","displayName":"QA 5ac869d00412","region":"eu","role":"user","createdAt":"2026-12-01T19:31:32.569960925Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ecc5376b-a695-4c5f-a67e-b484fbff2c63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc5376b-a695-4c5f-a67e-b484fbff2c63
Content-Type: application/json

--- request body ---
{"handle":"qa-89a995a15d71","displayName":"QA 89a995a15d71","password":"****","region":"us"}

--- response: 201 in 60 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecc5376b-a695-4c5f-a67e-b484fbff2c63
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
Location: /v1/accounts/qa-89a995a15d71
X-Served-Region: us
Content-Length: 181

{"id":"acc_867edf17-996d-44db-afb6-a244ad649a94","handle":"qa-89a995a15d71","displayName":"QA 89a995a15d71","region":"us","role":"user","createdAt":"2026-12-01T19:31:32.976416910Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-309827e3-25eb-4113-8a17-25fe2bdd89fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-309827e3-25eb-4113-8a17-25fe2bdd89fd
Content-Type: application/json

--- request body ---
{"handle":"qa-d1f357f5ecb5","displayName":"QA d1f357f5ecb5","password":"****","region":"in"}

--- response: 201 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-309827e3-25eb-4113-8a17-25fe2bdd89fd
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
Location: /v1/accounts/qa-d1f357f5ecb5
X-Served-Region: in
Content-Length: 181

{"id":"acc_4aec1628-244c-4620-8e70-b32287792f8e","handle":"qa-d1f357f5ecb5","displayName":"QA d1f357f5ecb5","region":"in","role":"user","createdAt":"2026-12-01T19:31:33.044341026Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-454e9138-bb76-4b13-a40b-80d2bcb5ec90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-454e9138-bb76-4b13-a40b-80d2bcb5ec90
Content-Type: application/json

--- request body ---
{"handle":"qa-5ac869d00412","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-454e9138-bb76-4b13-a40b-80d2bcb5ec90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_357ee336-2e14-401e-8145-76772457e2f4"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4cadc964-2fa0-4c76-b532-dce7f9147502

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cadc964-2fa0-4c76-b532-dce7f9147502
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-89a995a15d71","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cadc964-2fa0-4c76-b532-dce7f9147502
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
Location: /v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287
X-Data-Region: us
Content-Length: 238

{"id":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5ac869d00412","qa-89a995a15d71"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:33.157559944Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0719b4d9-d81f-4f63-9658-714e72bc97b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0719b4d9-d81f-4f63-9658-714e72bc97b6
Content-Type: application/json

--- request body ---
{"handle":"qa-89a995a15d71","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-0719b4d9-d81f-4f63-9658-714e72bc97b6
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_867edf17-996d-44db-afb6-a244ad649a94"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-40595e7f-586f-415b-a313-fc391f5eb47f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40595e7f-586f-415b-a313-fc391f5eb47f
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-40595e7f-586f-415b-a313-fc391f5eb47f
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
X-Served-Region: us
Content-Length: 260

{"items":[{"id":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5ac869d00412","qa-89a995a15d71"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-01T19:31:33.157559944Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-4a2e2eff-9b2e-4f4c-bd59-d640d3c9fc1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a2e2eff-9b2e-4f4c-bd59-d640d3c9fc1f
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a2e2eff-9b2e-4f4c-bd59-d640d3c9fc1f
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
X-Served-Region: us
Content-Length: 234

{"items":[{"id":"msg_aa7bb14e-2276-4b03-8bfe-8cf0211a7944","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-5ac869d00412","body":"Hi Ben, got a minute?","createdAt":"2026-12-01T19:31:33.157569669Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/read
correlation: qa-707df7a1-9f7b-4054-bd2d-c249a4ef4c63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-707df7a1-9f7b-4054-bd2d-c249a4ef4c63
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-707df7a1-9f7b-4054-bd2d-c249a4ef4c63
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
X-Served-Region: us
Content-Length: 77

{"conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287
correlation: qa-13e78de3-efcf-4d82-8a79-c8251fb6c2e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13e78de3-efcf-4d82-8a79-c8251fb6c2e3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-13e78de3-efcf-4d82-8a79-c8251fb6c2e3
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5ac869d00412","qa-89a995a15d71"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:33.157559944Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-17396e8e-9e43-42f7-afe4-4b463fd65d7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17396e8e-9e43-42f7-afe4-4b463fd65d7f
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-17396e8e-9e43-42f7-afe4-4b463fd65d7f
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
X-Served-Region: us
Content-Length: 206

{"id":"msg_4d47bab3-4f0a-4a8a-aa90-c076b5957aab","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-89a995a15d71","body":"Sure, now works","createdAt":"2026-12-01T19:31:33.678140067Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-e78da4f1-fb16-4bad-8c9a-75ea8aec8a59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e78da4f1-fb16-4bad-8c9a-75ea8aec8a59
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e78da4f1-fb16-4bad-8c9a-75ea8aec8a59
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
X-Served-Region: us
Content-Length: 202

{"id":"msg_ffd922ee-bb2a-4aeb-9bb3-6d870d472171","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-89a995a15d71","body":"Calling you","createdAt":"2026-12-01T19:31:33.706019163Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287
correlation: qa-131fddcd-cb2d-4caf-91cb-511abe3bb140

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-131fddcd-cb2d-4caf-91cb-511abe3bb140
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-131fddcd-cb2d-4caf-91cb-511abe3bb140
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5ac869d00412","qa-89a995a15d71"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-01T19:31:33.157559944Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-e630d033-fff6-4128-a205-0c1f81e4b3b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e630d033-fff6-4128-a205-0c1f81e4b3b0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e630d033-fff6-4128-a205-0c1f81e4b3b0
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
Content-Length: 644

{"items":[{"id":"msg_aa7bb14e-2276-4b03-8bfe-8cf0211a7944","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-5ac869d00412","body":"Hi Ben, got a minute?","createdAt":"2026-12-01T19:31:33.157569669Z"},{"id":"msg_4d47bab3-4f0a-4a8a-aa90-c076b5957aab","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-89a995a15d71","body":"Sure, now works","createdAt":"2026-12-01T19:31:33.678140067Z"},{"id":"msg_ffd922ee-bb2a-4aeb-9bb3-6d870d472171","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-89a995a15d71","body":"Calling you","createdAt":"2026-12-01T19:31:33.706019163Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-67bf62a6-3165-41fa-a555-68ed602180c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67bf62a6-3165-41fa-a555-68ed602180c2
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-67bf62a6-3165-41fa-a555-68ed602180c2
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
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_357ee336-2e14-401e-8145-76772457e2f4"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-e2792fcf-bcd1-440b-94a0-b1a6b7e22ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2792fcf-bcd1-440b-94a0-b1a6b7e22ec4
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2792fcf-bcd1-440b-94a0-b1a6b7e22ec4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_867edf17-996d-44db-afb6-a244ad649a94"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-814dc8f4-b573-429d-bb72-bdba83db3ac9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-814dc8f4-b573-429d-bb72-bdba83db3ac9
Content-Type: application/json

--- request body ---
{"handle":"qa-d1f357f5ecb5","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-814dc8f4-b573-429d-bb72-bdba83db3ac9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4aec1628-244c-4620-8e70-b32287792f8e"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287
correlation: qa-ebc6ba5e-c29e-4336-86b1-5c1eb9feb48e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebc6ba5e-c29e-4336-86b1-5c1eb9feb48e
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ebc6ba5e-c29e-4336-86b1-5c1eb9feb48e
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","correlationId":"qa-ebc6ba5e-c29e-4336-86b1-5c1eb9feb48e"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-378dca8d-59bc-4c32-b9f4-9c930f6605e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-378dca8d-59bc-4c32-b9f4-9c930f6605e5
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-378dca8d-59bc-4c32-b9f4-9c930f6605e5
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages","correlationId":"qa-378dca8d-59bc-4c32-b9f4-9c930f6605e5"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-27ee85b5-8307-468b-aa85-d96aa31def96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27ee85b5-8307-468b-aa85-d96aa31def96
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27ee85b5-8307-468b-aa85-d96aa31def96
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages","correlationId":"qa-27ee85b5-8307-468b-aa85-d96aa31def96"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-8581e97e-320c-475d-a170-8d18880337e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8581e97e-320c-475d-a170-8d18880337e9
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-8581e97e-320c-475d-a170-8d18880337e9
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
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-0c496c05-e8f1-4b60-8cd0-c76a62e79e54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c496c05-e8f1-4b60-8cd0-c76a62e79e54
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c496c05-e8f1-4b60-8cd0-c76a62e79e54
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_4aec1628-244c-4620-8e70-b32287792f8e"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/close
correlation: qa-6800a708-60ba-4db7-bae5-49503e36ba4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6800a708-60ba-4db7-bae5-49503e36ba4c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-6800a708-60ba-4db7-bae5-49503e36ba4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-5ac869d00412","qa-89a995a15d71"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-01T19:31:33.157559944Z","closedAt":"2026-12-01T19:31:34.169883626Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/close
correlation: qa-a28acd2c-770b-4a01-9141-40246ab2619d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a28acd2c-770b-4a01-9141-40246ab2619d
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-a28acd2c-770b-4a01-9141-40246ab2619d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-5ac869d00412","qa-89a995a15d71"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-01T19:31:33.157559944Z","closedAt":"2026-12-01T19:31:34.169883626Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-c7a32fc8-f9aa-4514-a42a-c9a23e4c9b34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7a32fc8-f9aa-4514-a42a-c9a23e4c9b34
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7a32fc8-f9aa-4514-a42a-c9a23e4c9b34
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_aa7bb14e-2276-4b03-8bfe-8cf0211a7944","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-5ac869d00412","body":"Hi Ben, got a minute?","createdAt":"2026-12-01T19:31:33.157569669Z"},{"id":"msg_4d47bab3-4f0a-4a8a-aa90-c076b5957aab","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-89a995a15d71","body":"Sure, now works","createdAt":"2026-12-01T19:31:33.678140067Z"},{"id":"msg_ffd922ee-bb2a-4aeb-9bb3-6d870d472171","conversationId":"cnv_75873670-4d9d-4409-a6c6-0f42d80fe287","sender":"qa-89a995a15d71","body":"Calling you","createdAt":"2026-12-01T19:31:33.706019163Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages
correlation: qa-f8332d89-db00-42c0-8d89-32b24a22a31b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8332d89-db00-42c0-8d89-32b24a22a31b
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8332d89-db00-42c0-8d89-32b24a22a31b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_75873670-4d9d-4409-a6c6-0f42d80fe287/messages","correlationId":"qa-f8332d89-db00-42c0-8d89-32b24a22a31b"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-4bea817a-256d-4c49-a1fe-88ec18d7ce85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bea817a-256d-4c49-a1fe-88ec18d7ce85
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bea817a-256d-4c49-a1fe-88ec18d7ce85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_867edf17-996d-44db-afb6-a244ad649a94"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-60369735-cdb8-41cf-83c1-1ea583c35ebc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60369735-cdb8-41cf-83c1-1ea583c35ebc
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-60369735-cdb8-41cf-83c1-1ea583c35ebc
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
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-7d5ef9de-6111-4885-a00f-be88e4d918c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d5ef9de-6111-4885-a00f-be88e4d918c7
Content-Type: application/json

--- request body ---
{"handle":"qa-d1f357f5ecb5","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d5ef9de-6111-4885-a00f-be88e4d918c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d5ef9de-6111-4885-a00f-be88e4d918c7"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b6cc7c9a-92d7-44b8-88d2-b633f44f2c54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6cc7c9a-92d7-44b8-88d2-b633f44f2c54
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b6cc7c9a-92d7-44b8-88d2-b633f44f2c54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-eda19f6e-2f32-4c66-b200-846eccb557b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda19f6e-2f32-4c66-b200-846eccb557b1
Content-Type: application/json

--- request body ---
{"handle":"qa-89a995a15d71","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eda19f6e-2f32-4c66-b200-846eccb557b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eda19f6e-2f32-4c66-b200-846eccb557b1"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a6e2a2b-63a9-47f3-8f7d-32430f7f46d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a6e2a2b-63a9-47f3-8f7d-32430f7f46d5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a6e2a2b-63a9-47f3-8f7d-32430f7f46d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 9
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-67400503-6a78-495c-91e2-3d69d55214d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67400503-6a78-495c-91e2-3d69d55214d2
Content-Type: application/json

--- request body ---
{"handle":"qa-5ac869d00412","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-67400503-6a78-495c-91e2-3d69d55214d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-67400503-6a78-495c-91e2-3d69d55214d2"}
```
