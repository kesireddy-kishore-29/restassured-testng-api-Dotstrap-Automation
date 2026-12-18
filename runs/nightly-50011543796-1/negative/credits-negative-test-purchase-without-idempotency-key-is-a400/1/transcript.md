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
| 1 | `POST /v1/accounts` | 201 | 374 | `qa-f784e96e-e35f-4d88-abed-f5b245d300f6` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-6bd873e1-c08c-429f-9984-3cfdd37d9bd6` |
| 3 | `POST /v1/credits/purchases` | 400 | 39 | `qa-8f1fd53b-bb80-4fd5-9500-29d9e2171f92` |
| 4 | `GET /v1/credits/balance` | 200 | 11 | `qa-62704095-93a7-42b5-8564-7cdafea20d99` |
| 5 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-95e79924-13bc-4602-b972-938d00e7a1a4` |
| 6 | `POST /v1/auth/token` | 401 | 15 | `qa-f3b05d7e-3493-43ce-bee7-ca2b874f8736` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f784e96e-e35f-4d88-abed-f5b245d300f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f784e96e-e35f-4d88-abed-f5b245d300f6
Content-Type: application/json

--- request body ---
{"handle":"qa-f8bd60f6daf6","displayName":"QA f8bd60f6daf6","password":"****","region":"eu"}

--- response: 201 in 374 ms ---
Date: Thu, 17 Dec 2026 08:35:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f784e96e-e35f-4d88-abed-f5b245d300f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-f8bd60f6daf6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3aa4c52-fc8b-4685-b991-f1c2b64aef1b","handle":"qa-f8bd60f6daf6","displayName":"QA f8bd60f6daf6","region":"eu","role":"user","createdAt":"2026-12-17T08:35:43.779779635Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6bd873e1-c08c-429f-9984-3cfdd37d9bd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bd873e1-c08c-429f-9984-3cfdd37d9bd6
Content-Type: application/json

--- request body ---
{"handle":"qa-f8bd60f6daf6","password":"****"}

--- response: 200 in 64 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bd873e1-c08c-429f-9984-3cfdd37d9bd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3aa4c52-fc8b-4685-b991-f1c2b64aef1b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8f1fd53b-bb80-4fd5-9500-29d9e2171f92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f1fd53b-bb80-4fd5-9500-29d9e2171f92
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f1fd53b-bb80-4fd5-9500-29d9e2171f92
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-8f1fd53b-bb80-4fd5-9500-29d9e2171f92"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-62704095-93a7-42b5-8564-7cdafea20d99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62704095-93a7-42b5-8564-7cdafea20d99
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-62704095-93a7-42b5-8564-7cdafea20d99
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

{"balance":5,"currency":"credits","accountId":"acc_d3aa4c52-fc8b-4685-b991-f1c2b64aef1b"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95e79924-13bc-4602-b972-938d00e7a1a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95e79924-13bc-4602-b972-938d00e7a1a4
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95e79924-13bc-4602-b972-938d00e7a1a4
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
correlation: qa-f3b05d7e-3493-43ce-bee7-ca2b874f8736

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3b05d7e-3493-43ce-bee7-ca2b874f8736
Content-Type: application/json

--- request body ---
{"handle":"qa-f8bd60f6daf6","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3b05d7e-3493-43ce-bee7-ca2b874f8736
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3b05d7e-3493-43ce-bee7-ca2b874f8736"}
```
