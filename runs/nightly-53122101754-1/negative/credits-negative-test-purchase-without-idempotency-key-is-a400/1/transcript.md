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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-4fc25f51-2fb0-4d2a-b9c3-9020da172016` |
| 2 | `POST /v1/auth/token` | 200 | 30 | `qa-4c23eae3-67b1-495b-b876-90a4b85dcd3f` |
| 3 | `POST /v1/credits/purchases` | 400 | 8 | `qa-a9b43487-5b5f-408b-8513-44840515676c` |
| 4 | `GET /v1/credits/balance` | 200 | 5 | `qa-d53bb50c-9e16-4f63-9103-d787b02a8c31` |
| 5 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-72107a5b-b470-45bf-af61-4762bc647f5f` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-e04a4dea-5081-4004-b596-84dc55ed9d26` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4fc25f51-2fb0-4d2a-b9c3-9020da172016

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fc25f51-2fb0-4d2a-b9c3-9020da172016
Content-Type: application/json

--- request body ---
{"handle":"qa-243f68192603","displayName":"QA 243f68192603","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fc25f51-2fb0-4d2a-b9c3-9020da172016
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-243f68192603
X-Served-Region: eu
Content-Length: 181

{"id":"acc_51ad9cbd-f114-4cf6-84bc-7076268fa618","handle":"qa-243f68192603","displayName":"QA 243f68192603","region":"eu","role":"user","createdAt":"2027-01-01T09:55:07.900866438Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4c23eae3-67b1-495b-b876-90a4b85dcd3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c23eae3-67b1-495b-b876-90a4b85dcd3f
Content-Type: application/json

--- request body ---
{"handle":"qa-243f68192603","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c23eae3-67b1-495b-b876-90a4b85dcd3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_51ad9cbd-f114-4cf6-84bc-7076268fa618"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a9b43487-5b5f-408b-8513-44840515676c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9b43487-5b5f-408b-8513-44840515676c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9b43487-5b5f-408b-8513-44840515676c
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-a9b43487-5b5f-408b-8513-44840515676c"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-d53bb50c-9e16-4f63-9103-d787b02a8c31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d53bb50c-9e16-4f63-9103-d787b02a8c31
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d53bb50c-9e16-4f63-9103-d787b02a8c31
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

{"balance":5,"currency":"credits","accountId":"acc_51ad9cbd-f114-4cf6-84bc-7076268fa618"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72107a5b-b470-45bf-af61-4762bc647f5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72107a5b-b470-45bf-af61-4762bc647f5f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72107a5b-b470-45bf-af61-4762bc647f5f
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
correlation: qa-e04a4dea-5081-4004-b596-84dc55ed9d26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e04a4dea-5081-4004-b596-84dc55ed9d26
Content-Type: application/json

--- request body ---
{"handle":"qa-243f68192603","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e04a4dea-5081-4004-b596-84dc55ed9d26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e04a4dea-5081-4004-b596-84dc55ed9d26"}
```
