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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-f0e279ae-835a-47df-ad44-311685c71edc` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-5e8b0751-568f-432e-859f-0415fcab2798` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-88ddd1f2-2805-4f97-aac5-cb415b525c56` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-0fce8bee-267f-42b8-9907-e0608f0e4cd8` |
| 5 | `GET /v1/credits/balance` | 503 | 27 | `qa-b46ee638-e0d2-40c7-944e-d3a4210cf90e` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-db62fde2-d46f-4a50-b384-7b8775f932f0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-74a2f532-b2bf-49d5-b5ff-f44974dd9d97` |
| 8 | `POST /v1/auth/token` | 401 | 51 | `qa-27ce37b8-0297-4d00-be44-41c5dcb1d10c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-0eb63280-0812-478a-b675-8d92e1ebf989` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-49bef3d1-c880-4c29-8924-e3b599104edf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f0e279ae-835a-47df-ad44-311685c71edc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0e279ae-835a-47df-ad44-311685c71edc
Content-Type: application/json

--- request body ---
{"handle":"qa-bef16644ece5","displayName":"QA bef16644ece5","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0e279ae-835a-47df-ad44-311685c71edc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Location: /v1/accounts/qa-bef16644ece5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8de9b8f8-751c-4502-bda2-6d8c23c41e98","handle":"qa-bef16644ece5","displayName":"QA bef16644ece5","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.331603316Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e8b0751-568f-432e-859f-0415fcab2798

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e8b0751-568f-432e-859f-0415fcab2798
Content-Type: application/json

--- request body ---
{"handle":"qa-3f94f5b24590","displayName":"QA 3f94f5b24590","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e8b0751-568f-432e-859f-0415fcab2798
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Location: /v1/accounts/qa-3f94f5b24590
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ef356a4-1389-41c7-ba9b-7ca0b458995b","handle":"qa-3f94f5b24590","displayName":"QA 3f94f5b24590","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.363780772Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-88ddd1f2-2805-4f97-aac5-cb415b525c56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88ddd1f2-2805-4f97-aac5-cb415b525c56
Content-Type: application/json

--- request body ---
{"handle":"qa-bef16644ece5","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-88ddd1f2-2805-4f97-aac5-cb415b525c56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8de9b8f8-751c-4502-bda2-6d8c23c41e98"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0fce8bee-267f-42b8-9907-e0608f0e4cd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fce8bee-267f-42b8-9907-e0608f0e4cd8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3f94f5b24590","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fce8bee-267f-42b8-9907-e0608f0e4cd8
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
Location: /v1/conversations/cnv_cee56b53-5ef0-408d-8d34-19b5fcdf1aff
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cee56b53-5ef0-408d-8d34-19b5fcdf1aff","subject":"Error contract","status":"open","region":"eu","participants":["qa-bef16644ece5","qa-3f94f5b24590"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.422950830Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-b46ee638-e0d2-40c7-944e-d3a4210cf90e

--- request headers ---
Accept: application/json
X-Fault-Key: 6a89af8f-8983-4685-b8eb-cf162525a914
X-Fault: unavailable-once
X-Correlation-Id: qa-b46ee638-e0d2-40c7-944e-d3a4210cf90e
Content-Type: application/json

--- response: 503 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b46ee638-e0d2-40c7-944e-d3a4210cf90e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-b46ee638-e0d2-40c7-944e-d3a4210cf90e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-db62fde2-d46f-4a50-b384-7b8775f932f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db62fde2-d46f-4a50-b384-7b8775f932f0
Content-Type: application/json

--- request body ---
{"handle":"qa-3f94f5b24590","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-db62fde2-d46f-4a50-b384-7b8775f932f0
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5ef356a4-1389-41c7-ba9b-7ca0b458995b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-74a2f532-b2bf-49d5-b5ff-f44974dd9d97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74a2f532-b2bf-49d5-b5ff-f44974dd9d97
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-74a2f532-b2bf-49d5-b5ff-f44974dd9d97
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
correlation: qa-27ce37b8-0297-4d00-be44-41c5dcb1d10c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27ce37b8-0297-4d00-be44-41c5dcb1d10c
Content-Type: application/json

--- request body ---
{"handle":"qa-3f94f5b24590","password":"****"}

--- response: 401 in 51 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27ce37b8-0297-4d00-be44-41c5dcb1d10c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-27ce37b8-0297-4d00-be44-41c5dcb1d10c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0eb63280-0812-478a-b675-8d92e1ebf989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0eb63280-0812-478a-b675-8d92e1ebf989
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0eb63280-0812-478a-b675-8d92e1ebf989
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
correlation: qa-49bef3d1-c880-4c29-8924-e3b599104edf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49bef3d1-c880-4c29-8924-e3b599104edf
Content-Type: application/json

--- request body ---
{"handle":"qa-bef16644ece5","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49bef3d1-c880-4c29-8924-e3b599104edf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-49bef3d1-c880-4c29-8924-e3b599104edf"}
```
