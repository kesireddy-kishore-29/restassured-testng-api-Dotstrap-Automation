# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-c24c1208-1730-4ebd-8d63-8bed4c93d926` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-fe779328-e436-4011-91db-22765a5b49f2` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-02f83a87-43ec-4b86-ada0-9738ea89980e` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-021587d7-346b-422e-b8d9-76c03db0f8b7` |
| 5 | `GET /v1/credits/balance` | 503 | 36 | `qa-63ede6c3-a952-4c31-8ffe-8ccbc9bb6e01` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-b0ad1d7c-d7b8-4658-86ee-162bf31d1e83` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d2a4eb24-e06a-420f-8456-e2f9c8868cba` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-017233ac-1f52-4ff2-adfa-c7c8d765dbee` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-31aeec48-c235-4173-85a0-2e9c1c79dde0` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-c62817b6-7db6-4ec4-a6be-813bfa20e634` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c24c1208-1730-4ebd-8d63-8bed4c93d926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c24c1208-1730-4ebd-8d63-8bed4c93d926
Content-Type: application/json

--- request body ---
{"handle":"qa-91a77b53e518","displayName":"QA 91a77b53e518","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c24c1208-1730-4ebd-8d63-8bed4c93d926
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Location: /v1/accounts/qa-91a77b53e518
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ded2604a-baf9-49b9-8988-c17730e0a6e6","handle":"qa-91a77b53e518","displayName":"QA 91a77b53e518","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.992852717Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fe779328-e436-4011-91db-22765a5b49f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe779328-e436-4011-91db-22765a5b49f2
Content-Type: application/json

--- request body ---
{"handle":"qa-775d43a2630c","displayName":"QA 775d43a2630c","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe779328-e436-4011-91db-22765a5b49f2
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
Location: /v1/accounts/qa-775d43a2630c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddb24272-a294-4ad4-80b2-d2c4c8bf3c6e","handle":"qa-775d43a2630c","displayName":"QA 775d43a2630c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.024650898Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-02f83a87-43ec-4b86-ada0-9738ea89980e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02f83a87-43ec-4b86-ada0-9738ea89980e
Content-Type: application/json

--- request body ---
{"handle":"qa-91a77b53e518","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-02f83a87-43ec-4b86-ada0-9738ea89980e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ded2604a-baf9-49b9-8988-c17730e0a6e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-021587d7-346b-422e-b8d9-76c03db0f8b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-021587d7-346b-422e-b8d9-76c03db0f8b7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-775d43a2630c","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-021587d7-346b-422e-b8d9-76c03db0f8b7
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
Location: /v1/conversations/cnv_fd6e6aca-ec47-40aa-89f5-3a898613d2e9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fd6e6aca-ec47-40aa-89f5-3a898613d2e9","subject":"Error contract","status":"open","region":"eu","participants":["qa-91a77b53e518","qa-775d43a2630c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.092401496Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-63ede6c3-a952-4c31-8ffe-8ccbc9bb6e01

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f28b5a62-8ecb-4b85-b0da-71bac52fdf82
X-Correlation-Id: qa-63ede6c3-a952-4c31-8ffe-8ccbc9bb6e01
Content-Type: application/json

--- response: 503 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63ede6c3-a952-4c31-8ffe-8ccbc9bb6e01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-63ede6c3-a952-4c31-8ffe-8ccbc9bb6e01"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b0ad1d7c-d7b8-4658-86ee-162bf31d1e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0ad1d7c-d7b8-4658-86ee-162bf31d1e83
Content-Type: application/json

--- request body ---
{"handle":"qa-775d43a2630c","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0ad1d7c-d7b8-4658-86ee-162bf31d1e83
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddb24272-a294-4ad4-80b2-d2c4c8bf3c6e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d2a4eb24-e06a-420f-8456-e2f9c8868cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2a4eb24-e06a-420f-8456-e2f9c8868cba
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d2a4eb24-e06a-420f-8456-e2f9c8868cba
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
correlation: qa-017233ac-1f52-4ff2-adfa-c7c8d765dbee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-017233ac-1f52-4ff2-adfa-c7c8d765dbee
Content-Type: application/json

--- request body ---
{"handle":"qa-775d43a2630c","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-017233ac-1f52-4ff2-adfa-c7c8d765dbee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-017233ac-1f52-4ff2-adfa-c7c8d765dbee"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31aeec48-c235-4173-85a0-2e9c1c79dde0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31aeec48-c235-4173-85a0-2e9c1c79dde0
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31aeec48-c235-4173-85a0-2e9c1c79dde0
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
correlation: qa-c62817b6-7db6-4ec4-a6be-813bfa20e634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c62817b6-7db6-4ec4-a6be-813bfa20e634
Content-Type: application/json

--- request body ---
{"handle":"qa-91a77b53e518","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c62817b6-7db6-4ec4-a6be-813bfa20e634
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c62817b6-7db6-4ec4-a6be-813bfa20e634"}
```
