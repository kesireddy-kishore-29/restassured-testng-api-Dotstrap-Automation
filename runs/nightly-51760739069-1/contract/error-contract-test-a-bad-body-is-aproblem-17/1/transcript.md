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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-ce2d5375-eedb-45fb-b68b-1195030c1d6c` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-db72a94f-e434-4a8f-930f-2e791d716cd1` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-c49b25f0-bbf9-47c6-8c89-01435258bd5f` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-48f5c285-cec0-4b37-92f6-c3cf6d6a50d4` |
| 5 | `POST /v1/credits/purchases` | 422 | 24 | `qa-2928b7dc-a2db-43a4-9f41-4f7f16c4c2a6` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-a1cf5c7d-b497-4f32-8713-eb3b17f8c6d7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6aae5287-db50-4d6f-abd8-2661fd237f63` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-05311823-dc2f-4386-950b-b19749498099` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-fbd49f93-4364-43d7-a0a7-9e2c6d703f6e` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-e5b94b40-b92d-43aa-8c2d-7ed2eb5ea6b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ce2d5375-eedb-45fb-b68b-1195030c1d6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce2d5375-eedb-45fb-b68b-1195030c1d6c
Content-Type: application/json

--- request body ---
{"handle":"qa-f7a4aa0d451d","displayName":"QA f7a4aa0d451d","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce2d5375-eedb-45fb-b68b-1195030c1d6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Location: /v1/accounts/qa-f7a4aa0d451d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a636b545-3aca-4ecc-9dff-c6f4f7ee15da","handle":"qa-f7a4aa0d451d","displayName":"QA f7a4aa0d451d","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.480013737Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-db72a94f-e434-4a8f-930f-2e791d716cd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db72a94f-e434-4a8f-930f-2e791d716cd1
Content-Type: application/json

--- request body ---
{"handle":"qa-37b83db1b8ce","displayName":"QA 37b83db1b8ce","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-db72a94f-e434-4a8f-930f-2e791d716cd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Location: /v1/accounts/qa-37b83db1b8ce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c4320014-48e9-408d-a6b4-f04fc80ebd27","handle":"qa-37b83db1b8ce","displayName":"QA 37b83db1b8ce","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.517296772Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c49b25f0-bbf9-47c6-8c89-01435258bd5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c49b25f0-bbf9-47c6-8c89-01435258bd5f
Content-Type: application/json

--- request body ---
{"handle":"qa-f7a4aa0d451d","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c49b25f0-bbf9-47c6-8c89-01435258bd5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a636b545-3aca-4ecc-9dff-c6f4f7ee15da"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-48f5c285-cec0-4b37-92f6-c3cf6d6a50d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48f5c285-cec0-4b37-92f6-c3cf6d6a50d4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-37b83db1b8ce","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-48f5c285-cec0-4b37-92f6-c3cf6d6a50d4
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
Location: /v1/conversations/cnv_4a3b50e0-7b17-4c9d-92fe-d7bac81afc74
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4a3b50e0-7b17-4c9d-92fe-d7bac81afc74","subject":"Error contract","status":"open","region":"eu","participants":["qa-f7a4aa0d451d","qa-37b83db1b8ce"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.608627393Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2928b7dc-a2db-43a4-9f41-4f7f16c4c2a6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab8f18ae5a1d4d3099dd81f1f641a1ae
X-Correlation-Id: qa-2928b7dc-a2db-43a4-9f41-4f7f16c4c2a6
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2928b7dc-a2db-43a4-9f41-4f7f16c4c2a6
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-2928b7dc-a2db-43a4-9f41-4f7f16c4c2a6","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a1cf5c7d-b497-4f32-8713-eb3b17f8c6d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1cf5c7d-b497-4f32-8713-eb3b17f8c6d7
Content-Type: application/json

--- request body ---
{"handle":"qa-37b83db1b8ce","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1cf5c7d-b497-4f32-8713-eb3b17f8c6d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c4320014-48e9-408d-a6b4-f04fc80ebd27"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6aae5287-db50-4d6f-abd8-2661fd237f63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aae5287-db50-4d6f-abd8-2661fd237f63
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6aae5287-db50-4d6f-abd8-2661fd237f63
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
correlation: qa-05311823-dc2f-4386-950b-b19749498099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05311823-dc2f-4386-950b-b19749498099
Content-Type: application/json

--- request body ---
{"handle":"qa-37b83db1b8ce","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05311823-dc2f-4386-950b-b19749498099
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05311823-dc2f-4386-950b-b19749498099"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fbd49f93-4364-43d7-a0a7-9e2c6d703f6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbd49f93-4364-43d7-a0a7-9e2c6d703f6e
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fbd49f93-4364-43d7-a0a7-9e2c6d703f6e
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
correlation: qa-e5b94b40-b92d-43aa-8c2d-7ed2eb5ea6b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b94b40-b92d-43aa-8c2d-7ed2eb5ea6b1
Content-Type: application/json

--- request body ---
{"handle":"qa-f7a4aa0d451d","password":"****"}

--- response: 401 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5b94b40-b92d-43aa-8c2d-7ed2eb5ea6b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5b94b40-b92d-43aa-8c2d-7ed2eb5ea6b1"}
```
