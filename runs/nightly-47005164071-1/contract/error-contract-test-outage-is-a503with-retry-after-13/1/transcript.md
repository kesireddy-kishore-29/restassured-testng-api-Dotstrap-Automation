# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-0924ecd9-3b71-4341-ab4a-3a42f4a14798` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-43623b09-8e41-47c5-95ee-17744553c1e0` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-010e526e-aacd-427e-914b-8d26f28e0f62` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-05925781-83bc-456a-a591-d2c6914c15d7` |
| 5 | `GET /v1/credits/balance` | 503 | 7 | `qa-a8a2f4c7-fc4c-4099-844b-a0a36267b49f` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-df099143-d16f-4420-ab9f-4618ef8d4a30` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-edad1b14-fce5-47d4-bce1-10134220ec6f` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-037563e7-63a4-4ae8-b6b4-061fc082ec64` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c19455b0-42b5-4966-96cd-bcac881f2558` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-5bbda2b4-8a15-4351-997a-771cd7ab1c77` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0924ecd9-3b71-4341-ab4a-3a42f4a14798

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0924ecd9-3b71-4341-ab4a-3a42f4a14798
Content-Type: application/json

--- request body ---
{"handle":"qa-2b869927d9de","displayName":"QA 2b869927d9de","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0924ecd9-3b71-4341-ab4a-3a42f4a14798
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 8
Location: /v1/accounts/qa-2b869927d9de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_41d6d1ac-42cd-459b-add7-b06816dbbf3f","handle":"qa-2b869927d9de","displayName":"QA 2b869927d9de","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.818638034Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-43623b09-8e41-47c5-95ee-17744553c1e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43623b09-8e41-47c5-95ee-17744553c1e0
Content-Type: application/json

--- request body ---
{"handle":"qa-1a888826b6de","displayName":"QA 1a888826b6de","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-43623b09-8e41-47c5-95ee-17744553c1e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 8
Location: /v1/accounts/qa-1a888826b6de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8c177ea-b632-4ed3-8a1e-b6b6870beb9e","handle":"qa-1a888826b6de","displayName":"QA 1a888826b6de","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.846654315Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-010e526e-aacd-427e-914b-8d26f28e0f62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-010e526e-aacd-427e-914b-8d26f28e0f62
Content-Type: application/json

--- request body ---
{"handle":"qa-2b869927d9de","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-010e526e-aacd-427e-914b-8d26f28e0f62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_41d6d1ac-42cd-459b-add7-b06816dbbf3f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-05925781-83bc-456a-a591-d2c6914c15d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05925781-83bc-456a-a591-d2c6914c15d7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1a888826b6de","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-05925781-83bc-456a-a591-d2c6914c15d7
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
Location: /v1/conversations/cnv_24a9f34d-65f7-488b-91da-cc97fa7886a6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_24a9f34d-65f7-488b-91da-cc97fa7886a6","subject":"Error contract","status":"open","region":"eu","participants":["qa-2b869927d9de","qa-1a888826b6de"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.877412463Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-a8a2f4c7-fc4c-4099-844b-a0a36267b49f

--- request headers ---
Accept: application/json
X-Fault-Key: c04ee15e-67e0-4048-8c9e-774213565cd1
X-Fault: unavailable-once
X-Correlation-Id: qa-a8a2f4c7-fc4c-4099-844b-a0a36267b49f
Content-Type: application/json

--- response: 503 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8a2f4c7-fc4c-4099-844b-a0a36267b49f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-a8a2f4c7-fc4c-4099-844b-a0a36267b49f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-df099143-d16f-4420-ab9f-4618ef8d4a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df099143-d16f-4420-ab9f-4618ef8d4a30
Content-Type: application/json

--- request body ---
{"handle":"qa-1a888826b6de","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-df099143-d16f-4420-ab9f-4618ef8d4a30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8c177ea-b632-4ed3-8a1e-b6b6870beb9e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-edad1b14-fce5-47d4-bce1-10134220ec6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edad1b14-fce5-47d4-bce1-10134220ec6f
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-edad1b14-fce5-47d4-bce1-10134220ec6f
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
correlation: qa-037563e7-63a4-4ae8-b6b4-061fc082ec64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-037563e7-63a4-4ae8-b6b4-061fc082ec64
Content-Type: application/json

--- request body ---
{"handle":"qa-1a888826b6de","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-037563e7-63a4-4ae8-b6b4-061fc082ec64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-037563e7-63a4-4ae8-b6b4-061fc082ec64"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c19455b0-42b5-4966-96cd-bcac881f2558

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c19455b0-42b5-4966-96cd-bcac881f2558
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c19455b0-42b5-4966-96cd-bcac881f2558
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
correlation: qa-5bbda2b4-8a15-4351-997a-771cd7ab1c77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bbda2b4-8a15-4351-997a-771cd7ab1c77
Content-Type: application/json

--- request body ---
{"handle":"qa-2b869927d9de","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bbda2b4-8a15-4351-997a-771cd7ab1c77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bbda2b4-8a15-4351-997a-771cd7ab1c77"}
```
