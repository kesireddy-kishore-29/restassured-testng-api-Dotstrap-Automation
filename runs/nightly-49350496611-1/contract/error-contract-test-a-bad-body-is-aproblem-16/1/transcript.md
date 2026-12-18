# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-425c2f86-8ac7-4981-bebb-0b344b1f00ed` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-9e04936d-f524-4d91-a994-6489def2b9c4` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-799cb0a3-63b3-416b-998a-93bbf7c78b8b` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-43488620-6601-4bea-9de8-c5f5eb73240e` |
| 5 | `POST /v1/credits/purchases` | 415 | 16 | `qa-449cc041-d049-4f59-a48b-cacd3246ef61` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-cdd1e12b-d34c-4c65-adee-0a67e4d9703f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d76fc57a-b48e-4881-b4c1-938a80d69931` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-78575357-f03e-43e2-9156-495abfc0e1e7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-887ba36e-985e-4da6-9892-0fdc8c106282` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-aee48810-cca4-42d2-969e-1499a8a5b62b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-425c2f86-8ac7-4981-bebb-0b344b1f00ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-425c2f86-8ac7-4981-bebb-0b344b1f00ed
Content-Type: application/json

--- request body ---
{"handle":"qa-478f18eebd0f","displayName":"QA 478f18eebd0f","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-425c2f86-8ac7-4981-bebb-0b344b1f00ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 8
Location: /v1/accounts/qa-478f18eebd0f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a636111-9a90-4ca5-97b0-5142554d3a24","handle":"qa-478f18eebd0f","displayName":"QA 478f18eebd0f","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.966524539Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9e04936d-f524-4d91-a994-6489def2b9c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e04936d-f524-4d91-a994-6489def2b9c4
Content-Type: application/json

--- request body ---
{"handle":"qa-4bd1328a56a8","displayName":"QA 4bd1328a56a8","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e04936d-f524-4d91-a994-6489def2b9c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 8
Location: /v1/accounts/qa-4bd1328a56a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_628069ba-48df-4d6b-b210-d12899e45658","handle":"qa-4bd1328a56a8","displayName":"QA 4bd1328a56a8","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.995940034Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-799cb0a3-63b3-416b-998a-93bbf7c78b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-799cb0a3-63b3-416b-998a-93bbf7c78b8b
Content-Type: application/json

--- request body ---
{"handle":"qa-478f18eebd0f","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-799cb0a3-63b3-416b-998a-93bbf7c78b8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a636111-9a90-4ca5-97b0-5142554d3a24"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-43488620-6601-4bea-9de8-c5f5eb73240e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43488620-6601-4bea-9de8-c5f5eb73240e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4bd1328a56a8","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-43488620-6601-4bea-9de8-c5f5eb73240e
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
Location: /v1/conversations/cnv_9fcd3f3f-4131-4776-afa0-d68ba55d7db1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9fcd3f3f-4131-4776-afa0-d68ba55d7db1","subject":"Error contract","status":"open","region":"eu","participants":["qa-478f18eebd0f","qa-4bd1328a56a8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:25.037054860Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-449cc041-d049-4f59-a48b-cacd3246ef61

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4783db92d9dc40f2b5d73f96daf52a54
X-Correlation-Id: qa-449cc041-d049-4f59-a48b-cacd3246ef61
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-449cc041-d049-4f59-a48b-cacd3246ef61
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-449cc041-d049-4f59-a48b-cacd3246ef61"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cdd1e12b-d34c-4c65-adee-0a67e4d9703f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdd1e12b-d34c-4c65-adee-0a67e4d9703f
Content-Type: application/json

--- request body ---
{"handle":"qa-4bd1328a56a8","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdd1e12b-d34c-4c65-adee-0a67e4d9703f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_628069ba-48df-4d6b-b210-d12899e45658"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d76fc57a-b48e-4881-b4c1-938a80d69931

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d76fc57a-b48e-4881-b4c1-938a80d69931
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d76fc57a-b48e-4881-b4c1-938a80d69931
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
correlation: qa-78575357-f03e-43e2-9156-495abfc0e1e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78575357-f03e-43e2-9156-495abfc0e1e7
Content-Type: application/json

--- request body ---
{"handle":"qa-4bd1328a56a8","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78575357-f03e-43e2-9156-495abfc0e1e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78575357-f03e-43e2-9156-495abfc0e1e7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-887ba36e-985e-4da6-9892-0fdc8c106282

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-887ba36e-985e-4da6-9892-0fdc8c106282
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-887ba36e-985e-4da6-9892-0fdc8c106282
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
correlation: qa-aee48810-cca4-42d2-969e-1499a8a5b62b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aee48810-cca4-42d2-969e-1499a8a5b62b
Content-Type: application/json

--- request body ---
{"handle":"qa-478f18eebd0f","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aee48810-cca4-42d2-969e-1499a8a5b62b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aee48810-cca4-42d2-969e-1499a8a5b62b"}
```
