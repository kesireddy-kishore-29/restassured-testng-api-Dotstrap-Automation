# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-50377997-f3e5-46f7-a31f-cb31dd9d1476` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-0066c6b6-5983-4948-b96b-4458495d6072` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-4ee6f9f9-001c-4c9e-90c5-e767fd111d30` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-c934ebd9-f7fc-4824-8f4b-22f49f09db6d` |
| 5 | `POST /v1/conversations` | 400 | 11 | `qa-ec5c77bf-307a-49d6-b611-31540faa1f10` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-0299b882-fbeb-4fc7-92cf-2e9ae7b7994a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f93a989b-b559-4ee6-a825-f2f38cc0edcf` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-779a0f0a-5057-4c5e-8e84-58c35208db04` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f25d2e20-2c47-40ec-9ca8-a003c17ddc77` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-296c8dbd-b3d2-41bb-93f0-84787ce757a1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-50377997-f3e5-46f7-a31f-cb31dd9d1476

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50377997-f3e5-46f7-a31f-cb31dd9d1476
Content-Type: application/json

--- request body ---
{"handle":"qa-20b01e5b561d","displayName":"QA 20b01e5b561d","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-50377997-f3e5-46f7-a31f-cb31dd9d1476
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Location: /v1/accounts/qa-20b01e5b561d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eff61590-cb24-47ed-9b59-5b092ff48a10","handle":"qa-20b01e5b561d","displayName":"QA 20b01e5b561d","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.052544137Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0066c6b6-5983-4948-b96b-4458495d6072

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0066c6b6-5983-4948-b96b-4458495d6072
Content-Type: application/json

--- request body ---
{"handle":"qa-f7cd74d62f06","displayName":"QA f7cd74d62f06","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0066c6b6-5983-4948-b96b-4458495d6072
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Location: /v1/accounts/qa-f7cd74d62f06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2d3ead36-2d67-430b-bbe1-fc4da033e970","handle":"qa-f7cd74d62f06","displayName":"QA f7cd74d62f06","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.106275105Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4ee6f9f9-001c-4c9e-90c5-e767fd111d30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ee6f9f9-001c-4c9e-90c5-e767fd111d30
Content-Type: application/json

--- request body ---
{"handle":"qa-20b01e5b561d","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ee6f9f9-001c-4c9e-90c5-e767fd111d30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eff61590-cb24-47ed-9b59-5b092ff48a10"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c934ebd9-f7fc-4824-8f4b-22f49f09db6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c934ebd9-f7fc-4824-8f4b-22f49f09db6d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f7cd74d62f06","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c934ebd9-f7fc-4824-8f4b-22f49f09db6d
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
Location: /v1/conversations/cnv_258db088-a9b4-40d4-8370-53dcaa405902
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_258db088-a9b4-40d4-8370-53dcaa405902","subject":"Error contract","status":"open","region":"eu","participants":["qa-20b01e5b561d","qa-f7cd74d62f06"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.154888970Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ec5c77bf-307a-49d6-b611-31540faa1f10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec5c77bf-307a-49d6-b611-31540faa1f10
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec5c77bf-307a-49d6-b611-31540faa1f10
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-ec5c77bf-307a-49d6-b611-31540faa1f10"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0299b882-fbeb-4fc7-92cf-2e9ae7b7994a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0299b882-fbeb-4fc7-92cf-2e9ae7b7994a
Content-Type: application/json

--- request body ---
{"handle":"qa-f7cd74d62f06","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0299b882-fbeb-4fc7-92cf-2e9ae7b7994a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2d3ead36-2d67-430b-bbe1-fc4da033e970"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f93a989b-b559-4ee6-a825-f2f38cc0edcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93a989b-b559-4ee6-a825-f2f38cc0edcf
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f93a989b-b559-4ee6-a825-f2f38cc0edcf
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
correlation: qa-779a0f0a-5057-4c5e-8e84-58c35208db04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-779a0f0a-5057-4c5e-8e84-58c35208db04
Content-Type: application/json

--- request body ---
{"handle":"qa-f7cd74d62f06","password":"****"}

--- response: 401 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-779a0f0a-5057-4c5e-8e84-58c35208db04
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-779a0f0a-5057-4c5e-8e84-58c35208db04"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f25d2e20-2c47-40ec-9ca8-a003c17ddc77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f25d2e20-2c47-40ec-9ca8-a003c17ddc77
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f25d2e20-2c47-40ec-9ca8-a003c17ddc77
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
correlation: qa-296c8dbd-b3d2-41bb-93f0-84787ce757a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-296c8dbd-b3d2-41bb-93f0-84787ce757a1
Content-Type: application/json

--- request body ---
{"handle":"qa-20b01e5b561d","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-296c8dbd-b3d2-41bb-93f0-84787ce757a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-296c8dbd-b3d2-41bb-93f0-84787ce757a1"}
```
