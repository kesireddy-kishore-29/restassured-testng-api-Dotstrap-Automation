# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-f1422e64-abfc-4501-8af7-c319289551aa` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-4e757d60-7eac-4980-896a-7e5446fa3127` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-1a1e79fc-6f64-42b4-bc8e-09d79e013ab7` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-e7f1e785-a401-4240-b7e0-fe658e5e222b` |
| 5 | `POST /v1/credits/purchases` | 422 | 16 | `qa-3a65bc82-338b-47e7-8389-9c2521c28ce3` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-fd0e71d3-82fb-47ed-9dff-259c92585a18` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-6caaadf1-3da4-426e-a601-200c5201aa25` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-3c946510-1809-4960-a97e-cc4b6de971c4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-164bec14-cc92-41f6-94dc-969883c470cf` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-d9bfcb1c-e350-44e8-8f0f-3ab0c4a99f28` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f1422e64-abfc-4501-8af7-c319289551aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1422e64-abfc-4501-8af7-c319289551aa
Content-Type: application/json

--- request body ---
{"handle":"qa-5113447a876e","displayName":"QA 5113447a876e","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1422e64-abfc-4501-8af7-c319289551aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Location: /v1/accounts/qa-5113447a876e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3892ad2e-62f7-477d-a571-fec90789a779","handle":"qa-5113447a876e","displayName":"QA 5113447a876e","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.404410256Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4e757d60-7eac-4980-896a-7e5446fa3127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e757d60-7eac-4980-896a-7e5446fa3127
Content-Type: application/json

--- request body ---
{"handle":"qa-5324d6452618","displayName":"QA 5324d6452618","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e757d60-7eac-4980-896a-7e5446fa3127
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Location: /v1/accounts/qa-5324d6452618
X-Served-Region: eu
Content-Length: 181

{"id":"acc_15ee97b5-14e1-4850-8370-9fba5773733d","handle":"qa-5324d6452618","displayName":"QA 5324d6452618","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.449024224Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1a1e79fc-6f64-42b4-bc8e-09d79e013ab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a1e79fc-6f64-42b4-bc8e-09d79e013ab7
Content-Type: application/json

--- request body ---
{"handle":"qa-5113447a876e","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a1e79fc-6f64-42b4-bc8e-09d79e013ab7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3892ad2e-62f7-477d-a571-fec90789a779"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e7f1e785-a401-4240-b7e0-fe658e5e222b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7f1e785-a401-4240-b7e0-fe658e5e222b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5324d6452618","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7f1e785-a401-4240-b7e0-fe658e5e222b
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
Location: /v1/conversations/cnv_d1fb20d1-28bb-4e29-a511-2cfff1e309b1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1fb20d1-28bb-4e29-a511-2cfff1e309b1","subject":"Error contract","status":"open","region":"eu","participants":["qa-5113447a876e","qa-5324d6452618"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.519080976Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3a65bc82-338b-47e7-8389-9c2521c28ce3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bb5a52a3e36e4d8f98def1a419c922f5
X-Correlation-Id: qa-3a65bc82-338b-47e7-8389-9c2521c28ce3
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a65bc82-338b-47e7-8389-9c2521c28ce3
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-3a65bc82-338b-47e7-8389-9c2521c28ce3","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fd0e71d3-82fb-47ed-9dff-259c92585a18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd0e71d3-82fb-47ed-9dff-259c92585a18
Content-Type: application/json

--- request body ---
{"handle":"qa-5324d6452618","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd0e71d3-82fb-47ed-9dff-259c92585a18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15ee97b5-14e1-4850-8370-9fba5773733d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6caaadf1-3da4-426e-a601-200c5201aa25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6caaadf1-3da4-426e-a601-200c5201aa25
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6caaadf1-3da4-426e-a601-200c5201aa25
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
correlation: qa-3c946510-1809-4960-a97e-cc4b6de971c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c946510-1809-4960-a97e-cc4b6de971c4
Content-Type: application/json

--- request body ---
{"handle":"qa-5324d6452618","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c946510-1809-4960-a97e-cc4b6de971c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c946510-1809-4960-a97e-cc4b6de971c4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-164bec14-cc92-41f6-94dc-969883c470cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-164bec14-cc92-41f6-94dc-969883c470cf
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-164bec14-cc92-41f6-94dc-969883c470cf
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
correlation: qa-d9bfcb1c-e350-44e8-8f0f-3ab0c4a99f28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9bfcb1c-e350-44e8-8f0f-3ab0c4a99f28
Content-Type: application/json

--- request body ---
{"handle":"qa-5113447a876e","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9bfcb1c-e350-44e8-8f0f-3ab0c4a99f28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d9bfcb1c-e350-44e8-8f0f-3ab0c4a99f28"}
```
