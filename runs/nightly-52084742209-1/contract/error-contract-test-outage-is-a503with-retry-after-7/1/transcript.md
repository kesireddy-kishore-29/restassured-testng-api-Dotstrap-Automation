# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-70d8975c-bd21-4fb1-b9ef-73215ca02c9f` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-2f20d07c-aac7-45a9-a48a-a8a0b0d99a81` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-5150d7fd-4f1b-4d88-ac6d-305b8dc71444` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-0a66d567-426f-4ee9-b7b1-995acd6deef7` |
| 5 | `GET /v1/conversations` | 503 | 16 | `qa-fb8e80da-39a5-4533-996b-e58603420f94` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-cc3b5311-b075-4c51-b045-530b47fc740c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-2cbfc8bf-4c00-4752-b5df-73d119a4fa20` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-7c06a500-4104-47e1-a1e0-486851b94c6e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-f314dcfb-d1e7-4272-b3dd-f26d077e5b70` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-5e690088-7d0c-4bbc-8459-14aa90de300c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-70d8975c-bd21-4fb1-b9ef-73215ca02c9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70d8975c-bd21-4fb1-b9ef-73215ca02c9f
Content-Type: application/json

--- request body ---
{"handle":"qa-a7a4c894749e","displayName":"QA a7a4c894749e","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-70d8975c-bd21-4fb1-b9ef-73215ca02c9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 9
Location: /v1/accounts/qa-a7a4c894749e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f9d235d4-b2ec-427d-ab2e-4733145c3ddd","handle":"qa-a7a4c894749e","displayName":"QA a7a4c894749e","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.534471021Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2f20d07c-aac7-45a9-a48a-a8a0b0d99a81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f20d07c-aac7-45a9-a48a-a8a0b0d99a81
Content-Type: application/json

--- request body ---
{"handle":"qa-21aee129103e","displayName":"QA 21aee129103e","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f20d07c-aac7-45a9-a48a-a8a0b0d99a81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 9
Location: /v1/accounts/qa-21aee129103e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7adffdec-438f-4d67-95e6-ee9af3769248","handle":"qa-21aee129103e","displayName":"QA 21aee129103e","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.584152844Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5150d7fd-4f1b-4d88-ac6d-305b8dc71444

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5150d7fd-4f1b-4d88-ac6d-305b8dc71444
Content-Type: application/json

--- request body ---
{"handle":"qa-a7a4c894749e","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-5150d7fd-4f1b-4d88-ac6d-305b8dc71444
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f9d235d4-b2ec-427d-ab2e-4733145c3ddd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0a66d567-426f-4ee9-b7b1-995acd6deef7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a66d567-426f-4ee9-b7b1-995acd6deef7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-21aee129103e","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a66d567-426f-4ee9-b7b1-995acd6deef7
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
Location: /v1/conversations/cnv_83ab2504-a6e3-4cb3-b690-560089f08083
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_83ab2504-a6e3-4cb3-b690-560089f08083","subject":"Error contract","status":"open","region":"eu","participants":["qa-a7a4c894749e","qa-21aee129103e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.654329805Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-fb8e80da-39a5-4533-996b-e58603420f94

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 953f4bc4-4452-4272-a3e2-000a2d07780f
X-Correlation-Id: qa-fb8e80da-39a5-4533-996b-e58603420f94
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb8e80da-39a5-4533-996b-e58603420f94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-fb8e80da-39a5-4533-996b-e58603420f94"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cc3b5311-b075-4c51-b045-530b47fc740c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc3b5311-b075-4c51-b045-530b47fc740c
Content-Type: application/json

--- request body ---
{"handle":"qa-21aee129103e","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc3b5311-b075-4c51-b045-530b47fc740c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7adffdec-438f-4d67-95e6-ee9af3769248"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2cbfc8bf-4c00-4752-b5df-73d119a4fa20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cbfc8bf-4c00-4752-b5df-73d119a4fa20
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2cbfc8bf-4c00-4752-b5df-73d119a4fa20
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
correlation: qa-7c06a500-4104-47e1-a1e0-486851b94c6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c06a500-4104-47e1-a1e0-486851b94c6e
Content-Type: application/json

--- request body ---
{"handle":"qa-21aee129103e","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c06a500-4104-47e1-a1e0-486851b94c6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c06a500-4104-47e1-a1e0-486851b94c6e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f314dcfb-d1e7-4272-b3dd-f26d077e5b70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f314dcfb-d1e7-4272-b3dd-f26d077e5b70
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f314dcfb-d1e7-4272-b3dd-f26d077e5b70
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
correlation: qa-5e690088-7d0c-4bbc-8459-14aa90de300c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e690088-7d0c-4bbc-8459-14aa90de300c
Content-Type: application/json

--- request body ---
{"handle":"qa-a7a4c894749e","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e690088-7d0c-4bbc-8459-14aa90de300c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e690088-7d0c-4bbc-8459-14aa90de300c"}
```
