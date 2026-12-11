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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-6cf528ca-8659-4eac-955f-0f32e25446dc` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-20a573e4-30db-4d73-a441-941afe76b86b` |
| 3 | `POST /v1/credits/purchases` | 400 | 17 | `qa-93c22a43-a6ce-46e0-ace7-c9aa1da7a13b` |
| 4 | `GET /v1/credits/balance` | 200 | 13 | `qa-948aee43-5e29-4541-8740-b0982f77c651` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e6795e0e-a041-4b13-aaad-ddbcb05cb758` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-fdb72535-2fa8-416d-9ce5-59f9ce336440` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6cf528ca-8659-4eac-955f-0f32e25446dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cf528ca-8659-4eac-955f-0f32e25446dc
Content-Type: application/json

--- request body ---
{"handle":"qa-b16fda3501da","displayName":"QA b16fda3501da","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cf528ca-8659-4eac-955f-0f32e25446dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-b16fda3501da
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ea114916-904b-4c8a-b25d-7621188681da","handle":"qa-b16fda3501da","displayName":"QA b16fda3501da","region":"eu","role":"user","createdAt":"2026-12-07T11:44:43.763445576Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-20a573e4-30db-4d73-a441-941afe76b86b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20a573e4-30db-4d73-a441-941afe76b86b
Content-Type: application/json

--- request body ---
{"handle":"qa-b16fda3501da","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-20a573e4-30db-4d73-a441-941afe76b86b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ea114916-904b-4c8a-b25d-7621188681da"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-93c22a43-a6ce-46e0-ace7-c9aa1da7a13b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c22a43-a6ce-46e0-ace7-c9aa1da7a13b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93c22a43-a6ce-46e0-ace7-c9aa1da7a13b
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-93c22a43-a6ce-46e0-ace7-c9aa1da7a13b"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-948aee43-5e29-4541-8740-b0982f77c651

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-948aee43-5e29-4541-8740-b0982f77c651
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-948aee43-5e29-4541-8740-b0982f77c651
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

{"balance":5,"currency":"credits","accountId":"acc_ea114916-904b-4c8a-b25d-7621188681da"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e6795e0e-a041-4b13-aaad-ddbcb05cb758

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6795e0e-a041-4b13-aaad-ddbcb05cb758
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e6795e0e-a041-4b13-aaad-ddbcb05cb758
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
correlation: qa-fdb72535-2fa8-416d-9ce5-59f9ce336440

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdb72535-2fa8-416d-9ce5-59f9ce336440
Content-Type: application/json

--- request body ---
{"handle":"qa-b16fda3501da","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fdb72535-2fa8-416d-9ce5-59f9ce336440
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fdb72535-2fa8-416d-9ce5-59f9ce336440"}
```
