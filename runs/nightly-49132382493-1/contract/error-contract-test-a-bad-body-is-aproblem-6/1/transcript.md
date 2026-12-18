# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-2cad9d86-2437-4953-9461-f3b82bad3235` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-555d462a-5684-456e-ab78-b19dc4037d92` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-9952a6b5-a557-4dce-9a0c-5c5c29124500` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-6df47ef2-2f82-4d35-aa84-dda3d7ded4ab` |
| 5 | `PATCH /v1/accounts/me` | 400 | 31 | `qa-3f2a43a4-ba26-490f-a78e-0786fb1ae03f` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-ff469566-d03a-4a5f-b8a2-4275fd6bc0d0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-a1b31f43-c5dc-4a04-97fb-88c788eed9d2` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-5aebba52-82ba-49b9-81e1-3c3c65b19211` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-60d6a639-4fe8-4172-82cb-2ff33f81e359` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-706e55e0-de87-44a9-afcf-741085660005` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2cad9d86-2437-4953-9461-f3b82bad3235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cad9d86-2437-4953-9461-f3b82bad3235
Content-Type: application/json

--- request body ---
{"handle":"qa-d3f79425a034","displayName":"QA d3f79425a034","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cad9d86-2437-4953-9461-f3b82bad3235
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 7
Location: /v1/accounts/qa-d3f79425a034
X-Served-Region: eu
Content-Length: 181

{"id":"acc_766841a5-976d-46f1-8702-f9bc40949c6f","handle":"qa-d3f79425a034","displayName":"QA d3f79425a034","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.099011482Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-555d462a-5684-456e-ab78-b19dc4037d92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-555d462a-5684-456e-ab78-b19dc4037d92
Content-Type: application/json

--- request body ---
{"handle":"qa-d703253af447","displayName":"QA d703253af447","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-555d462a-5684-456e-ab78-b19dc4037d92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 7
Location: /v1/accounts/qa-d703253af447
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f5da0b8f-83c8-4eed-bd32-316a342e4e70","handle":"qa-d703253af447","displayName":"QA d703253af447","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.120618912Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9952a6b5-a557-4dce-9a0c-5c5c29124500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9952a6b5-a557-4dce-9a0c-5c5c29124500
Content-Type: application/json

--- request body ---
{"handle":"qa-d3f79425a034","password":"****"}

--- response: 200 in 53 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-9952a6b5-a557-4dce-9a0c-5c5c29124500
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_766841a5-976d-46f1-8702-f9bc40949c6f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6df47ef2-2f82-4d35-aa84-dda3d7ded4ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6df47ef2-2f82-4d35-aa84-dda3d7ded4ab
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d703253af447","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6df47ef2-2f82-4d35-aa84-dda3d7ded4ab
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
Location: /v1/conversations/cnv_c72f15ee-e2df-46ad-b73c-de358164f118
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c72f15ee-e2df-46ad-b73c-de358164f118","subject":"Error contract","status":"open","region":"eu","participants":["qa-d3f79425a034","qa-d703253af447"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.279714547Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3f2a43a4-ba26-490f-a78e-0786fb1ae03f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f2a43a4-ba26-490f-a78e-0786fb1ae03f
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f2a43a4-ba26-490f-a78e-0786fb1ae03f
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-3f2a43a4-ba26-490f-a78e-0786fb1ae03f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ff469566-d03a-4a5f-b8a2-4275fd6bc0d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff469566-d03a-4a5f-b8a2-4275fd6bc0d0
Content-Type: application/json

--- request body ---
{"handle":"qa-d703253af447","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff469566-d03a-4a5f-b8a2-4275fd6bc0d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f5da0b8f-83c8-4eed-bd32-316a342e4e70"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a1b31f43-c5dc-4a04-97fb-88c788eed9d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1b31f43-c5dc-4a04-97fb-88c788eed9d2
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a1b31f43-c5dc-4a04-97fb-88c788eed9d2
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
correlation: qa-5aebba52-82ba-49b9-81e1-3c3c65b19211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5aebba52-82ba-49b9-81e1-3c3c65b19211
Content-Type: application/json

--- request body ---
{"handle":"qa-d703253af447","password":"****"}

--- response: 401 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5aebba52-82ba-49b9-81e1-3c3c65b19211
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5aebba52-82ba-49b9-81e1-3c3c65b19211"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-60d6a639-4fe8-4172-82cb-2ff33f81e359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60d6a639-4fe8-4172-82cb-2ff33f81e359
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-60d6a639-4fe8-4172-82cb-2ff33f81e359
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
correlation: qa-706e55e0-de87-44a9-afcf-741085660005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-706e55e0-de87-44a9-afcf-741085660005
Content-Type: application/json

--- request body ---
{"handle":"qa-d3f79425a034","password":"****"}

--- response: 401 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-706e55e0-de87-44a9-afcf-741085660005
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-706e55e0-de87-44a9-afcf-741085660005"}
```
