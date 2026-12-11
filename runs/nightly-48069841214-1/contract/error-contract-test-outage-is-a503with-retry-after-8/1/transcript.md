# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-0aa1c841-9745-42a5-85a1-611f2fb0b9ab` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-046f7bfa-5e80-4798-866f-680daf8276c9` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-40055c99-ac5a-437a-b8c0-89bfd1d04fd3` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-beb62244-ff9c-4589-821e-9639d287ff99` |
| 5 | `GET /v1/conversations/{id}` | 503 | 12 | `qa-07da26a6-3897-45bc-b61f-da2d157c4cff` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-1e76436c-4f3d-4fbb-9f78-ce2c035c9480` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-af860312-5de2-436c-af8d-3dcb6e1577f2` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-8a626376-f21d-46d0-959c-fd02143d9544` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-85c0861d-ccb2-4e18-97d7-02da1a7cacd4` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-5502a6a8-079d-4d30-927d-7ae727cd375a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0aa1c841-9745-42a5-85a1-611f2fb0b9ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aa1c841-9745-42a5-85a1-611f2fb0b9ab
Content-Type: application/json

--- request body ---
{"handle":"qa-07b75af828c5","displayName":"QA 07b75af828c5","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0aa1c841-9745-42a5-85a1-611f2fb0b9ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Location: /v1/accounts/qa-07b75af828c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f55b0f49-6b87-4dd5-8841-c3ab3347422a","handle":"qa-07b75af828c5","displayName":"QA 07b75af828c5","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.878375289Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-046f7bfa-5e80-4798-866f-680daf8276c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-046f7bfa-5e80-4798-866f-680daf8276c9
Content-Type: application/json

--- request body ---
{"handle":"qa-1e8d998f7119","displayName":"QA 1e8d998f7119","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-046f7bfa-5e80-4798-866f-680daf8276c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Location: /v1/accounts/qa-1e8d998f7119
X-Served-Region: eu
Content-Length: 181

{"id":"acc_409eb732-46ab-49a2-8efb-89b885c44f0c","handle":"qa-1e8d998f7119","displayName":"QA 1e8d998f7119","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.934839301Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-40055c99-ac5a-437a-b8c0-89bfd1d04fd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40055c99-ac5a-437a-b8c0-89bfd1d04fd3
Content-Type: application/json

--- request body ---
{"handle":"qa-07b75af828c5","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-40055c99-ac5a-437a-b8c0-89bfd1d04fd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f55b0f49-6b87-4dd5-8841-c3ab3347422a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-beb62244-ff9c-4589-821e-9639d287ff99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beb62244-ff9c-4589-821e-9639d287ff99
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1e8d998f7119","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-beb62244-ff9c-4589-821e-9639d287ff99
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
Location: /v1/conversations/cnv_988db34b-ef20-4ab4-b453-f891cae5afea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_988db34b-ef20-4ab4-b453-f891cae5afea","subject":"Error contract","status":"open","region":"eu","participants":["qa-07b75af828c5","qa-1e8d998f7119"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.001651600Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_988db34b-ef20-4ab4-b453-f891cae5afea
correlation: qa-07da26a6-3897-45bc-b61f-da2d157c4cff

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f2e0f9d7-9ba0-4e88-9afd-f57c761924e4
X-Correlation-Id: qa-07da26a6-3897-45bc-b61f-da2d157c4cff
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07da26a6-3897-45bc-b61f-da2d157c4cff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_988db34b-ef20-4ab4-b453-f891cae5afea","correlationId":"qa-07da26a6-3897-45bc-b61f-da2d157c4cff"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1e76436c-4f3d-4fbb-9f78-ce2c035c9480

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e76436c-4f3d-4fbb-9f78-ce2c035c9480
Content-Type: application/json

--- request body ---
{"handle":"qa-1e8d998f7119","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e76436c-4f3d-4fbb-9f78-ce2c035c9480
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_409eb732-46ab-49a2-8efb-89b885c44f0c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af860312-5de2-436c-af8d-3dcb6e1577f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af860312-5de2-436c-af8d-3dcb6e1577f2
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af860312-5de2-436c-af8d-3dcb6e1577f2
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
correlation: qa-8a626376-f21d-46d0-959c-fd02143d9544

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a626376-f21d-46d0-959c-fd02143d9544
Content-Type: application/json

--- request body ---
{"handle":"qa-1e8d998f7119","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a626376-f21d-46d0-959c-fd02143d9544
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a626376-f21d-46d0-959c-fd02143d9544"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85c0861d-ccb2-4e18-97d7-02da1a7cacd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85c0861d-ccb2-4e18-97d7-02da1a7cacd4
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85c0861d-ccb2-4e18-97d7-02da1a7cacd4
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
correlation: qa-5502a6a8-079d-4d30-927d-7ae727cd375a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5502a6a8-079d-4d30-927d-7ae727cd375a
Content-Type: application/json

--- request body ---
{"handle":"qa-07b75af828c5","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5502a6a8-079d-4d30-927d-7ae727cd375a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5502a6a8-079d-4d30-927d-7ae727cd375a"}
```
