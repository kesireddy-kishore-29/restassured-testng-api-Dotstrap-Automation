# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-99a04994-771e-43b5-b72d-fa746dfe6776` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-60962313-a1db-410c-981a-7ab82c0c4e11` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-a8934232-d9c4-4cc0-91b2-914087f87c63` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-dabe5867-e995-4ba1-946c-2603c26f3358` |
| 5 | `POST /v1/credits/purchases` | 503 | 15 | `qa-a6b2cac6-7db7-43d5-991d-0e7c1194cebf` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-808acd2a-220b-4cfe-bbcc-abd286e26ba8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8afa5b16-65a8-40ff-b389-958392a4f253` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-d21c5c7c-366e-403d-9705-686787402e76` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-9b82d6d3-12bd-4878-8059-2c9bac50fd0d` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-d7958531-0ea8-4340-81ae-ca0b2392a983` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-99a04994-771e-43b5-b72d-fa746dfe6776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99a04994-771e-43b5-b72d-fa746dfe6776
Content-Type: application/json

--- request body ---
{"handle":"qa-e2e7cf894e2f","displayName":"QA e2e7cf894e2f","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-99a04994-771e-43b5-b72d-fa746dfe6776
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Location: /v1/accounts/qa-e2e7cf894e2f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8259fe87-53b3-4fc9-abb3-ce33304084c9","handle":"qa-e2e7cf894e2f","displayName":"QA e2e7cf894e2f","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.228175025Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-60962313-a1db-410c-981a-7ab82c0c4e11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60962313-a1db-410c-981a-7ab82c0c4e11
Content-Type: application/json

--- request body ---
{"handle":"qa-f4e3e0051f1b","displayName":"QA f4e3e0051f1b","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-60962313-a1db-410c-981a-7ab82c0c4e11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Location: /v1/accounts/qa-f4e3e0051f1b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7fe1d291-ff36-4520-bbf5-34ed45950b8f","handle":"qa-f4e3e0051f1b","displayName":"QA f4e3e0051f1b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.281074490Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a8934232-d9c4-4cc0-91b2-914087f87c63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8934232-d9c4-4cc0-91b2-914087f87c63
Content-Type: application/json

--- request body ---
{"handle":"qa-e2e7cf894e2f","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8934232-d9c4-4cc0-91b2-914087f87c63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8259fe87-53b3-4fc9-abb3-ce33304084c9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dabe5867-e995-4ba1-946c-2603c26f3358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dabe5867-e995-4ba1-946c-2603c26f3358
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f4e3e0051f1b","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-dabe5867-e995-4ba1-946c-2603c26f3358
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
Location: /v1/conversations/cnv_ff7fbbee-68d8-452b-a347-eb1df893ba63
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ff7fbbee-68d8-452b-a347-eb1df893ba63","subject":"Error contract","status":"open","region":"eu","participants":["qa-e2e7cf894e2f","qa-f4e3e0051f1b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.338054610Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a6b2cac6-7db7-43d5-991d-0e7c1194cebf

--- request headers ---
Accept: application/json
X-Fault-Key: cacd63ee-6c7c-4971-8d45-d1b4de315ea8
X-Fault: unavailable-once
Idempotency-Key: qa-b3edbd75a48743e2b70909b677f17c05
X-Correlation-Id: qa-a6b2cac6-7db7-43d5-991d-0e7c1194cebf
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6b2cac6-7db7-43d5-991d-0e7c1194cebf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-a6b2cac6-7db7-43d5-991d-0e7c1194cebf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-808acd2a-220b-4cfe-bbcc-abd286e26ba8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-808acd2a-220b-4cfe-bbcc-abd286e26ba8
Content-Type: application/json

--- request body ---
{"handle":"qa-f4e3e0051f1b","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-808acd2a-220b-4cfe-bbcc-abd286e26ba8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7fe1d291-ff36-4520-bbf5-34ed45950b8f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8afa5b16-65a8-40ff-b389-958392a4f253

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8afa5b16-65a8-40ff-b389-958392a4f253
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8afa5b16-65a8-40ff-b389-958392a4f253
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
correlation: qa-d21c5c7c-366e-403d-9705-686787402e76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d21c5c7c-366e-403d-9705-686787402e76
Content-Type: application/json

--- request body ---
{"handle":"qa-f4e3e0051f1b","password":"****"}

--- response: 401 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d21c5c7c-366e-403d-9705-686787402e76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d21c5c7c-366e-403d-9705-686787402e76"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b82d6d3-12bd-4878-8059-2c9bac50fd0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b82d6d3-12bd-4878-8059-2c9bac50fd0d
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b82d6d3-12bd-4878-8059-2c9bac50fd0d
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
correlation: qa-d7958531-0ea8-4340-81ae-ca0b2392a983

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7958531-0ea8-4340-81ae-ca0b2392a983
Content-Type: application/json

--- request body ---
{"handle":"qa-e2e7cf894e2f","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7958531-0ea8-4340-81ae-ca0b2392a983
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7958531-0ea8-4340-81ae-ca0b2392a983"}
```
