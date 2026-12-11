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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-b7a7a50a-5a6f-4cff-8764-758b966071f1` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-5c1f41cd-e1af-4ff3-9db0-b2363ae17ff8` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-92057c0b-0e52-483f-968a-9ee695bcfd66` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-3379aca4-82b1-4630-9d4b-302b5e7c5dca` |
| 5 | `POST /v1/credits/purchases` | 415 | 13 | `qa-5c8367d2-e188-4315-94bd-0e05796df973` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-f306cc7d-556d-490d-999f-0fc3b3a641bc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-55bde9bf-5b81-465f-b3eb-bd1dc7462bf5` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-a69d20e0-6ce2-4604-ab00-50d16a3a7b8e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-1a67c8c7-04bd-42eb-8b7d-6f8bd272e92f` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-c86d70b1-a5ea-4a7d-9bf0-7d182a84e491` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b7a7a50a-5a6f-4cff-8764-758b966071f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7a7a50a-5a6f-4cff-8764-758b966071f1
Content-Type: application/json

--- request body ---
{"handle":"qa-12133ff58b0e","displayName":"QA 12133ff58b0e","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7a7a50a-5a6f-4cff-8764-758b966071f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Location: /v1/accounts/qa-12133ff58b0e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bb27504a-429d-4b9f-9aef-f260a8d46402","handle":"qa-12133ff58b0e","displayName":"QA 12133ff58b0e","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.587681984Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5c1f41cd-e1af-4ff3-9db0-b2363ae17ff8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c1f41cd-e1af-4ff3-9db0-b2363ae17ff8
Content-Type: application/json

--- request body ---
{"handle":"qa-125c5f3ce9f7","displayName":"QA 125c5f3ce9f7","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c1f41cd-e1af-4ff3-9db0-b2363ae17ff8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Location: /v1/accounts/qa-125c5f3ce9f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_614a8400-3aff-4b3c-aa34-d0ca98a47abb","handle":"qa-125c5f3ce9f7","displayName":"QA 125c5f3ce9f7","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.623077552Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-92057c0b-0e52-483f-968a-9ee695bcfd66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92057c0b-0e52-483f-968a-9ee695bcfd66
Content-Type: application/json

--- request body ---
{"handle":"qa-12133ff58b0e","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-92057c0b-0e52-483f-968a-9ee695bcfd66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb27504a-429d-4b9f-9aef-f260a8d46402"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3379aca4-82b1-4630-9d4b-302b5e7c5dca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3379aca4-82b1-4630-9d4b-302b5e7c5dca
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-125c5f3ce9f7","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3379aca4-82b1-4630-9d4b-302b5e7c5dca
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
Location: /v1/conversations/cnv_7ef17c05-614e-4891-9f98-bbac6ca9697d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7ef17c05-614e-4891-9f98-bbac6ca9697d","subject":"Error contract","status":"open","region":"eu","participants":["qa-12133ff58b0e","qa-125c5f3ce9f7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.701739798Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5c8367d2-e188-4315-94bd-0e05796df973

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2b12e1ba77d649198beded579d4dbc59
X-Correlation-Id: qa-5c8367d2-e188-4315-94bd-0e05796df973
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c8367d2-e188-4315-94bd-0e05796df973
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-5c8367d2-e188-4315-94bd-0e05796df973"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f306cc7d-556d-490d-999f-0fc3b3a641bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f306cc7d-556d-490d-999f-0fc3b3a641bc
Content-Type: application/json

--- request body ---
{"handle":"qa-125c5f3ce9f7","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f306cc7d-556d-490d-999f-0fc3b3a641bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_614a8400-3aff-4b3c-aa34-d0ca98a47abb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55bde9bf-5b81-465f-b3eb-bd1dc7462bf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55bde9bf-5b81-465f-b3eb-bd1dc7462bf5
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-55bde9bf-5b81-465f-b3eb-bd1dc7462bf5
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
correlation: qa-a69d20e0-6ce2-4604-ab00-50d16a3a7b8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a69d20e0-6ce2-4604-ab00-50d16a3a7b8e
Content-Type: application/json

--- request body ---
{"handle":"qa-125c5f3ce9f7","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a69d20e0-6ce2-4604-ab00-50d16a3a7b8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a69d20e0-6ce2-4604-ab00-50d16a3a7b8e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a67c8c7-04bd-42eb-8b7d-6f8bd272e92f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a67c8c7-04bd-42eb-8b7d-6f8bd272e92f
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a67c8c7-04bd-42eb-8b7d-6f8bd272e92f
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
correlation: qa-c86d70b1-a5ea-4a7d-9bf0-7d182a84e491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c86d70b1-a5ea-4a7d-9bf0-7d182a84e491
Content-Type: application/json

--- request body ---
{"handle":"qa-12133ff58b0e","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c86d70b1-a5ea-4a7d-9bf0-7d182a84e491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c86d70b1-a5ea-4a7d-9bf0-7d182a84e491"}
```
