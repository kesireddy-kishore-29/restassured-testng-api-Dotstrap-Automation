# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 60 | `qa-0c10bacb-92dd-40c5-ac62-fa4920d6c1a4` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-4a9638d4-f1f3-4670-b903-483aef262bd2` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-2a37b903-1ffd-4c36-b094-59f44b6eda3b` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-6e2d71bd-433e-4630-b940-859dcc2e8365` |
| 5 | `POST /v1/accounts` | 415 | 29 | `qa-f3911742-96c1-48d5-b227-ba8b129f51a9` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-9fa686dc-f438-4799-ac81-2697525a4853` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-4c5bf751-1c28-4a64-a997-f135653dbce5` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-f22a6017-8244-4854-ae27-0fe02533544e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3ff521df-1b3f-4a10-bdf0-813594ddff19` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-8f9716b8-d87c-4153-87f1-e63761d6af22` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c10bacb-92dd-40c5-ac62-fa4920d6c1a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c10bacb-92dd-40c5-ac62-fa4920d6c1a4
Content-Type: application/json

--- request body ---
{"handle":"qa-e15f924fcfbe","displayName":"QA e15f924fcfbe","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c10bacb-92dd-40c5-ac62-fa4920d6c1a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 7
Location: /v1/accounts/qa-e15f924fcfbe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63a1c129-1ebc-4d86-89c5-72e86befa77a","handle":"qa-e15f924fcfbe","displayName":"QA e15f924fcfbe","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.598399926Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4a9638d4-f1f3-4670-b903-483aef262bd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a9638d4-f1f3-4670-b903-483aef262bd2
Content-Type: application/json

--- request body ---
{"handle":"qa-0f3df13d3d21","displayName":"QA 0f3df13d3d21","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a9638d4-f1f3-4670-b903-483aef262bd2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 7
Location: /v1/accounts/qa-0f3df13d3d21
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1116c7d-c273-4cdd-a74e-6a1110c78d0a","handle":"qa-0f3df13d3d21","displayName":"QA 0f3df13d3d21","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.654969331Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2a37b903-1ffd-4c36-b094-59f44b6eda3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a37b903-1ffd-4c36-b094-59f44b6eda3b
Content-Type: application/json

--- request body ---
{"handle":"qa-e15f924fcfbe","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a37b903-1ffd-4c36-b094-59f44b6eda3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63a1c129-1ebc-4d86-89c5-72e86befa77a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6e2d71bd-433e-4630-b940-859dcc2e8365

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e2d71bd-433e-4630-b940-859dcc2e8365
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0f3df13d3d21","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e2d71bd-433e-4630-b940-859dcc2e8365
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
Location: /v1/conversations/cnv_9d018986-f4f9-4fce-805e-72803f6d6327
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9d018986-f4f9-4fce-805e-72803f6d6327","subject":"Error contract","status":"open","region":"eu","participants":["qa-e15f924fcfbe","qa-0f3df13d3d21"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.769868134Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-f3911742-96c1-48d5-b227-ba8b129f51a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3911742-96c1-48d5-b227-ba8b129f51a9
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3911742-96c1-48d5-b227-ba8b129f51a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 7
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-f3911742-96c1-48d5-b227-ba8b129f51a9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9fa686dc-f438-4799-ac81-2697525a4853

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fa686dc-f438-4799-ac81-2697525a4853
Content-Type: application/json

--- request body ---
{"handle":"qa-0f3df13d3d21","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fa686dc-f438-4799-ac81-2697525a4853
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1116c7d-c273-4cdd-a74e-6a1110c78d0a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c5bf751-1c28-4a64-a997-f135653dbce5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c5bf751-1c28-4a64-a997-f135653dbce5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c5bf751-1c28-4a64-a997-f135653dbce5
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
correlation: qa-f22a6017-8244-4854-ae27-0fe02533544e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f22a6017-8244-4854-ae27-0fe02533544e
Content-Type: application/json

--- request body ---
{"handle":"qa-0f3df13d3d21","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f22a6017-8244-4854-ae27-0fe02533544e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f22a6017-8244-4854-ae27-0fe02533544e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ff521df-1b3f-4a10-bdf0-813594ddff19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ff521df-1b3f-4a10-bdf0-813594ddff19
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ff521df-1b3f-4a10-bdf0-813594ddff19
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8f9716b8-d87c-4153-87f1-e63761d6af22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f9716b8-d87c-4153-87f1-e63761d6af22
Content-Type: application/json

--- request body ---
{"handle":"qa-e15f924fcfbe","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f9716b8-d87c-4153-87f1-e63761d6af22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f9716b8-d87c-4153-87f1-e63761d6af22"}
```
