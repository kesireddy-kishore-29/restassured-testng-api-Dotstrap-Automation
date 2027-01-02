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
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-9782054e-e6c3-4069-b13f-30a9e55de6e7` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-54892360-958a-45dc-86f2-09a172e7be88` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-a90c993a-9c52-4feb-a4ec-2389254cd33a` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-4156263a-2316-45ee-9415-3adbd830b14c` |
| 5 | `POST /v1/credits/purchases` | 415 | 16 | `qa-b1784f93-d108-4b41-9013-f52646868d28` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-f4d1631d-7809-49b6-a707-f74b0c392ce3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-31725e27-c174-49c4-af2e-6b87d4032fdf` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-fd7ca4a3-923e-4558-8ab1-c785a2caea00` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-09cdec61-32ed-4a6a-8a71-7461d8eb6bd3` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-5c4554cd-0ecb-401e-96df-4f3882361419` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9782054e-e6c3-4069-b13f-30a9e55de6e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9782054e-e6c3-4069-b13f-30a9e55de6e7
Content-Type: application/json

--- request body ---
{"handle":"qa-a2c6c51e4aa1","displayName":"QA a2c6c51e4aa1","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9782054e-e6c3-4069-b13f-30a9e55de6e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Location: /v1/accounts/qa-a2c6c51e4aa1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db0b4028-c87e-40ef-ba33-9bef0b87c651","handle":"qa-a2c6c51e4aa1","displayName":"QA a2c6c51e4aa1","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.316202809Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-54892360-958a-45dc-86f2-09a172e7be88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54892360-958a-45dc-86f2-09a172e7be88
Content-Type: application/json

--- request body ---
{"handle":"qa-942e55847334","displayName":"QA 942e55847334","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-54892360-958a-45dc-86f2-09a172e7be88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Location: /v1/accounts/qa-942e55847334
X-Served-Region: eu
Content-Length: 181

{"id":"acc_67e14c09-dcc9-407d-94c5-4ca3d3ca14c4","handle":"qa-942e55847334","displayName":"QA 942e55847334","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.359925157Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a90c993a-9c52-4feb-a4ec-2389254cd33a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90c993a-9c52-4feb-a4ec-2389254cd33a
Content-Type: application/json

--- request body ---
{"handle":"qa-a2c6c51e4aa1","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a90c993a-9c52-4feb-a4ec-2389254cd33a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_db0b4028-c87e-40ef-ba33-9bef0b87c651"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4156263a-2316-45ee-9415-3adbd830b14c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4156263a-2316-45ee-9415-3adbd830b14c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-942e55847334","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4156263a-2316-45ee-9415-3adbd830b14c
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
Location: /v1/conversations/cnv_dd1c01f7-6e90-4000-a79f-92d9a983cd13
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dd1c01f7-6e90-4000-a79f-92d9a983cd13","subject":"Error contract","status":"open","region":"eu","participants":["qa-a2c6c51e4aa1","qa-942e55847334"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.421867819Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b1784f93-d108-4b41-9013-f52646868d28

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5548f5d35faf49fdb53b08685745664f
X-Correlation-Id: qa-b1784f93-d108-4b41-9013-f52646868d28
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1784f93-d108-4b41-9013-f52646868d28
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-b1784f93-d108-4b41-9013-f52646868d28"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f4d1631d-7809-49b6-a707-f74b0c392ce3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4d1631d-7809-49b6-a707-f74b0c392ce3
Content-Type: application/json

--- request body ---
{"handle":"qa-942e55847334","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4d1631d-7809-49b6-a707-f74b0c392ce3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67e14c09-dcc9-407d-94c5-4ca3d3ca14c4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31725e27-c174-49c4-af2e-6b87d4032fdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31725e27-c174-49c4-af2e-6b87d4032fdf
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31725e27-c174-49c4-af2e-6b87d4032fdf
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
correlation: qa-fd7ca4a3-923e-4558-8ab1-c785a2caea00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd7ca4a3-923e-4558-8ab1-c785a2caea00
Content-Type: application/json

--- request body ---
{"handle":"qa-942e55847334","password":"****"}

--- response: 401 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd7ca4a3-923e-4558-8ab1-c785a2caea00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fd7ca4a3-923e-4558-8ab1-c785a2caea00"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09cdec61-32ed-4a6a-8a71-7461d8eb6bd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09cdec61-32ed-4a6a-8a71-7461d8eb6bd3
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09cdec61-32ed-4a6a-8a71-7461d8eb6bd3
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
correlation: qa-5c4554cd-0ecb-401e-96df-4f3882361419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c4554cd-0ecb-401e-96df-4f3882361419
Content-Type: application/json

--- request body ---
{"handle":"qa-a2c6c51e4aa1","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c4554cd-0ecb-401e-96df-4f3882361419
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c4554cd-0ecb-401e-96df-4f3882361419"}
```
