# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-20bfe2d3-1e0f-40e5-b53a-bf379f0a242d` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-fad6a0f3-87bf-4831-9d29-a3a5e05d8358` |
| 3 | `POST /v1/auth/token` | 200 | 75 | `qa-0f101647-119e-47b8-b739-d3c7bbfd1bac` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-9f4ea836-df57-43a1-895e-50ac51b3f5e8` |
| 5 | `POST /v1/credits/purchases` | 400 | 20 | `qa-690cb39c-0c8c-4313-8248-85d57995c378` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-85c80012-bec0-4dfb-86ba-0d2dcdcb48e0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-6ea1077f-5b47-41e8-bd45-2386ddaaaf48` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-8216b5e0-7cde-4551-b81b-2e7adfe81c53` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-813324c9-b74e-4a09-b712-519f507f7e51` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-9c95c12d-d2c7-47d3-b925-1bc5ccdfd810` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-20bfe2d3-1e0f-40e5-b53a-bf379f0a242d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20bfe2d3-1e0f-40e5-b53a-bf379f0a242d
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f10c32245a","displayName":"QA e7f10c32245a","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-20bfe2d3-1e0f-40e5-b53a-bf379f0a242d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Location: /v1/accounts/qa-e7f10c32245a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba23ae37-b0a6-423c-93be-8016bd37c251","handle":"qa-e7f10c32245a","displayName":"QA e7f10c32245a","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.049542695Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fad6a0f3-87bf-4831-9d29-a3a5e05d8358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fad6a0f3-87bf-4831-9d29-a3a5e05d8358
Content-Type: application/json

--- request body ---
{"handle":"qa-9ddab7e4c32d","displayName":"QA 9ddab7e4c32d","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fad6a0f3-87bf-4831-9d29-a3a5e05d8358
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Location: /v1/accounts/qa-9ddab7e4c32d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af9269e3-f601-4c8e-ab37-938b584eba42","handle":"qa-9ddab7e4c32d","displayName":"QA 9ddab7e4c32d","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.094807784Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0f101647-119e-47b8-b739-d3c7bbfd1bac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f101647-119e-47b8-b739-d3c7bbfd1bac
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f10c32245a","password":"****"}

--- response: 200 in 75 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f101647-119e-47b8-b739-d3c7bbfd1bac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba23ae37-b0a6-423c-93be-8016bd37c251"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9f4ea836-df57-43a1-895e-50ac51b3f5e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f4ea836-df57-43a1-895e-50ac51b3f5e8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9ddab7e4c32d","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f4ea836-df57-43a1-895e-50ac51b3f5e8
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
Location: /v1/conversations/cnv_cfc9ced2-91aa-482c-979d-39519268227f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cfc9ced2-91aa-482c-979d-39519268227f","subject":"Error contract","status":"open","region":"eu","participants":["qa-e7f10c32245a","qa-9ddab7e4c32d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.207176435Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-690cb39c-0c8c-4313-8248-85d57995c378

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4fa3959e9d1a4c83b955fa447f0ff646
X-Correlation-Id: qa-690cb39c-0c8c-4313-8248-85d57995c378
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-690cb39c-0c8c-4313-8248-85d57995c378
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-690cb39c-0c8c-4313-8248-85d57995c378"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-85c80012-bec0-4dfb-86ba-0d2dcdcb48e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85c80012-bec0-4dfb-86ba-0d2dcdcb48e0
Content-Type: application/json

--- request body ---
{"handle":"qa-9ddab7e4c32d","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-85c80012-bec0-4dfb-86ba-0d2dcdcb48e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af9269e3-f601-4c8e-ab37-938b584eba42"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ea1077f-5b47-41e8-bd45-2386ddaaaf48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ea1077f-5b47-41e8-bd45-2386ddaaaf48
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ea1077f-5b47-41e8-bd45-2386ddaaaf48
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
correlation: qa-8216b5e0-7cde-4551-b81b-2e7adfe81c53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8216b5e0-7cde-4551-b81b-2e7adfe81c53
Content-Type: application/json

--- request body ---
{"handle":"qa-9ddab7e4c32d","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8216b5e0-7cde-4551-b81b-2e7adfe81c53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8216b5e0-7cde-4551-b81b-2e7adfe81c53"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-813324c9-b74e-4a09-b712-519f507f7e51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-813324c9-b74e-4a09-b712-519f507f7e51
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-813324c9-b74e-4a09-b712-519f507f7e51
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
correlation: qa-9c95c12d-d2c7-47d3-b925-1bc5ccdfd810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c95c12d-d2c7-47d3-b925-1bc5ccdfd810
Content-Type: application/json

--- request body ---
{"handle":"qa-e7f10c32245a","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c95c12d-d2c7-47d3-b925-1bc5ccdfd810
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c95c12d-d2c7-47d3-b925-1bc5ccdfd810"}
```
