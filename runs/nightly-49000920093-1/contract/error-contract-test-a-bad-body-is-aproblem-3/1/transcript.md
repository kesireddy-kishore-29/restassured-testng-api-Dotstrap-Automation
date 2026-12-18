# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-d6d88de6-0bf7-41fa-a772-1d0f3972639d` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-fd58985b-388b-4bda-9e4d-15b4f8ee0c9f` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-79a10e33-0a1f-4f09-afff-381bfcdc194c` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-ef23daaf-637e-49f7-911e-826d4bbd9b7f` |
| 5 | `POST /v1/accounts` | 400 | 17 | `qa-a2b7bede-32d8-4b5b-9674-8edc0f9e6a32` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-1262e832-e421-4141-a29f-94441e8e2b5c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-30443799-378c-4278-b88a-cd8fa753c765` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-00a8655c-aa5f-4203-8af6-23c976c8c9d3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-5b7f5e10-9f57-461b-b8b3-313e0c378820` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-634af72f-27b7-487b-9526-02a1d1e494e1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d6d88de6-0bf7-41fa-a772-1d0f3972639d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6d88de6-0bf7-41fa-a772-1d0f3972639d
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc36f5a60b9","displayName":"QA 6bc36f5a60b9","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6d88de6-0bf7-41fa-a772-1d0f3972639d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-6bc36f5a60b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48d27037-4d80-45c7-b304-e5f43209f719","handle":"qa-6bc36f5a60b9","displayName":"QA 6bc36f5a60b9","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.612131199Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fd58985b-388b-4bda-9e4d-15b4f8ee0c9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd58985b-388b-4bda-9e4d-15b4f8ee0c9f
Content-Type: application/json

--- request body ---
{"handle":"qa-85bb60557183","displayName":"QA 85bb60557183","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd58985b-388b-4bda-9e4d-15b4f8ee0c9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Location: /v1/accounts/qa-85bb60557183
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ba5c4dc-8fa2-4464-b9ab-dbd4b3ee4a93","handle":"qa-85bb60557183","displayName":"QA 85bb60557183","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.650597075Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-79a10e33-0a1f-4f09-afff-381bfcdc194c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79a10e33-0a1f-4f09-afff-381bfcdc194c
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc36f5a60b9","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-79a10e33-0a1f-4f09-afff-381bfcdc194c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48d27037-4d80-45c7-b304-e5f43209f719"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ef23daaf-637e-49f7-911e-826d4bbd9b7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef23daaf-637e-49f7-911e-826d4bbd9b7f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-85bb60557183","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef23daaf-637e-49f7-911e-826d4bbd9b7f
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
Location: /v1/conversations/cnv_6a79bfa7-d640-4161-bf96-48834d888dcf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6a79bfa7-d640-4161-bf96-48834d888dcf","subject":"Error contract","status":"open","region":"eu","participants":["qa-6bc36f5a60b9","qa-85bb60557183"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.743193424Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-a2b7bede-32d8-4b5b-9674-8edc0f9e6a32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2b7bede-32d8-4b5b-9674-8edc0f9e6a32
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2b7bede-32d8-4b5b-9674-8edc0f9e6a32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-a2b7bede-32d8-4b5b-9674-8edc0f9e6a32"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1262e832-e421-4141-a29f-94441e8e2b5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1262e832-e421-4141-a29f-94441e8e2b5c
Content-Type: application/json

--- request body ---
{"handle":"qa-85bb60557183","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1262e832-e421-4141-a29f-94441e8e2b5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ba5c4dc-8fa2-4464-b9ab-dbd4b3ee4a93"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30443799-378c-4278-b88a-cd8fa753c765

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30443799-378c-4278-b88a-cd8fa753c765
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30443799-378c-4278-b88a-cd8fa753c765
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
correlation: qa-00a8655c-aa5f-4203-8af6-23c976c8c9d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00a8655c-aa5f-4203-8af6-23c976c8c9d3
Content-Type: application/json

--- request body ---
{"handle":"qa-85bb60557183","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00a8655c-aa5f-4203-8af6-23c976c8c9d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00a8655c-aa5f-4203-8af6-23c976c8c9d3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b7f5e10-9f57-461b-b8b3-313e0c378820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b7f5e10-9f57-461b-b8b3-313e0c378820
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b7f5e10-9f57-461b-b8b3-313e0c378820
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
correlation: qa-634af72f-27b7-487b-9526-02a1d1e494e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-634af72f-27b7-487b-9526-02a1d1e494e1
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc36f5a60b9","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-634af72f-27b7-487b-9526-02a1d1e494e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 496
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-634af72f-27b7-487b-9526-02a1d1e494e1"}
```
