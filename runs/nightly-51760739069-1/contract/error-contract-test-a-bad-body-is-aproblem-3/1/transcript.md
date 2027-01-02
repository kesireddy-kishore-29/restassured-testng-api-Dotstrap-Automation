# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 582 | `qa-b5089eb1-91a6-4ed1-b08c-026448632af1` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-4580bc42-bfa3-4697-b5d6-71f06d50ccdd` |
| 3 | `POST /v1/auth/token` | 200 | 114 | `qa-fdeaa9f6-c531-485b-b2e8-42ed85b1f26d` |
| 4 | `POST /v1/conversations` | 201 | 81 | `qa-7b6475c1-5545-4424-ba41-71331eabfb7f` |
| 5 | `POST /v1/accounts` | 400 | 37 | `qa-9281725f-36f7-4537-8abb-cbe8b7fbb6ff` |
| 6 | `POST /v1/auth/token` | 200 | 60 | `qa-fa2738aa-d76e-4333-8d52-204776688e53` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-8ea18291-d5ea-4578-bfe9-6c04f6486e5c` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-ce60cd0e-b29a-4601-868a-bb613fc60952` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-9af2ade1-43ec-4a67-afe2-f6d1450c31e7` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-2fe3771f-73ef-4f11-bc1d-591ed004b14e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5089eb1-91a6-4ed1-b08c-026448632af1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5089eb1-91a6-4ed1-b08c-026448632af1
Content-Type: application/json

--- request body ---
{"handle":"qa-4c1453455efe","displayName":"QA 4c1453455efe","password":"****","region":"eu"}

--- response: 201 in 582 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5089eb1-91a6-4ed1-b08c-026448632af1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-4c1453455efe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_616a5b83-7550-4f85-bbda-bbfa37907e42","handle":"qa-4c1453455efe","displayName":"QA 4c1453455efe","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.607805012Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4580bc42-bfa3-4697-b5d6-71f06d50ccdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4580bc42-bfa3-4697-b5d6-71f06d50ccdd
Content-Type: application/json

--- request body ---
{"handle":"qa-30ac54c15827","displayName":"QA 30ac54c15827","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-4580bc42-bfa3-4697-b5d6-71f06d50ccdd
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
Location: /v1/accounts/qa-30ac54c15827
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff502127-5838-4d73-ba83-5ad218d63844","handle":"qa-30ac54c15827","displayName":"QA 30ac54c15827","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.914028800Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fdeaa9f6-c531-485b-b2e8-42ed85b1f26d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdeaa9f6-c531-485b-b2e8-42ed85b1f26d
Content-Type: application/json

--- request body ---
{"handle":"qa-4c1453455efe","password":"****"}

--- response: 200 in 114 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdeaa9f6-c531-485b-b2e8-42ed85b1f26d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_616a5b83-7550-4f85-bbda-bbfa37907e42"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7b6475c1-5545-4424-ba41-71331eabfb7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b6475c1-5545-4424-ba41-71331eabfb7f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-30ac54c15827","subject":"Error contract","message":"Hi"}

--- response: 201 in 81 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b6475c1-5545-4424-ba41-71331eabfb7f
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
Location: /v1/conversations/cnv_accf6264-8abd-4ed8-8ebf-90aeca1fe449
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_accf6264-8abd-4ed8-8ebf-90aeca1fe449","subject":"Error contract","status":"open","region":"eu","participants":["qa-4c1453455efe","qa-30ac54c15827"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.185621471Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-9281725f-36f7-4537-8abb-cbe8b7fbb6ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9281725f-36f7-4537-8abb-cbe8b7fbb6ff
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9281725f-36f7-4537-8abb-cbe8b7fbb6ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-9281725f-36f7-4537-8abb-cbe8b7fbb6ff"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fa2738aa-d76e-4333-8d52-204776688e53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa2738aa-d76e-4333-8d52-204776688e53
Content-Type: application/json

--- request body ---
{"handle":"qa-30ac54c15827","password":"****"}

--- response: 200 in 60 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa2738aa-d76e-4333-8d52-204776688e53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff502127-5838-4d73-ba83-5ad218d63844"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ea18291-d5ea-4578-bfe9-6c04f6486e5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ea18291-d5ea-4578-bfe9-6c04f6486e5c
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ea18291-d5ea-4578-bfe9-6c04f6486e5c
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
correlation: qa-ce60cd0e-b29a-4601-868a-bb613fc60952

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce60cd0e-b29a-4601-868a-bb613fc60952
Content-Type: application/json

--- request body ---
{"handle":"qa-30ac54c15827","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce60cd0e-b29a-4601-868a-bb613fc60952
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce60cd0e-b29a-4601-868a-bb613fc60952"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9af2ade1-43ec-4a67-afe2-f6d1450c31e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9af2ade1-43ec-4a67-afe2-f6d1450c31e7
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9af2ade1-43ec-4a67-afe2-f6d1450c31e7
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2fe3771f-73ef-4f11-bc1d-591ed004b14e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe3771f-73ef-4f11-bc1d-591ed004b14e
Content-Type: application/json

--- request body ---
{"handle":"qa-4c1453455efe","password":"****"}

--- response: 401 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2fe3771f-73ef-4f11-bc1d-591ed004b14e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2fe3771f-73ef-4f11-bc1d-591ed004b14e"}
```
