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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-34eba73b-e1cd-415e-9f5a-e679a75398e4` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-6f929191-6295-4709-bede-a0fbb0669601` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-4e5406cf-5876-4619-b09a-594e09e8fdeb` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-08832bb6-666f-41c8-b8a4-8ce83884f1bd` |
| 5 | `POST /v1/credits/purchases` | 422 | 18 | `qa-08ecc431-02b6-4c87-a564-72b1ef1b1d61` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-10411731-ebb8-42e9-a540-d9e47d3b0c83` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-f89249d8-57ed-408b-b438-0437b0df6a04` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-d29da2a7-02f7-4ef9-9ce7-dcd1fe0cf0d2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d44eaaca-2ad4-45b1-93ec-b050156c1f4f` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-efe81dbc-e633-49e6-8c14-f2937db45dd6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34eba73b-e1cd-415e-9f5a-e679a75398e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34eba73b-e1cd-415e-9f5a-e679a75398e4
Content-Type: application/json

--- request body ---
{"handle":"qa-49f9950807e1","displayName":"QA 49f9950807e1","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-34eba73b-e1cd-415e-9f5a-e679a75398e4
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
Location: /v1/accounts/qa-49f9950807e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9e177191-8478-4575-a3d6-0edf4fc8ab0c","handle":"qa-49f9950807e1","displayName":"QA 49f9950807e1","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.787286138Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6f929191-6295-4709-bede-a0fbb0669601

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f929191-6295-4709-bede-a0fbb0669601
Content-Type: application/json

--- request body ---
{"handle":"qa-14d26b5400e8","displayName":"QA 14d26b5400e8","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f929191-6295-4709-bede-a0fbb0669601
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
Location: /v1/accounts/qa-14d26b5400e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_773ce1c6-5609-4899-9837-3d60962b480a","handle":"qa-14d26b5400e8","displayName":"QA 14d26b5400e8","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.806154910Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4e5406cf-5876-4619-b09a-594e09e8fdeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e5406cf-5876-4619-b09a-594e09e8fdeb
Content-Type: application/json

--- request body ---
{"handle":"qa-49f9950807e1","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e5406cf-5876-4619-b09a-594e09e8fdeb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e177191-8478-4575-a3d6-0edf4fc8ab0c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-08832bb6-666f-41c8-b8a4-8ce83884f1bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08832bb6-666f-41c8-b8a4-8ce83884f1bd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-14d26b5400e8","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-08832bb6-666f-41c8-b8a4-8ce83884f1bd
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
Location: /v1/conversations/cnv_ac69da14-b2bf-4d26-b167-8cf4e1ede5bd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ac69da14-b2bf-4d26-b167-8cf4e1ede5bd","subject":"Error contract","status":"open","region":"eu","participants":["qa-49f9950807e1","qa-14d26b5400e8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.852930660Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-08ecc431-02b6-4c87-a564-72b1ef1b1d61

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a5264547346a48839c004f032b4e6fef
X-Correlation-Id: qa-08ecc431-02b6-4c87-a564-72b1ef1b1d61
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08ecc431-02b6-4c87-a564-72b1ef1b1d61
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-08ecc431-02b6-4c87-a564-72b1ef1b1d61","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-10411731-ebb8-42e9-a540-d9e47d3b0c83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10411731-ebb8-42e9-a540-d9e47d3b0c83
Content-Type: application/json

--- request body ---
{"handle":"qa-14d26b5400e8","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-10411731-ebb8-42e9-a540-d9e47d3b0c83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_773ce1c6-5609-4899-9837-3d60962b480a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f89249d8-57ed-408b-b438-0437b0df6a04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f89249d8-57ed-408b-b438-0437b0df6a04
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f89249d8-57ed-408b-b438-0437b0df6a04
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
correlation: qa-d29da2a7-02f7-4ef9-9ce7-dcd1fe0cf0d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d29da2a7-02f7-4ef9-9ce7-dcd1fe0cf0d2
Content-Type: application/json

--- request body ---
{"handle":"qa-14d26b5400e8","password":"****"}

--- response: 401 in 31 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d29da2a7-02f7-4ef9-9ce7-dcd1fe0cf0d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d29da2a7-02f7-4ef9-9ce7-dcd1fe0cf0d2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d44eaaca-2ad4-45b1-93ec-b050156c1f4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d44eaaca-2ad4-45b1-93ec-b050156c1f4f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d44eaaca-2ad4-45b1-93ec-b050156c1f4f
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
correlation: qa-efe81dbc-e633-49e6-8c14-f2937db45dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efe81dbc-e633-49e6-8c14-f2937db45dd6
Content-Type: application/json

--- request body ---
{"handle":"qa-49f9950807e1","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-efe81dbc-e633-49e6-8c14-f2937db45dd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-efe81dbc-e633-49e6-8c14-f2937db45dd6"}
```
