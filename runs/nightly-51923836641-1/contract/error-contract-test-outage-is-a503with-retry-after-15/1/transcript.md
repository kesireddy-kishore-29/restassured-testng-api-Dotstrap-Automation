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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-c52fa96a-2724-46c6-b15c-1e82c90d3755` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-2d65ea18-dce4-42be-9b64-7a91658b59dc` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-df3f38df-0d33-4b9b-acab-c02814d234fe` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-692605b8-6ee6-44e2-a54f-2d35446ed333` |
| 5 | `POST /v1/credits/purchases` | 503 | 16 | `qa-794876fe-0a7e-448f-91c7-4de3d5f5b68a` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-b9f618e5-da27-4427-9f83-b2aaadc1c2c5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ebbc3f5b-5b7a-43e3-a499-5a80e6c257c1` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-3a7f8ec1-44a2-406f-89f1-3281c5a6cbf9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f7ea5c7b-274d-4bc2-b288-d16a5b9c0ddf` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-3067d4ca-82d6-41eb-96ee-d8981236fa03` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c52fa96a-2724-46c6-b15c-1e82c90d3755

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c52fa96a-2724-46c6-b15c-1e82c90d3755
Content-Type: application/json

--- request body ---
{"handle":"qa-df66199ba275","displayName":"QA df66199ba275","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c52fa96a-2724-46c6-b15c-1e82c90d3755
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Location: /v1/accounts/qa-df66199ba275
X-Served-Region: eu
Content-Length: 181

{"id":"acc_20f10474-b49d-46bc-9fd2-ae6f1434ff7d","handle":"qa-df66199ba275","displayName":"QA df66199ba275","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.019879569Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2d65ea18-dce4-42be-9b64-7a91658b59dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d65ea18-dce4-42be-9b64-7a91658b59dc
Content-Type: application/json

--- request body ---
{"handle":"qa-d8e0bd2a7945","displayName":"QA d8e0bd2a7945","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d65ea18-dce4-42be-9b64-7a91658b59dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Location: /v1/accounts/qa-d8e0bd2a7945
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d001140-087d-4bdd-8355-7d27b9b10775","handle":"qa-d8e0bd2a7945","displayName":"QA d8e0bd2a7945","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.060231833Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-df3f38df-0d33-4b9b-acab-c02814d234fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df3f38df-0d33-4b9b-acab-c02814d234fe
Content-Type: application/json

--- request body ---
{"handle":"qa-df66199ba275","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-df3f38df-0d33-4b9b-acab-c02814d234fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20f10474-b49d-46bc-9fd2-ae6f1434ff7d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-692605b8-6ee6-44e2-a54f-2d35446ed333

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-692605b8-6ee6-44e2-a54f-2d35446ed333
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d8e0bd2a7945","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-692605b8-6ee6-44e2-a54f-2d35446ed333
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
Location: /v1/conversations/cnv_34c3995c-fcad-4836-bd18-a74c3372ddca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_34c3995c-fcad-4836-bd18-a74c3372ddca","subject":"Error contract","status":"open","region":"eu","participants":["qa-df66199ba275","qa-d8e0bd2a7945"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.143169659Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-794876fe-0a7e-448f-91c7-4de3d5f5b68a

--- request headers ---
Accept: application/json
X-Fault-Key: b86a2eb5-cb8c-47d2-8cc0-12a09b8be5e0
Idempotency-Key: qa-7dad2950a630476daf934d8df7a6793e
X-Fault: unavailable-once
X-Correlation-Id: qa-794876fe-0a7e-448f-91c7-4de3d5f5b68a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-794876fe-0a7e-448f-91c7-4de3d5f5b68a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-794876fe-0a7e-448f-91c7-4de3d5f5b68a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b9f618e5-da27-4427-9f83-b2aaadc1c2c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9f618e5-da27-4427-9f83-b2aaadc1c2c5
Content-Type: application/json

--- request body ---
{"handle":"qa-d8e0bd2a7945","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9f618e5-da27-4427-9f83-b2aaadc1c2c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d001140-087d-4bdd-8355-7d27b9b10775"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ebbc3f5b-5b7a-43e3-a499-5a80e6c257c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebbc3f5b-5b7a-43e3-a499-5a80e6c257c1
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ebbc3f5b-5b7a-43e3-a499-5a80e6c257c1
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
correlation: qa-3a7f8ec1-44a2-406f-89f1-3281c5a6cbf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a7f8ec1-44a2-406f-89f1-3281c5a6cbf9
Content-Type: application/json

--- request body ---
{"handle":"qa-d8e0bd2a7945","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a7f8ec1-44a2-406f-89f1-3281c5a6cbf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3a7f8ec1-44a2-406f-89f1-3281c5a6cbf9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7ea5c7b-274d-4bc2-b288-d16a5b9c0ddf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7ea5c7b-274d-4bc2-b288-d16a5b9c0ddf
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7ea5c7b-274d-4bc2-b288-d16a5b9c0ddf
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
correlation: qa-3067d4ca-82d6-41eb-96ee-d8981236fa03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3067d4ca-82d6-41eb-96ee-d8981236fa03
Content-Type: application/json

--- request body ---
{"handle":"qa-df66199ba275","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3067d4ca-82d6-41eb-96ee-d8981236fa03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3067d4ca-82d6-41eb-96ee-d8981236fa03"}
```
