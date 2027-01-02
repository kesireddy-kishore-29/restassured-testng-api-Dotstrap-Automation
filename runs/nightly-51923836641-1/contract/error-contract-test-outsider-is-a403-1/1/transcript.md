# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 501 | `qa-039d6b9b-3460-4cc0-ac48-32bb87c58aca` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-463b40b4-7897-40b1-8fdd-5d23c02ff7d3` |
| 3 | `POST /v1/accounts` | 201 | 44 | `qa-5b052d5e-c206-46a2-bcd4-8369692cf7a6` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-1526b4eb-8d53-4d73-9a79-927c26bafc3b` |
| 5 | `POST /v1/conversations` | 201 | 64 | `qa-be42955f-96d2-4ec9-b9ab-11fbc126f6f9` |
| 6 | `POST /v1/auth/token` | 200 | 56 | `qa-2194fa10-3c2c-4fdc-adfa-d362c8e0ce15` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-12e931f5-3ee9-4a17-b6d9-3cf800e5d778` |
| 8 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-9af435ba-06f3-4d25-aaa2-15b52f79f842` |
| 9 | `POST /v1/auth/token` | 401 | 25 | `qa-bee248df-0ea8-495e-bbb1-8166f650d48c` |
| 10 | `POST /v1/auth/token` | 200 | 58 | `qa-7ba39e93-00a2-4186-87ad-08d9ae9556cd` |
| 11 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e83372c2-b01d-400a-8b9a-e56de6460f39` |
| 12 | `POST /v1/auth/token` | 401 | 24 | `qa-cc2df7d8-3ca3-48fe-97bf-7e054561f4d4` |
| 13 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-4c2fe5f8-fe25-4ee7-847a-4bbdd8670ed4` |
| 14 | `POST /v1/auth/token` | 401 | 10 | `qa-796facc5-be6d-48f3-948c-771d02f79d8e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-039d6b9b-3460-4cc0-ac48-32bb87c58aca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039d6b9b-3460-4cc0-ac48-32bb87c58aca
Content-Type: application/json

--- request body ---
{"handle":"qa-f2b81a679e6c","displayName":"QA f2b81a679e6c","password":"****","region":"eu"}

--- response: 201 in 501 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-039d6b9b-3460-4cc0-ac48-32bb87c58aca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-f2b81a679e6c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14388a71-1747-421e-ae1f-b81e750953ae","handle":"qa-f2b81a679e6c","displayName":"QA f2b81a679e6c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.706816563Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-463b40b4-7897-40b1-8fdd-5d23c02ff7d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-463b40b4-7897-40b1-8fdd-5d23c02ff7d3
Content-Type: application/json

--- request body ---
{"handle":"qa-cb5b53f0da60","displayName":"QA cb5b53f0da60","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-463b40b4-7897-40b1-8fdd-5d23c02ff7d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-cb5b53f0da60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b678ed4d-ebd3-4de3-8be0-32e3fc5dcb8b","handle":"qa-cb5b53f0da60","displayName":"QA cb5b53f0da60","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.235891532Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-5b052d5e-c206-46a2-bcd4-8369692cf7a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b052d5e-c206-46a2-bcd4-8369692cf7a6
Content-Type: application/json

--- request body ---
{"handle":"qa-c5a15c75a2fd","displayName":"QA c5a15c75a2fd","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b052d5e-c206-46a2-bcd4-8369692cf7a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-c5a15c75a2fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_45d027c6-7da5-4485-aff2-d9cee0a58e4d","handle":"qa-c5a15c75a2fd","displayName":"QA c5a15c75a2fd","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.322250595Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-1526b4eb-8d53-4d73-9a79-927c26bafc3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1526b4eb-8d53-4d73-9a79-927c26bafc3b
Content-Type: application/json

--- request body ---
{"handle":"qa-f2b81a679e6c","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1526b4eb-8d53-4d73-9a79-927c26bafc3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14388a71-1747-421e-ae1f-b81e750953ae"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-be42955f-96d2-4ec9-b9ab-11fbc126f6f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be42955f-96d2-4ec9-b9ab-11fbc126f6f9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cb5b53f0da60","subject":"Error contract","message":"Hi"}

--- response: 201 in 64 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-be42955f-96d2-4ec9-b9ab-11fbc126f6f9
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
Location: /v1/conversations/cnv_eedb3144-d471-4277-a0e7-5136342ae483
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_eedb3144-d471-4277-a0e7-5136342ae483","subject":"Error contract","status":"open","region":"eu","participants":["qa-f2b81a679e6c","qa-cb5b53f0da60"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.471046833Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2194fa10-3c2c-4fdc-adfa-d362c8e0ce15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2194fa10-3c2c-4fdc-adfa-d362c8e0ce15
Content-Type: application/json

--- request body ---
{"handle":"qa-c5a15c75a2fd","password":"****"}

--- response: 200 in 56 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-2194fa10-3c2c-4fdc-adfa-d362c8e0ce15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_45d027c6-7da5-4485-aff2-d9cee0a58e4d"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_eedb3144-d471-4277-a0e7-5136342ae483/messages
correlation: qa-12e931f5-3ee9-4a17-b6d9-3cf800e5d778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12e931f5-3ee9-4a17-b6d9-3cf800e5d778
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12e931f5-3ee9-4a17-b6d9-3cf800e5d778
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_eedb3144-d471-4277-a0e7-5136342ae483/messages","correlationId":"qa-12e931f5-3ee9-4a17-b6d9-3cf800e5d778"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9af435ba-06f3-4d25-aaa2-15b52f79f842

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9af435ba-06f3-4d25-aaa2-15b52f79f842
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9af435ba-06f3-4d25-aaa2-15b52f79f842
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
correlation: qa-bee248df-0ea8-495e-bbb1-8166f650d48c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee248df-0ea8-495e-bbb1-8166f650d48c
Content-Type: application/json

--- request body ---
{"handle":"qa-c5a15c75a2fd","password":"****"}

--- response: 401 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bee248df-0ea8-495e-bbb1-8166f650d48c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bee248df-0ea8-495e-bbb1-8166f650d48c"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7ba39e93-00a2-4186-87ad-08d9ae9556cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ba39e93-00a2-4186-87ad-08d9ae9556cd
Content-Type: application/json

--- request body ---
{"handle":"qa-cb5b53f0da60","password":"****"}

--- response: 200 in 58 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ba39e93-00a2-4186-87ad-08d9ae9556cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b678ed4d-ebd3-4de3-8be0-32e3fc5dcb8b"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e83372c2-b01d-400a-8b9a-e56de6460f39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e83372c2-b01d-400a-8b9a-e56de6460f39
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e83372c2-b01d-400a-8b9a-e56de6460f39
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-cc2df7d8-3ca3-48fe-97bf-7e054561f4d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc2df7d8-3ca3-48fe-97bf-7e054561f4d4
Content-Type: application/json

--- request body ---
{"handle":"qa-cb5b53f0da60","password":"****"}

--- response: 401 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc2df7d8-3ca3-48fe-97bf-7e054561f4d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc2df7d8-3ca3-48fe-97bf-7e054561f4d4"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c2fe5f8-fe25-4ee7-847a-4bbdd8670ed4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c2fe5f8-fe25-4ee7-847a-4bbdd8670ed4
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c2fe5f8-fe25-4ee7-847a-4bbdd8670ed4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-796facc5-be6d-48f3-948c-771d02f79d8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-796facc5-be6d-48f3-948c-771d02f79d8e
Content-Type: application/json

--- request body ---
{"handle":"qa-f2b81a679e6c","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-796facc5-be6d-48f3-948c-771d02f79d8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-796facc5-be6d-48f3-948c-771d02f79d8e"}
```
