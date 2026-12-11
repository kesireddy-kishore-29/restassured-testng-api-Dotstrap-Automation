# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-cd94373c-503a-43fc-858a-1c23e0e04bfb` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-31beb181-3b87-4e18-8929-9848bcee302c` |
| 3 | `POST /v1/auth/token` | 200 | 74 | `qa-a743e980-4825-4ad9-aeb7-cf7db4657cb2` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-5d34eac4-2e48-45be-9b2e-1b97ed755f8e` |
| 5 | `PATCH /v1/accounts/me` | 400 | 22 | `qa-64512d17-ebd8-45ab-9cd0-66925cc001dc` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-b80c7041-966f-44e5-93d3-a09efdb5f6c4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1596fe7c-0d27-412d-9130-0bc34f5d2319` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-4e8aeb6d-8e41-4da9-b793-8cff8097403d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-d26bbd7d-f61f-47e0-9159-b4b22550e76a` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-63334a97-7a5c-4df7-93f5-598627404e77` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd94373c-503a-43fc-858a-1c23e0e04bfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd94373c-503a-43fc-858a-1c23e0e04bfb
Content-Type: application/json

--- request body ---
{"handle":"qa-aa59be77cdbb","displayName":"QA aa59be77cdbb","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd94373c-503a-43fc-858a-1c23e0e04bfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Location: /v1/accounts/qa-aa59be77cdbb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5cdbe2bb-c257-4cb2-82c5-a5e88e07d96a","handle":"qa-aa59be77cdbb","displayName":"QA aa59be77cdbb","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.292982824Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-31beb181-3b87-4e18-8929-9848bcee302c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31beb181-3b87-4e18-8929-9848bcee302c
Content-Type: application/json

--- request body ---
{"handle":"qa-95dee382b88e","displayName":"QA 95dee382b88e","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-31beb181-3b87-4e18-8929-9848bcee302c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Location: /v1/accounts/qa-95dee382b88e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_28a03186-b2a5-4733-afc0-9d6231009e77","handle":"qa-95dee382b88e","displayName":"QA 95dee382b88e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.375298422Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a743e980-4825-4ad9-aeb7-cf7db4657cb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a743e980-4825-4ad9-aeb7-cf7db4657cb2
Content-Type: application/json

--- request body ---
{"handle":"qa-aa59be77cdbb","password":"****"}

--- response: 200 in 74 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a743e980-4825-4ad9-aeb7-cf7db4657cb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5cdbe2bb-c257-4cb2-82c5-a5e88e07d96a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5d34eac4-2e48-45be-9b2e-1b97ed755f8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d34eac4-2e48-45be-9b2e-1b97ed755f8e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-95dee382b88e","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d34eac4-2e48-45be-9b2e-1b97ed755f8e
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
Location: /v1/conversations/cnv_07a04b89-73ec-40a2-9ed2-894f18beea3a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_07a04b89-73ec-40a2-9ed2-894f18beea3a","subject":"Error contract","status":"open","region":"eu","participants":["qa-aa59be77cdbb","qa-95dee382b88e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.500761298Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-64512d17-ebd8-45ab-9cd0-66925cc001dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64512d17-ebd8-45ab-9cd0-66925cc001dc
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64512d17-ebd8-45ab-9cd0-66925cc001dc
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-64512d17-ebd8-45ab-9cd0-66925cc001dc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b80c7041-966f-44e5-93d3-a09efdb5f6c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b80c7041-966f-44e5-93d3-a09efdb5f6c4
Content-Type: application/json

--- request body ---
{"handle":"qa-95dee382b88e","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b80c7041-966f-44e5-93d3-a09efdb5f6c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_28a03186-b2a5-4733-afc0-9d6231009e77"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1596fe7c-0d27-412d-9130-0bc34f5d2319

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1596fe7c-0d27-412d-9130-0bc34f5d2319
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1596fe7c-0d27-412d-9130-0bc34f5d2319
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
correlation: qa-4e8aeb6d-8e41-4da9-b793-8cff8097403d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e8aeb6d-8e41-4da9-b793-8cff8097403d
Content-Type: application/json

--- request body ---
{"handle":"qa-95dee382b88e","password":"****"}

--- response: 401 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e8aeb6d-8e41-4da9-b793-8cff8097403d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e8aeb6d-8e41-4da9-b793-8cff8097403d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d26bbd7d-f61f-47e0-9159-b4b22550e76a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d26bbd7d-f61f-47e0-9159-b4b22550e76a
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d26bbd7d-f61f-47e0-9159-b4b22550e76a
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
correlation: qa-63334a97-7a5c-4df7-93f5-598627404e77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63334a97-7a5c-4df7-93f5-598627404e77
Content-Type: application/json

--- request body ---
{"handle":"qa-aa59be77cdbb","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63334a97-7a5c-4df7-93f5-598627404e77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-63334a97-7a5c-4df7-93f5-598627404e77"}
```
