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
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-63b0047f-6824-4e4e-a0af-f84b34d7e600` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-efcbeeb6-33eb-4e28-bed4-16b96fe4f8af` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-e7b8bac3-d372-44ff-9edd-5cc2dd20c360` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-89109b48-f734-4b94-8530-6835bbf1fb5e` |
| 5 | `GET /v1/credits/balance` | 503 | 31 | `qa-43cef661-5fb5-4994-8ed1-2cf31c4cb29d` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-4662db74-79af-4226-a601-4cfcb0b6f1cf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-1b5638cb-e8a2-433c-9081-87a3c14fb4fa` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-b4c518ed-338a-4640-85d9-964bacd225fd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-5c17da08-2b46-4999-9789-d9bf983d82b2` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-6daa0823-a9bc-473a-a808-e671527dc3f3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63b0047f-6824-4e4e-a0af-f84b34d7e600

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63b0047f-6824-4e4e-a0af-f84b34d7e600
Content-Type: application/json

--- request body ---
{"handle":"qa-2652426261fe","displayName":"QA 2652426261fe","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-63b0047f-6824-4e4e-a0af-f84b34d7e600
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Location: /v1/accounts/qa-2652426261fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3c0f138-bf26-4838-9d6d-b6188396eec2","handle":"qa-2652426261fe","displayName":"QA 2652426261fe","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.373296457Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-efcbeeb6-33eb-4e28-bed4-16b96fe4f8af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efcbeeb6-33eb-4e28-bed4-16b96fe4f8af
Content-Type: application/json

--- request body ---
{"handle":"qa-9357202d3508","displayName":"QA 9357202d3508","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-efcbeeb6-33eb-4e28-bed4-16b96fe4f8af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Location: /v1/accounts/qa-9357202d3508
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bc9f4d13-b317-4696-94f6-4b55dff62f2c","handle":"qa-9357202d3508","displayName":"QA 9357202d3508","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.468160683Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e7b8bac3-d372-44ff-9edd-5cc2dd20c360

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7b8bac3-d372-44ff-9edd-5cc2dd20c360
Content-Type: application/json

--- request body ---
{"handle":"qa-2652426261fe","password":"****"}

--- response: 200 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7b8bac3-d372-44ff-9edd-5cc2dd20c360
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3c0f138-bf26-4838-9d6d-b6188396eec2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-89109b48-f734-4b94-8530-6835bbf1fb5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89109b48-f734-4b94-8530-6835bbf1fb5e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9357202d3508","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-89109b48-f734-4b94-8530-6835bbf1fb5e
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
Location: /v1/conversations/cnv_cb1169a7-f027-4000-9c49-9a3f1f1d1ec0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cb1169a7-f027-4000-9c49-9a3f1f1d1ec0","subject":"Error contract","status":"open","region":"eu","participants":["qa-2652426261fe","qa-9357202d3508"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.550603093Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-43cef661-5fb5-4994-8ed1-2cf31c4cb29d

--- request headers ---
Accept: application/json
X-Fault-Key: 1aa59b0a-7f2a-41e8-8724-ff2340947cbc
X-Fault: unavailable-once
X-Correlation-Id: qa-43cef661-5fb5-4994-8ed1-2cf31c4cb29d
Content-Type: application/json

--- response: 503 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43cef661-5fb5-4994-8ed1-2cf31c4cb29d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-43cef661-5fb5-4994-8ed1-2cf31c4cb29d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4662db74-79af-4226-a601-4cfcb0b6f1cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4662db74-79af-4226-a601-4cfcb0b6f1cf
Content-Type: application/json

--- request body ---
{"handle":"qa-9357202d3508","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4662db74-79af-4226-a601-4cfcb0b6f1cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc9f4d13-b317-4696-94f6-4b55dff62f2c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1b5638cb-e8a2-433c-9081-87a3c14fb4fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b5638cb-e8a2-433c-9081-87a3c14fb4fa
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1b5638cb-e8a2-433c-9081-87a3c14fb4fa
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
correlation: qa-b4c518ed-338a-4640-85d9-964bacd225fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4c518ed-338a-4640-85d9-964bacd225fd
Content-Type: application/json

--- request body ---
{"handle":"qa-9357202d3508","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4c518ed-338a-4640-85d9-964bacd225fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4c518ed-338a-4640-85d9-964bacd225fd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5c17da08-2b46-4999-9789-d9bf983d82b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c17da08-2b46-4999-9789-d9bf983d82b2
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5c17da08-2b46-4999-9789-d9bf983d82b2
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
correlation: qa-6daa0823-a9bc-473a-a808-e671527dc3f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6daa0823-a9bc-473a-a808-e671527dc3f3
Content-Type: application/json

--- request body ---
{"handle":"qa-2652426261fe","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6daa0823-a9bc-473a-a808-e671527dc3f3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6daa0823-a9bc-473a-a808-e671527dc3f3"}
```
