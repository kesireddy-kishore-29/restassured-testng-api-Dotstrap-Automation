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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-37ec547d-a8ef-4bb9-8744-ae5967e8962e` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-6e2d1b31-0045-4cbd-91cd-80b8a78e6b5b` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-4c5e2f88-dbe6-4a4e-8078-285e6369bc37` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-85b15ef7-c6ea-41b8-9671-2e9a694fbd97` |
| 5 | `POST /v1/credits/purchases` | 400 | 13 | `qa-19d95e28-d96b-44e9-a381-cef748b1c71c` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-ed4b335e-8f22-4f67-bf5d-609613a0d0d3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a56a6fed-b0b5-4ccc-a1ce-8ab70937aa28` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-404031e8-2f0a-4196-b928-0f3c01015d7d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-089e2533-7d2a-424c-b59c-f9e20312b933` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-4663e374-39e2-4f5d-9e40-4ef8dbf83802` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-37ec547d-a8ef-4bb9-8744-ae5967e8962e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37ec547d-a8ef-4bb9-8744-ae5967e8962e
Content-Type: application/json

--- request body ---
{"handle":"qa-531beea5b08f","displayName":"QA 531beea5b08f","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-37ec547d-a8ef-4bb9-8744-ae5967e8962e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 8
Location: /v1/accounts/qa-531beea5b08f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe4c0137-9152-4bb4-9333-4ad968f691c3","handle":"qa-531beea5b08f","displayName":"QA 531beea5b08f","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.659035114Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6e2d1b31-0045-4cbd-91cd-80b8a78e6b5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e2d1b31-0045-4cbd-91cd-80b8a78e6b5b
Content-Type: application/json

--- request body ---
{"handle":"qa-d82e16c402e9","displayName":"QA d82e16c402e9","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e2d1b31-0045-4cbd-91cd-80b8a78e6b5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 8
Location: /v1/accounts/qa-d82e16c402e9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e654c52-4187-4762-bfc6-c5cbe28fb12f","handle":"qa-d82e16c402e9","displayName":"QA d82e16c402e9","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.706482521Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4c5e2f88-dbe6-4a4e-8078-285e6369bc37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c5e2f88-dbe6-4a4e-8078-285e6369bc37
Content-Type: application/json

--- request body ---
{"handle":"qa-531beea5b08f","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c5e2f88-dbe6-4a4e-8078-285e6369bc37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe4c0137-9152-4bb4-9333-4ad968f691c3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-85b15ef7-c6ea-41b8-9671-2e9a694fbd97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85b15ef7-c6ea-41b8-9671-2e9a694fbd97
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d82e16c402e9","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-85b15ef7-c6ea-41b8-9671-2e9a694fbd97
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
Location: /v1/conversations/cnv_8895d1b6-e281-4881-aa94-64a68175dffa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8895d1b6-e281-4881-aa94-64a68175dffa","subject":"Error contract","status":"open","region":"eu","participants":["qa-531beea5b08f","qa-d82e16c402e9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.769074334Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-19d95e28-d96b-44e9-a381-cef748b1c71c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-546ccd0bf4084365bf303d9f8daaf483
X-Correlation-Id: qa-19d95e28-d96b-44e9-a381-cef748b1c71c
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19d95e28-d96b-44e9-a381-cef748b1c71c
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-19d95e28-d96b-44e9-a381-cef748b1c71c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ed4b335e-8f22-4f67-bf5d-609613a0d0d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed4b335e-8f22-4f67-bf5d-609613a0d0d3
Content-Type: application/json

--- request body ---
{"handle":"qa-d82e16c402e9","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed4b335e-8f22-4f67-bf5d-609613a0d0d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e654c52-4187-4762-bfc6-c5cbe28fb12f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a56a6fed-b0b5-4ccc-a1ce-8ab70937aa28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a56a6fed-b0b5-4ccc-a1ce-8ab70937aa28
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a56a6fed-b0b5-4ccc-a1ce-8ab70937aa28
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
correlation: qa-404031e8-2f0a-4196-b928-0f3c01015d7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-404031e8-2f0a-4196-b928-0f3c01015d7d
Content-Type: application/json

--- request body ---
{"handle":"qa-d82e16c402e9","password":"****"}

--- response: 401 in 39 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-404031e8-2f0a-4196-b928-0f3c01015d7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-404031e8-2f0a-4196-b928-0f3c01015d7d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-089e2533-7d2a-424c-b59c-f9e20312b933

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-089e2533-7d2a-424c-b59c-f9e20312b933
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-089e2533-7d2a-424c-b59c-f9e20312b933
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
correlation: qa-4663e374-39e2-4f5d-9e40-4ef8dbf83802

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4663e374-39e2-4f5d-9e40-4ef8dbf83802
Content-Type: application/json

--- request body ---
{"handle":"qa-531beea5b08f","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4663e374-39e2-4f5d-9e40-4ef8dbf83802
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4663e374-39e2-4f5d-9e40-4ef8dbf83802"}
```
