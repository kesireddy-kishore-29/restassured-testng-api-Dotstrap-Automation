# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 56 | `qa-88cdc1b7-763e-4818-b2dd-a005ddccd5e6` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-5a18ad96-4659-4feb-b0c1-1db0948265cf` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-362f1f55-41ce-4b7c-a16e-a52c1125e708` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-9aec26d4-1fdc-41b9-ae22-cbd2289369a4` |
| 5 | `GET /v1/conversations` | 503 | 12 | `qa-ff4790a9-8070-46bc-aba6-551e84aa3aa5` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-a0efd83e-835e-417c-9af5-657c8f612830` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5e1410a7-04c5-4eaa-9130-1f3acebdbaad` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-44e517d9-6f15-4613-a47d-be9ac481cd65` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-e7c271bc-1f87-45b3-8e28-58701626e020` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-256b4ae1-218b-4444-b7c2-798842f42000` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-88cdc1b7-763e-4818-b2dd-a005ddccd5e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88cdc1b7-763e-4818-b2dd-a005ddccd5e6
Content-Type: application/json

--- request body ---
{"handle":"qa-fb1648425029","displayName":"QA fb1648425029","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-88cdc1b7-763e-4818-b2dd-a005ddccd5e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-fb1648425029
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2412e9c1-0607-4739-b0f5-eef34b29b494","handle":"qa-fb1648425029","displayName":"QA fb1648425029","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.456217885Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5a18ad96-4659-4feb-b0c1-1db0948265cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a18ad96-4659-4feb-b0c1-1db0948265cf
Content-Type: application/json

--- request body ---
{"handle":"qa-1c175b3b4be6","displayName":"QA 1c175b3b4be6","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a18ad96-4659-4feb-b0c1-1db0948265cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Location: /v1/accounts/qa-1c175b3b4be6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b4723e4f-3dd8-4f25-b84c-0517d04f152c","handle":"qa-1c175b3b4be6","displayName":"QA 1c175b3b4be6","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.510861840Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-362f1f55-41ce-4b7c-a16e-a52c1125e708

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362f1f55-41ce-4b7c-a16e-a52c1125e708
Content-Type: application/json

--- request body ---
{"handle":"qa-fb1648425029","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-362f1f55-41ce-4b7c-a16e-a52c1125e708
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2412e9c1-0607-4739-b0f5-eef34b29b494"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9aec26d4-1fdc-41b9-ae22-cbd2289369a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aec26d4-1fdc-41b9-ae22-cbd2289369a4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1c175b3b4be6","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aec26d4-1fdc-41b9-ae22-cbd2289369a4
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
Location: /v1/conversations/cnv_63342054-8247-4a91-9420-dd0bcdb463d8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_63342054-8247-4a91-9420-dd0bcdb463d8","subject":"Error contract","status":"open","region":"eu","participants":["qa-fb1648425029","qa-1c175b3b4be6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.581170701Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-ff4790a9-8070-46bc-aba6-551e84aa3aa5

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0237724f-ff30-478b-bda1-1121fa081248
X-Correlation-Id: qa-ff4790a9-8070-46bc-aba6-551e84aa3aa5
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff4790a9-8070-46bc-aba6-551e84aa3aa5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-ff4790a9-8070-46bc-aba6-551e84aa3aa5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a0efd83e-835e-417c-9af5-657c8f612830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0efd83e-835e-417c-9af5-657c8f612830
Content-Type: application/json

--- request body ---
{"handle":"qa-1c175b3b4be6","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0efd83e-835e-417c-9af5-657c8f612830
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b4723e4f-3dd8-4f25-b84c-0517d04f152c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5e1410a7-04c5-4eaa-9130-1f3acebdbaad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e1410a7-04c5-4eaa-9130-1f3acebdbaad
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5e1410a7-04c5-4eaa-9130-1f3acebdbaad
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
correlation: qa-44e517d9-6f15-4613-a47d-be9ac481cd65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44e517d9-6f15-4613-a47d-be9ac481cd65
Content-Type: application/json

--- request body ---
{"handle":"qa-1c175b3b4be6","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44e517d9-6f15-4613-a47d-be9ac481cd65
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-44e517d9-6f15-4613-a47d-be9ac481cd65"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7c271bc-1f87-45b3-8e28-58701626e020

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7c271bc-1f87-45b3-8e28-58701626e020
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7c271bc-1f87-45b3-8e28-58701626e020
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
correlation: qa-256b4ae1-218b-4444-b7c2-798842f42000

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-256b4ae1-218b-4444-b7c2-798842f42000
Content-Type: application/json

--- request body ---
{"handle":"qa-fb1648425029","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-256b4ae1-218b-4444-b7c2-798842f42000
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-256b4ae1-218b-4444-b7c2-798842f42000"}
```
