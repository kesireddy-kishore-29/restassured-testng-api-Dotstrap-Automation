# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 63 | `qa-98e8e01d-203d-4617-a401-0968b83de065` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-bdf7a657-eddf-48d4-8f2e-b938d54d1664` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-a4a50be5-5266-4714-acda-0ab9d3e4b147` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-608e9fdb-4617-43e4-9f15-a15725e82611` |
| 5 | `PATCH /v1/accounts/me` | 415 | 15 | `qa-d158c3ba-0339-4ca2-9e3e-2bb7f6c1b661` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-3c3c849a-efa6-4bd2-a86d-fbef1d040bca` |
| 7 | `DELETE /v1/accounts/me` | 204 | 38 | `qa-d16145ab-c417-4d31-bedb-4baefce8fc2b` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-adf31606-abf0-42fd-b1b8-ff77415a8dae` |
| 9 | `DELETE /v1/accounts/me` | 204 | 45 | `qa-4b7b3ba3-7ded-49b2-afad-15e2eeff4691` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-c6baf018-f300-4e75-b88d-bd3dd96c999f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98e8e01d-203d-4617-a401-0968b83de065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98e8e01d-203d-4617-a401-0968b83de065
Content-Type: application/json

--- request body ---
{"handle":"qa-863b1f3ecba8","displayName":"QA 863b1f3ecba8","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-98e8e01d-203d-4617-a401-0968b83de065
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 7
Location: /v1/accounts/qa-863b1f3ecba8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06856d7c-fd23-4546-9869-39a2d81623d0","handle":"qa-863b1f3ecba8","displayName":"QA 863b1f3ecba8","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.243967390Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bdf7a657-eddf-48d4-8f2e-b938d54d1664

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdf7a657-eddf-48d4-8f2e-b938d54d1664
Content-Type: application/json

--- request body ---
{"handle":"qa-e3352a067b09","displayName":"QA e3352a067b09","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdf7a657-eddf-48d4-8f2e-b938d54d1664
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 7
Location: /v1/accounts/qa-e3352a067b09
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3ddff0c-5c2f-4989-a31a-1be5f639d09f","handle":"qa-e3352a067b09","displayName":"QA e3352a067b09","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.329684304Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a4a50be5-5266-4714-acda-0ab9d3e4b147

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4a50be5-5266-4714-acda-0ab9d3e4b147
Content-Type: application/json

--- request body ---
{"handle":"qa-863b1f3ecba8","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4a50be5-5266-4714-acda-0ab9d3e4b147
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06856d7c-fd23-4546-9869-39a2d81623d0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-608e9fdb-4617-43e4-9f15-a15725e82611

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-608e9fdb-4617-43e4-9f15-a15725e82611
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e3352a067b09","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-608e9fdb-4617-43e4-9f15-a15725e82611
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
Location: /v1/conversations/cnv_26d4febd-7d2d-4ae8-9553-983b9ea543ee
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_26d4febd-7d2d-4ae8-9553-983b9ea543ee","subject":"Error contract","status":"open","region":"eu","participants":["qa-863b1f3ecba8","qa-e3352a067b09"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.424638356Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-d158c3ba-0339-4ca2-9e3e-2bb7f6c1b661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d158c3ba-0339-4ca2-9e3e-2bb7f6c1b661
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d158c3ba-0339-4ca2-9e3e-2bb7f6c1b661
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-d158c3ba-0339-4ca2-9e3e-2bb7f6c1b661"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3c3c849a-efa6-4bd2-a86d-fbef1d040bca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c3c849a-efa6-4bd2-a86d-fbef1d040bca
Content-Type: application/json

--- request body ---
{"handle":"qa-e3352a067b09","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c3c849a-efa6-4bd2-a86d-fbef1d040bca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3ddff0c-5c2f-4989-a31a-1be5f639d09f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d16145ab-c417-4d31-bedb-4baefce8fc2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d16145ab-c417-4d31-bedb-4baefce8fc2b
Content-Type: application/json

--- response: 204 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d16145ab-c417-4d31-bedb-4baefce8fc2b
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
correlation: qa-adf31606-abf0-42fd-b1b8-ff77415a8dae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adf31606-abf0-42fd-b1b8-ff77415a8dae
Content-Type: application/json

--- request body ---
{"handle":"qa-e3352a067b09","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adf31606-abf0-42fd-b1b8-ff77415a8dae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-adf31606-abf0-42fd-b1b8-ff77415a8dae"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b7b3ba3-7ded-49b2-afad-15e2eeff4691

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b7b3ba3-7ded-49b2-afad-15e2eeff4691
Content-Type: application/json

--- response: 204 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b7b3ba3-7ded-49b2-afad-15e2eeff4691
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
correlation: qa-c6baf018-f300-4e75-b88d-bd3dd96c999f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6baf018-f300-4e75-b88d-bd3dd96c999f
Content-Type: application/json

--- request body ---
{"handle":"qa-863b1f3ecba8","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6baf018-f300-4e75-b88d-bd3dd96c999f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c6baf018-f300-4e75-b88d-bd3dd96c999f"}
```
