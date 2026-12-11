# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-6b5f64a3-684f-4e64-af83-929e9116655f` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-4cb7d5b5-6b2a-4bf0-8700-b5a24195cb15` |
| 3 | `POST /v1/auth/token` | 200 | 73 | `qa-c5f57489-e8c7-43e2-abec-efd9584afaf2` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-3d74f493-0b4b-4183-b265-42dd3c08d3b4` |
| 5 | `POST /v1/auth/token` | 400 | 29 | `qa-971f88ac-61db-4c5b-acb1-28c5d153e0ac` |
| 6 | `POST /v1/auth/token` | 200 | 75 | `qa-3e9bcb6e-c897-4d2f-9e31-dc0dcbf55d1f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-1154e38e-4d3d-45e4-9554-df615c55de32` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-cf44574e-8d09-454f-ac02-8fa251cfbf5b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-7700dac5-9cab-41a2-9f24-2d7c0460bc36` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-0fa425b0-b9ba-4d01-bcf4-16aa5450eeb2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6b5f64a3-684f-4e64-af83-929e9116655f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b5f64a3-684f-4e64-af83-929e9116655f
Content-Type: application/json

--- request body ---
{"handle":"qa-86e1b5e1d268","displayName":"QA 86e1b5e1d268","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b5f64a3-684f-4e64-af83-929e9116655f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-86e1b5e1d268
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bac85cf7-fb6c-477d-93fa-175584f1961a","handle":"qa-86e1b5e1d268","displayName":"QA 86e1b5e1d268","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.731091989Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4cb7d5b5-6b2a-4bf0-8700-b5a24195cb15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cb7d5b5-6b2a-4bf0-8700-b5a24195cb15
Content-Type: application/json

--- request body ---
{"handle":"qa-fd8f979c69a5","displayName":"QA fd8f979c69a5","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cb7d5b5-6b2a-4bf0-8700-b5a24195cb15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Location: /v1/accounts/qa-fd8f979c69a5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a87f2ed-c04d-4bac-8347-ff947e2e2689","handle":"qa-fd8f979c69a5","displayName":"QA fd8f979c69a5","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.790033837Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c5f57489-e8c7-43e2-abec-efd9584afaf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5f57489-e8c7-43e2-abec-efd9584afaf2
Content-Type: application/json

--- request body ---
{"handle":"qa-86e1b5e1d268","password":"****"}

--- response: 200 in 73 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5f57489-e8c7-43e2-abec-efd9584afaf2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bac85cf7-fb6c-477d-93fa-175584f1961a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3d74f493-0b4b-4183-b265-42dd3c08d3b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d74f493-0b4b-4183-b265-42dd3c08d3b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fd8f979c69a5","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d74f493-0b4b-4183-b265-42dd3c08d3b4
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
Location: /v1/conversations/cnv_c25ef486-1dee-4510-8463-36eb5d29f16f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c25ef486-1dee-4510-8463-36eb5d29f16f","subject":"Error contract","status":"open","region":"eu","participants":["qa-86e1b5e1d268","qa-fd8f979c69a5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.911233013Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-971f88ac-61db-4c5b-acb1-28c5d153e0ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-971f88ac-61db-4c5b-acb1-28c5d153e0ac
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-971f88ac-61db-4c5b-acb1-28c5d153e0ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-971f88ac-61db-4c5b-acb1-28c5d153e0ac"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3e9bcb6e-c897-4d2f-9e31-dc0dcbf55d1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e9bcb6e-c897-4d2f-9e31-dc0dcbf55d1f
Content-Type: application/json

--- request body ---
{"handle":"qa-fd8f979c69a5","password":"****"}

--- response: 200 in 75 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e9bcb6e-c897-4d2f-9e31-dc0dcbf55d1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a87f2ed-c04d-4bac-8347-ff947e2e2689"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1154e38e-4d3d-45e4-9554-df615c55de32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1154e38e-4d3d-45e4-9554-df615c55de32
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1154e38e-4d3d-45e4-9554-df615c55de32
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
correlation: qa-cf44574e-8d09-454f-ac02-8fa251cfbf5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf44574e-8d09-454f-ac02-8fa251cfbf5b
Content-Type: application/json

--- request body ---
{"handle":"qa-fd8f979c69a5","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf44574e-8d09-454f-ac02-8fa251cfbf5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cf44574e-8d09-454f-ac02-8fa251cfbf5b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7700dac5-9cab-41a2-9f24-2d7c0460bc36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7700dac5-9cab-41a2-9f24-2d7c0460bc36
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7700dac5-9cab-41a2-9f24-2d7c0460bc36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0fa425b0-b9ba-4d01-bcf4-16aa5450eeb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fa425b0-b9ba-4d01-bcf4-16aa5450eeb2
Content-Type: application/json

--- request body ---
{"handle":"qa-86e1b5e1d268","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fa425b0-b9ba-4d01-bcf4-16aa5450eeb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fa425b0-b9ba-4d01-bcf4-16aa5450eeb2"}
```
