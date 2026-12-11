# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-bb7d7ebf-0b3d-40dc-9d33-6157453d6c7e` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-b5de61a4-cef2-47fc-aea0-aaab8203bcd6` |
| 3 | `POST /v1/auth/token` | 200 | 57 | `qa-f01b7fa7-bc40-4843-b25f-291a7adfbc2b` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-1a86f07e-0b24-400c-8ae5-e78f333b2b3f` |
| 5 | `PATCH /v1/accounts/me` | 400 | 21 | `qa-5eeb6250-0623-4293-8d83-e9a1ab263ce3` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-1fa099a5-2cfd-4f04-9856-a94e0d25ba55` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d27c2a17-f8d6-4ac8-b287-3e1f89d71f52` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-6c24427d-8f94-458b-9c82-061469a89c06` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-aa9e38bf-e051-4331-a725-17c3b4792cdf` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-7164662a-9c69-49ef-8dde-b269b3a07221` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bb7d7ebf-0b3d-40dc-9d33-6157453d6c7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb7d7ebf-0b3d-40dc-9d33-6157453d6c7e
Content-Type: application/json

--- request body ---
{"handle":"qa-ff1156e3114e","displayName":"QA ff1156e3114e","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb7d7ebf-0b3d-40dc-9d33-6157453d6c7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 7
Location: /v1/accounts/qa-ff1156e3114e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a018789f-6ba7-45c1-9448-d21176431a8c","handle":"qa-ff1156e3114e","displayName":"QA ff1156e3114e","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.583321879Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b5de61a4-cef2-47fc-aea0-aaab8203bcd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5de61a4-cef2-47fc-aea0-aaab8203bcd6
Content-Type: application/json

--- request body ---
{"handle":"qa-87ea331b220a","displayName":"QA 87ea331b220a","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5de61a4-cef2-47fc-aea0-aaab8203bcd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 7
Location: /v1/accounts/qa-87ea331b220a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0689645f-0d68-44c8-83f3-1053276a27a2","handle":"qa-87ea331b220a","displayName":"QA 87ea331b220a","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.676324755Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f01b7fa7-bc40-4843-b25f-291a7adfbc2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f01b7fa7-bc40-4843-b25f-291a7adfbc2b
Content-Type: application/json

--- request body ---
{"handle":"qa-ff1156e3114e","password":"****"}

--- response: 200 in 57 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-f01b7fa7-bc40-4843-b25f-291a7adfbc2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a018789f-6ba7-45c1-9448-d21176431a8c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1a86f07e-0b24-400c-8ae5-e78f333b2b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a86f07e-0b24-400c-8ae5-e78f333b2b3f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-87ea331b220a","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a86f07e-0b24-400c-8ae5-e78f333b2b3f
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
Location: /v1/conversations/cnv_275cc1db-b3b9-44fd-a8b1-fc2267e85b53
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_275cc1db-b3b9-44fd-a8b1-fc2267e85b53","subject":"Error contract","status":"open","region":"eu","participants":["qa-ff1156e3114e","qa-87ea331b220a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.826311331Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-5eeb6250-0623-4293-8d83-e9a1ab263ce3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eeb6250-0623-4293-8d83-e9a1ab263ce3
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5eeb6250-0623-4293-8d83-e9a1ab263ce3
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-5eeb6250-0623-4293-8d83-e9a1ab263ce3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1fa099a5-2cfd-4f04-9856-a94e0d25ba55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fa099a5-2cfd-4f04-9856-a94e0d25ba55
Content-Type: application/json

--- request body ---
{"handle":"qa-87ea331b220a","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fa099a5-2cfd-4f04-9856-a94e0d25ba55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0689645f-0d68-44c8-83f3-1053276a27a2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d27c2a17-f8d6-4ac8-b287-3e1f89d71f52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d27c2a17-f8d6-4ac8-b287-3e1f89d71f52
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d27c2a17-f8d6-4ac8-b287-3e1f89d71f52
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-6c24427d-8f94-458b-9c82-061469a89c06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c24427d-8f94-458b-9c82-061469a89c06
Content-Type: application/json

--- request body ---
{"handle":"qa-87ea331b220a","password":"****"}

--- response: 401 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c24427d-8f94-458b-9c82-061469a89c06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c24427d-8f94-458b-9c82-061469a89c06"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa9e38bf-e051-4331-a725-17c3b4792cdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa9e38bf-e051-4331-a725-17c3b4792cdf
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa9e38bf-e051-4331-a725-17c3b4792cdf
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7164662a-9c69-49ef-8dde-b269b3a07221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7164662a-9c69-49ef-8dde-b269b3a07221
Content-Type: application/json

--- request body ---
{"handle":"qa-ff1156e3114e","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7164662a-9c69-49ef-8dde-b269b3a07221
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7164662a-9c69-49ef-8dde-b269b3a07221"}
```
