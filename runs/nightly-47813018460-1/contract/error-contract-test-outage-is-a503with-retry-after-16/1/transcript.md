# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-7bb36098-e748-410b-9da1-27beb201095b` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-b34664cf-2550-4b04-acf3-4c006c542285` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-92540a79-4776-427d-930c-ae28413c639a` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-957dd6d4-3edf-44cf-b2d2-dda7f19ac647` |
| 5 | `GET /v1/admin/stats` | 503 | 12 | `qa-8f74442e-5aba-4b1a-b018-e07e05947de2` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-ecc23e25-1afd-4d92-953a-85a4374a75f6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-88fa8ce3-25fa-439d-8b33-4a9bc9ea97db` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-d97eda08-9443-495f-978c-a2a7de438bd3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-38aa77f6-2d50-4330-9cd8-1f3664079c3d` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-0e1439c0-8129-47d0-99c1-9604b5d090e5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7bb36098-e748-410b-9da1-27beb201095b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bb36098-e748-410b-9da1-27beb201095b
Content-Type: application/json

--- request body ---
{"handle":"qa-bae19ecdc5bf","displayName":"QA bae19ecdc5bf","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bb36098-e748-410b-9da1-27beb201095b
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
Location: /v1/accounts/qa-bae19ecdc5bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_044a160b-bcbe-4098-b739-6261f76157aa","handle":"qa-bae19ecdc5bf","displayName":"QA bae19ecdc5bf","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.626855712Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b34664cf-2550-4b04-acf3-4c006c542285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b34664cf-2550-4b04-acf3-4c006c542285
Content-Type: application/json

--- request body ---
{"handle":"qa-85e4dec300e4","displayName":"QA 85e4dec300e4","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b34664cf-2550-4b04-acf3-4c006c542285
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Location: /v1/accounts/qa-85e4dec300e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_259510cf-a6a1-4b29-bcfa-bde1320ad95d","handle":"qa-85e4dec300e4","displayName":"QA 85e4dec300e4","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.670970179Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-92540a79-4776-427d-930c-ae28413c639a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92540a79-4776-427d-930c-ae28413c639a
Content-Type: application/json

--- request body ---
{"handle":"qa-bae19ecdc5bf","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-92540a79-4776-427d-930c-ae28413c639a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_044a160b-bcbe-4098-b739-6261f76157aa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-957dd6d4-3edf-44cf-b2d2-dda7f19ac647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-957dd6d4-3edf-44cf-b2d2-dda7f19ac647
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-85e4dec300e4","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-957dd6d4-3edf-44cf-b2d2-dda7f19ac647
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
Location: /v1/conversations/cnv_93cfe163-72c5-4b9a-967d-1876607c7a8e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_93cfe163-72c5-4b9a-967d-1876607c7a8e","subject":"Error contract","status":"open","region":"eu","participants":["qa-bae19ecdc5bf","qa-85e4dec300e4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.769329619Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-8f74442e-5aba-4b1a-b018-e07e05947de2

--- request headers ---
Accept: application/json
X-Fault-Key: 0abfcff5-52eb-47e8-bb14-7b596360536f
X-Fault: unavailable-once
X-Correlation-Id: qa-8f74442e-5aba-4b1a-b018-e07e05947de2
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f74442e-5aba-4b1a-b018-e07e05947de2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-8f74442e-5aba-4b1a-b018-e07e05947de2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ecc23e25-1afd-4d92-953a-85a4374a75f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc23e25-1afd-4d92-953a-85a4374a75f6
Content-Type: application/json

--- request body ---
{"handle":"qa-85e4dec300e4","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecc23e25-1afd-4d92-953a-85a4374a75f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_259510cf-a6a1-4b29-bcfa-bde1320ad95d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-88fa8ce3-25fa-439d-8b33-4a9bc9ea97db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88fa8ce3-25fa-439d-8b33-4a9bc9ea97db
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-88fa8ce3-25fa-439d-8b33-4a9bc9ea97db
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
correlation: qa-d97eda08-9443-495f-978c-a2a7de438bd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d97eda08-9443-495f-978c-a2a7de438bd3
Content-Type: application/json

--- request body ---
{"handle":"qa-85e4dec300e4","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d97eda08-9443-495f-978c-a2a7de438bd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d97eda08-9443-495f-978c-a2a7de438bd3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38aa77f6-2d50-4330-9cd8-1f3664079c3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38aa77f6-2d50-4330-9cd8-1f3664079c3d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38aa77f6-2d50-4330-9cd8-1f3664079c3d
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
correlation: qa-0e1439c0-8129-47d0-99c1-9604b5d090e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e1439c0-8129-47d0-99c1-9604b5d090e5
Content-Type: application/json

--- request body ---
{"handle":"qa-bae19ecdc5bf","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e1439c0-8129-47d0-99c1-9604b5d090e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e1439c0-8129-47d0-99c1-9604b5d090e5"}
```
