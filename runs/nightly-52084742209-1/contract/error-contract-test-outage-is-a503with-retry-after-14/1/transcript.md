# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-19932618-156e-4381-9d4e-c9d146678079` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-92880a02-a137-44dd-8ed9-e8f54325f275` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-b8d8fb6a-a151-4f71-a5f9-1429490705ae` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-dbd83977-04b7-48cb-b48f-63ff8adb0958` |
| 5 | `GET /v1/credits/ledger` | 503 | 16 | `qa-172c5fdf-1639-4b8b-a5e1-4447b1995a00` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-187e0368-066f-490b-b001-e4aa352dc0ec` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0f74f42f-3bdc-467f-8bea-11f18b2678a7` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-c0195c09-f971-4537-ada0-5eaf36292c22` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-30dece5a-ada4-4f47-95b5-2e26ae01f262` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-b5051d50-27db-4a8b-a49c-e696cf35ae42` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-19932618-156e-4381-9d4e-c9d146678079

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19932618-156e-4381-9d4e-c9d146678079
Content-Type: application/json

--- request body ---
{"handle":"qa-b817cc0412ac","displayName":"QA b817cc0412ac","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-19932618-156e-4381-9d4e-c9d146678079
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Location: /v1/accounts/qa-b817cc0412ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ad174369-1d50-4752-b964-b7c83b973601","handle":"qa-b817cc0412ac","displayName":"QA b817cc0412ac","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.295970319Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-92880a02-a137-44dd-8ed9-e8f54325f275

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92880a02-a137-44dd-8ed9-e8f54325f275
Content-Type: application/json

--- request body ---
{"handle":"qa-1f576d888ed5","displayName":"QA 1f576d888ed5","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-92880a02-a137-44dd-8ed9-e8f54325f275
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Location: /v1/accounts/qa-1f576d888ed5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bc4aa22f-3682-4c3f-920d-5deb691b5bad","handle":"qa-1f576d888ed5","displayName":"QA 1f576d888ed5","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.324621841Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b8d8fb6a-a151-4f71-a5f9-1429490705ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8d8fb6a-a151-4f71-a5f9-1429490705ae
Content-Type: application/json

--- request body ---
{"handle":"qa-b817cc0412ac","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8d8fb6a-a151-4f71-a5f9-1429490705ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ad174369-1d50-4752-b964-b7c83b973601"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dbd83977-04b7-48cb-b48f-63ff8adb0958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbd83977-04b7-48cb-b48f-63ff8adb0958
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1f576d888ed5","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbd83977-04b7-48cb-b48f-63ff8adb0958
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
Location: /v1/conversations/cnv_57dd261e-6e63-4c91-a75d-1cf7e072b445
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_57dd261e-6e63-4c91-a75d-1cf7e072b445","subject":"Error contract","status":"open","region":"eu","participants":["qa-b817cc0412ac","qa-1f576d888ed5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.383236220Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-172c5fdf-1639-4b8b-a5e1-4447b1995a00

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e35d2b9f-8c14-49da-896a-1e1766e87ef7
X-Correlation-Id: qa-172c5fdf-1639-4b8b-a5e1-4447b1995a00
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-172c5fdf-1639-4b8b-a5e1-4447b1995a00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-172c5fdf-1639-4b8b-a5e1-4447b1995a00"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-187e0368-066f-490b-b001-e4aa352dc0ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-187e0368-066f-490b-b001-e4aa352dc0ec
Content-Type: application/json

--- request body ---
{"handle":"qa-1f576d888ed5","password":"****"}

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-187e0368-066f-490b-b001-e4aa352dc0ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc4aa22f-3682-4c3f-920d-5deb691b5bad"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f74f42f-3bdc-467f-8bea-11f18b2678a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f74f42f-3bdc-467f-8bea-11f18b2678a7
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f74f42f-3bdc-467f-8bea-11f18b2678a7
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
correlation: qa-c0195c09-f971-4537-ada0-5eaf36292c22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0195c09-f971-4537-ada0-5eaf36292c22
Content-Type: application/json

--- request body ---
{"handle":"qa-1f576d888ed5","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0195c09-f971-4537-ada0-5eaf36292c22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0195c09-f971-4537-ada0-5eaf36292c22"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30dece5a-ada4-4f47-95b5-2e26ae01f262

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30dece5a-ada4-4f47-95b5-2e26ae01f262
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30dece5a-ada4-4f47-95b5-2e26ae01f262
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
correlation: qa-b5051d50-27db-4a8b-a49c-e696cf35ae42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5051d50-27db-4a8b-a49c-e696cf35ae42
Content-Type: application/json

--- request body ---
{"handle":"qa-b817cc0412ac","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5051d50-27db-4a8b-a49c-e696cf35ae42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5051d50-27db-4a8b-a49c-e696cf35ae42"}
```
