# Transcript: A purchase without an Idempotency-Key is refused with 400

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#purchaseWithoutIdempotencyKeyIsA400` |
| Features | FEAT-IDEMP-03, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-ff5642c3-c950-4476-bcfe-3e6f342a4102` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-7068cbab-a188-4f38-8d3b-547cd7f9165d` |
| 3 | `POST /v1/credits/purchases` | 400 | 19 | `qa-d490a97a-c715-4ae6-8b92-a66ce2bff7e1` |
| 4 | `GET /v1/credits/balance` | 200 | 14 | `qa-53638fd4-c96f-41e3-943b-ba7ce8156aea` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-23c17047-6f15-43a6-8d33-898bedc2cbde` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-65133247-31a1-4439-ae40-08e1a71cc575` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ff5642c3-c950-4476-bcfe-3e6f342a4102

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff5642c3-c950-4476-bcfe-3e6f342a4102
Content-Type: application/json

--- request body ---
{"handle":"qa-b7541bbb4176","displayName":"QA b7541bbb4176","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff5642c3-c950-4476-bcfe-3e6f342a4102
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-b7541bbb4176
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b2f9a7b-ce4d-473a-9213-dac0289d9a28","handle":"qa-b7541bbb4176","displayName":"QA b7541bbb4176","region":"eu","role":"user","createdAt":"2026-12-16T13:34:37.988731573Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7068cbab-a188-4f38-8d3b-547cd7f9165d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7068cbab-a188-4f38-8d3b-547cd7f9165d
Content-Type: application/json

--- request body ---
{"handle":"qa-b7541bbb4176","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-7068cbab-a188-4f38-8d3b-547cd7f9165d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b2f9a7b-ce4d-473a-9213-dac0289d9a28"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d490a97a-c715-4ae6-8b92-a66ce2bff7e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d490a97a-c715-4ae6-8b92-a66ce2bff7e1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 19 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d490a97a-c715-4ae6-8b92-a66ce2bff7e1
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
Content-Length: 319

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-d490a97a-c715-4ae6-8b92-a66ce2bff7e1"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-53638fd4-c96f-41e3-943b-ba7ce8156aea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53638fd4-c96f-41e3-943b-ba7ce8156aea
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-53638fd4-c96f-41e3-943b-ba7ce8156aea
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
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_0b2f9a7b-ce4d-473a-9213-dac0289d9a28"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23c17047-6f15-43a6-8d33-898bedc2cbde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23c17047-6f15-43a6-8d33-898bedc2cbde
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23c17047-6f15-43a6-8d33-898bedc2cbde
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-65133247-31a1-4439-ae40-08e1a71cc575

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65133247-31a1-4439-ae40-08e1a71cc575
Content-Type: application/json

--- request body ---
{"handle":"qa-b7541bbb4176","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65133247-31a1-4439-ae40-08e1a71cc575
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-65133247-31a1-4439-ae40-08e1a71cc575"}
```
