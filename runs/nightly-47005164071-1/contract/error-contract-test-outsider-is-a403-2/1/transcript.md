# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-2f118242-2c5d-47c9-a527-147be1f66def` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-d36d6e3d-bd84-4c9d-a759-596a7ecc7062` |
| 3 | `POST /v1/accounts` | 201 | 27 | `qa-0039c53e-89cd-48e4-a848-c20e24935c3f` |
| 4 | `POST /v1/auth/token` | 200 | 29 | `qa-6541edc3-4039-4074-8d81-4b384732d438` |
| 5 | `POST /v1/conversations` | 201 | 10 | `qa-21927a7b-5d66-43c6-8f1e-3a9f5e956747` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-e9b3a1a3-94db-4a3e-9423-2c00cc507a49` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 26 | `qa-a9f7a511-ddda-4e2a-8dae-b178a5891414` |
| 8 | `DELETE /v1/accounts/me` | 204 | 77 | `qa-62a70a94-f6a1-464f-85ac-11b7ef7fe6f2` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-fddc223e-1901-42d8-87d7-873388653049` |
| 10 | `POST /v1/auth/token` | 200 | 47 | `qa-2a2c13a9-773a-42d2-9628-1500af2707d5` |
| 11 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-2538b4d6-313c-4c25-ace3-59e804aed51b` |
| 12 | `POST /v1/auth/token` | 401 | 7 | `qa-e01c7764-e4c7-4b6e-8b6e-e1dfcbaf82d1` |
| 13 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-8406e9d8-17cf-493d-86b9-cbb482eb2238` |
| 14 | `POST /v1/auth/token` | 401 | 21 | `qa-ff56ed9a-e23e-4787-86e7-18fa628527ba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2f118242-2c5d-47c9-a527-147be1f66def

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f118242-2c5d-47c9-a527-147be1f66def
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac29e35c005","displayName":"QA 3ac29e35c005","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f118242-2c5d-47c9-a527-147be1f66def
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
Location: /v1/accounts/qa-3ac29e35c005
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e04e3b5-03cc-41ad-aed7-3eaed9fb8494","handle":"qa-3ac29e35c005","displayName":"QA 3ac29e35c005","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.022095456Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d36d6e3d-bd84-4c9d-a759-596a7ecc7062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d36d6e3d-bd84-4c9d-a759-596a7ecc7062
Content-Type: application/json

--- request body ---
{"handle":"qa-cb64ba698ddf","displayName":"QA cb64ba698ddf","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-d36d6e3d-bd84-4c9d-a759-596a7ecc7062
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 10
Location: /v1/accounts/qa-cb64ba698ddf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96614fc1-c454-4e9a-be9b-3328500834e8","handle":"qa-cb64ba698ddf","displayName":"QA cb64ba698ddf","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.042906580Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-0039c53e-89cd-48e4-a848-c20e24935c3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0039c53e-89cd-48e4-a848-c20e24935c3f
Content-Type: application/json

--- request body ---
{"handle":"qa-51355dcc1f4b","displayName":"QA 51355dcc1f4b","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-0039c53e-89cd-48e4-a848-c20e24935c3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 10
Location: /v1/accounts/qa-51355dcc1f4b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95a6bb02-f9e8-4401-8417-094d3d90a78d","handle":"qa-51355dcc1f4b","displayName":"QA 51355dcc1f4b","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.069953004Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6541edc3-4039-4074-8d81-4b384732d438

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6541edc3-4039-4074-8d81-4b384732d438
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac29e35c005","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6541edc3-4039-4074-8d81-4b384732d438
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e04e3b5-03cc-41ad-aed7-3eaed9fb8494"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-21927a7b-5d66-43c6-8f1e-3a9f5e956747

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21927a7b-5d66-43c6-8f1e-3a9f5e956747
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cb64ba698ddf","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-21927a7b-5d66-43c6-8f1e-3a9f5e956747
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
Location: /v1/conversations/cnv_1c981f98-e5c1-453f-a0fb-b00326fe05d6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1c981f98-e5c1-453f-a0fb-b00326fe05d6","subject":"Error contract","status":"open","region":"eu","participants":["qa-3ac29e35c005","qa-cb64ba698ddf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.150208557Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e9b3a1a3-94db-4a3e-9423-2c00cc507a49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9b3a1a3-94db-4a3e-9423-2c00cc507a49
Content-Type: application/json

--- request body ---
{"handle":"qa-51355dcc1f4b","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9b3a1a3-94db-4a3e-9423-2c00cc507a49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95a6bb02-f9e8-4401-8417-094d3d90a78d"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_1c981f98-e5c1-453f-a0fb-b00326fe05d6/messages
correlation: qa-a9f7a511-ddda-4e2a-8dae-b178a5891414

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9f7a511-ddda-4e2a-8dae-b178a5891414
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9f7a511-ddda-4e2a-8dae-b178a5891414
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_1c981f98-e5c1-453f-a0fb-b00326fe05d6/messages","correlationId":"qa-a9f7a511-ddda-4e2a-8dae-b178a5891414"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-62a70a94-f6a1-464f-85ac-11b7ef7fe6f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62a70a94-f6a1-464f-85ac-11b7ef7fe6f2
Content-Type: application/json

--- response: 204 in 77 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-62a70a94-f6a1-464f-85ac-11b7ef7fe6f2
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
correlation: qa-fddc223e-1901-42d8-87d7-873388653049

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fddc223e-1901-42d8-87d7-873388653049
Content-Type: application/json

--- request body ---
{"handle":"qa-51355dcc1f4b","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fddc223e-1901-42d8-87d7-873388653049
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fddc223e-1901-42d8-87d7-873388653049"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2a2c13a9-773a-42d2-9628-1500af2707d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a2c13a9-773a-42d2-9628-1500af2707d5
Content-Type: application/json

--- request body ---
{"handle":"qa-cb64ba698ddf","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a2c13a9-773a-42d2-9628-1500af2707d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96614fc1-c454-4e9a-be9b-3328500834e8"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2538b4d6-313c-4c25-ace3-59e804aed51b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2538b4d6-313c-4c25-ace3-59e804aed51b
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2538b4d6-313c-4c25-ace3-59e804aed51b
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
correlation: qa-e01c7764-e4c7-4b6e-8b6e-e1dfcbaf82d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e01c7764-e4c7-4b6e-8b6e-e1dfcbaf82d1
Content-Type: application/json

--- request body ---
{"handle":"qa-cb64ba698ddf","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e01c7764-e4c7-4b6e-8b6e-e1dfcbaf82d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e01c7764-e4c7-4b6e-8b6e-e1dfcbaf82d1"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8406e9d8-17cf-493d-86b9-cbb482eb2238

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8406e9d8-17cf-493d-86b9-cbb482eb2238
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8406e9d8-17cf-493d-86b9-cbb482eb2238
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-ff56ed9a-e23e-4787-86e7-18fa628527ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff56ed9a-e23e-4787-86e7-18fa628527ba
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac29e35c005","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff56ed9a-e23e-4787-86e7-18fa628527ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff56ed9a-e23e-4787-86e7-18fa628527ba"}
```
