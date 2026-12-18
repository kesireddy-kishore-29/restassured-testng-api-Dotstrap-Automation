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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-421e875d-7236-4f2c-b57a-385add17999c` |
| 2 | `POST /v1/accounts` | 201 | 68 | `qa-c322c334-bb6d-4687-b183-60b12184ca5b` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-de5ae146-5520-4bf8-95ea-5dbf4a9f1761` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-0071e9a4-3b79-427b-8de1-837ead9efb63` |
| 5 | `POST /v1/credits/purchases` | 400 | 37 | `qa-06c12c01-b9d4-4512-9464-a02690192d2a` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-ac7cdfda-4e6a-4d68-84fb-dd2f0488a086` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-d4a07fb7-737f-45e8-acd6-9be8f16ccaeb` |
| 8 | `POST /v1/auth/token` | 401 | 36 | `qa-ffe64f19-d804-4b41-933e-ce73061552d0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-2f1b089a-28bc-4672-828b-fb20f644a07c` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-f4312a0f-f320-45ff-92c4-4adf419b4485` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-421e875d-7236-4f2c-b57a-385add17999c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-421e875d-7236-4f2c-b57a-385add17999c
Content-Type: application/json

--- request body ---
{"handle":"qa-7d0fedf667f1","displayName":"QA 7d0fedf667f1","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-421e875d-7236-4f2c-b57a-385add17999c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 6
Location: /v1/accounts/qa-7d0fedf667f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_119e87bd-5ba7-429d-be47-a636c5827be6","handle":"qa-7d0fedf667f1","displayName":"QA 7d0fedf667f1","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.022708486Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c322c334-bb6d-4687-b183-60b12184ca5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c322c334-bb6d-4687-b183-60b12184ca5b
Content-Type: application/json

--- request body ---
{"handle":"qa-54b5720f938d","displayName":"QA 54b5720f938d","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c322c334-bb6d-4687-b183-60b12184ca5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 6
Location: /v1/accounts/qa-54b5720f938d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3f5f18d5-7f24-4ff7-b264-061b8f343ba6","handle":"qa-54b5720f938d","displayName":"QA 54b5720f938d","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.101023082Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-de5ae146-5520-4bf8-95ea-5dbf4a9f1761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de5ae146-5520-4bf8-95ea-5dbf4a9f1761
Content-Type: application/json

--- request body ---
{"handle":"qa-7d0fedf667f1","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-de5ae146-5520-4bf8-95ea-5dbf4a9f1761
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_119e87bd-5ba7-429d-be47-a636c5827be6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0071e9a4-3b79-427b-8de1-837ead9efb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0071e9a4-3b79-427b-8de1-837ead9efb63
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-54b5720f938d","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0071e9a4-3b79-427b-8de1-837ead9efb63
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
Location: /v1/conversations/cnv_b89a8c08-7a85-4f67-ac53-e2f1dffa9c2a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b89a8c08-7a85-4f67-ac53-e2f1dffa9c2a","subject":"Error contract","status":"open","region":"eu","participants":["qa-7d0fedf667f1","qa-54b5720f938d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.218946541Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06c12c01-b9d4-4512-9464-a02690192d2a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8a283ec9cfb94c68a2c8beb4dc0e9966
X-Correlation-Id: qa-06c12c01-b9d4-4512-9464-a02690192d2a
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 37 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06c12c01-b9d4-4512-9464-a02690192d2a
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-06c12c01-b9d4-4512-9464-a02690192d2a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ac7cdfda-4e6a-4d68-84fb-dd2f0488a086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac7cdfda-4e6a-4d68-84fb-dd2f0488a086
Content-Type: application/json

--- request body ---
{"handle":"qa-54b5720f938d","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac7cdfda-4e6a-4d68-84fb-dd2f0488a086
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3f5f18d5-7f24-4ff7-b264-061b8f343ba6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d4a07fb7-737f-45e8-acd6-9be8f16ccaeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4a07fb7-737f-45e8-acd6-9be8f16ccaeb
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d4a07fb7-737f-45e8-acd6-9be8f16ccaeb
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
correlation: qa-ffe64f19-d804-4b41-933e-ce73061552d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffe64f19-d804-4b41-933e-ce73061552d0
Content-Type: application/json

--- request body ---
{"handle":"qa-54b5720f938d","password":"****"}

--- response: 401 in 36 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ffe64f19-d804-4b41-933e-ce73061552d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ffe64f19-d804-4b41-933e-ce73061552d0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2f1b089a-28bc-4672-828b-fb20f644a07c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f1b089a-28bc-4672-828b-fb20f644a07c
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2f1b089a-28bc-4672-828b-fb20f644a07c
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
correlation: qa-f4312a0f-f320-45ff-92c4-4adf419b4485

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4312a0f-f320-45ff-92c4-4adf419b4485
Content-Type: application/json

--- request body ---
{"handle":"qa-7d0fedf667f1","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4312a0f-f320-45ff-92c4-4adf419b4485
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4312a0f-f320-45ff-92c4-4adf419b4485"}
```
