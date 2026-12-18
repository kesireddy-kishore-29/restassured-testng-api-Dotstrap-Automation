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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-28ac1ad5-9d8e-4bf2-8433-38f8222fc879` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-95987f0a-571c-46cb-bf0f-b0aed0f65270` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-c7ead7b8-2870-4597-bd45-0cad8d28fd00` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-e24d5caf-50e1-44e2-b72d-e0de3af792bf` |
| 5 | `POST /v1/credits/purchases` | 415 | 10 | `qa-2c357fac-79f8-46db-a353-ac631546a077` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-fd94081a-44c1-45e0-a3e0-f105a07a8e69` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b7d17773-8846-4fb3-b207-74fe61eecc62` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-027dc871-53e3-4e34-8ee5-00ab6c8c15f3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-2a7dda0b-b235-4cb9-86f2-b2223c9b79fa` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-3ac85300-1a18-421c-82b9-374584f5f67b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-28ac1ad5-9d8e-4bf2-8433-38f8222fc879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28ac1ad5-9d8e-4bf2-8433-38f8222fc879
Content-Type: application/json

--- request body ---
{"handle":"qa-97305e125f10","displayName":"QA 97305e125f10","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-28ac1ad5-9d8e-4bf2-8433-38f8222fc879
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Location: /v1/accounts/qa-97305e125f10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5651dd69-677a-49e4-a987-62d52192828f","handle":"qa-97305e125f10","displayName":"QA 97305e125f10","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.145998637Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-95987f0a-571c-46cb-bf0f-b0aed0f65270

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95987f0a-571c-46cb-bf0f-b0aed0f65270
Content-Type: application/json

--- request body ---
{"handle":"qa-d64afc15c9c6","displayName":"QA d64afc15c9c6","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-95987f0a-571c-46cb-bf0f-b0aed0f65270
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Location: /v1/accounts/qa-d64afc15c9c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_371e3d2b-b31e-4f94-95e0-fa9f3d2e2e40","handle":"qa-d64afc15c9c6","displayName":"QA d64afc15c9c6","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.189516753Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c7ead7b8-2870-4597-bd45-0cad8d28fd00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ead7b8-2870-4597-bd45-0cad8d28fd00
Content-Type: application/json

--- request body ---
{"handle":"qa-97305e125f10","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7ead7b8-2870-4597-bd45-0cad8d28fd00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5651dd69-677a-49e4-a987-62d52192828f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e24d5caf-50e1-44e2-b72d-e0de3af792bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e24d5caf-50e1-44e2-b72d-e0de3af792bf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d64afc15c9c6","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e24d5caf-50e1-44e2-b72d-e0de3af792bf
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
Location: /v1/conversations/cnv_7eb2aa1f-0699-4340-addc-bde6f1412571
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7eb2aa1f-0699-4340-addc-bde6f1412571","subject":"Error contract","status":"open","region":"eu","participants":["qa-97305e125f10","qa-d64afc15c9c6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:19.249498430Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2c357fac-79f8-46db-a353-ac631546a077

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ac4d05cb6f98446a8d18dc50a0bc4ce9
X-Correlation-Id: qa-2c357fac-79f8-46db-a353-ac631546a077
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c357fac-79f8-46db-a353-ac631546a077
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-2c357fac-79f8-46db-a353-ac631546a077"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fd94081a-44c1-45e0-a3e0-f105a07a8e69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd94081a-44c1-45e0-a3e0-f105a07a8e69
Content-Type: application/json

--- request body ---
{"handle":"qa-d64afc15c9c6","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd94081a-44c1-45e0-a3e0-f105a07a8e69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_371e3d2b-b31e-4f94-95e0-fa9f3d2e2e40"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b7d17773-8846-4fb3-b207-74fe61eecc62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7d17773-8846-4fb3-b207-74fe61eecc62
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b7d17773-8846-4fb3-b207-74fe61eecc62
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
correlation: qa-027dc871-53e3-4e34-8ee5-00ab6c8c15f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-027dc871-53e3-4e34-8ee5-00ab6c8c15f3
Content-Type: application/json

--- request body ---
{"handle":"qa-d64afc15c9c6","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-027dc871-53e3-4e34-8ee5-00ab6c8c15f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-027dc871-53e3-4e34-8ee5-00ab6c8c15f3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2a7dda0b-b235-4cb9-86f2-b2223c9b79fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a7dda0b-b235-4cb9-86f2-b2223c9b79fa
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2a7dda0b-b235-4cb9-86f2-b2223c9b79fa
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
correlation: qa-3ac85300-1a18-421c-82b9-374584f5f67b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ac85300-1a18-421c-82b9-374584f5f67b
Content-Type: application/json

--- request body ---
{"handle":"qa-97305e125f10","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ac85300-1a18-421c-82b9-374584f5f67b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ac85300-1a18-421c-82b9-374584f5f67b"}
```
