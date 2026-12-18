# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-13e0051b-f4b8-41b6-9113-9cd15a40dfa8` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-2bc2b156-56d7-4835-b772-2ae88f544358` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-9bd6b2b9-fc77-4d2e-a60e-247ba6d84304` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-95632db1-16ab-412a-83f9-a517bda50851` |
| 5 | `POST /v1/credits/purchases` | 400 | 23 | `qa-c0adaf97-cf04-4cb0-8e83-78be5f535040` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-bf074240-77cf-4338-86f1-84d580489c3d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-741ecd22-12c2-4aec-87db-a2f7a4ef3f92` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-fee03b07-d609-4c0d-b052-75fd59e5c3a1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f7fe6dbf-3759-4df2-b0fb-5213d4c9cf31` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-3462540c-3898-426f-b14a-54a137697025` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-13e0051b-f4b8-41b6-9113-9cd15a40dfa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13e0051b-f4b8-41b6-9113-9cd15a40dfa8
Content-Type: application/json

--- request body ---
{"handle":"qa-076f6e6e5728","displayName":"QA 076f6e6e5728","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-13e0051b-f4b8-41b6-9113-9cd15a40dfa8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Location: /v1/accounts/qa-076f6e6e5728
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c9631cb9-30a2-4db7-ae00-93f531b4c67c","handle":"qa-076f6e6e5728","displayName":"QA 076f6e6e5728","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.523814493Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2bc2b156-56d7-4835-b772-2ae88f544358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc2b156-56d7-4835-b772-2ae88f544358
Content-Type: application/json

--- request body ---
{"handle":"qa-cf03f3b864ba","displayName":"QA cf03f3b864ba","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bc2b156-56d7-4835-b772-2ae88f544358
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Location: /v1/accounts/qa-cf03f3b864ba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6993b40-26d3-4047-836d-2f0bb7386732","handle":"qa-cf03f3b864ba","displayName":"QA cf03f3b864ba","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.601359597Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9bd6b2b9-fc77-4d2e-a60e-247ba6d84304

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bd6b2b9-fc77-4d2e-a60e-247ba6d84304
Content-Type: application/json

--- request body ---
{"handle":"qa-076f6e6e5728","password":"****"}

--- response: 200 in 55 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bd6b2b9-fc77-4d2e-a60e-247ba6d84304
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c9631cb9-30a2-4db7-ae00-93f531b4c67c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-95632db1-16ab-412a-83f9-a517bda50851

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95632db1-16ab-412a-83f9-a517bda50851
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cf03f3b864ba","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-95632db1-16ab-412a-83f9-a517bda50851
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
Location: /v1/conversations/cnv_b0a71801-7b19-417a-9c79-7825dbd0e415
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b0a71801-7b19-417a-9c79-7825dbd0e415","subject":"Error contract","status":"open","region":"eu","participants":["qa-076f6e6e5728","qa-cf03f3b864ba"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.713298654Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c0adaf97-cf04-4cb0-8e83-78be5f535040

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d4f5e5e330b449d99d58e8fd5d70dc80
X-Correlation-Id: qa-c0adaf97-cf04-4cb0-8e83-78be5f535040
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0adaf97-cf04-4cb0-8e83-78be5f535040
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-c0adaf97-cf04-4cb0-8e83-78be5f535040"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf074240-77cf-4338-86f1-84d580489c3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf074240-77cf-4338-86f1-84d580489c3d
Content-Type: application/json

--- request body ---
{"handle":"qa-cf03f3b864ba","password":"****"}

--- response: 200 in 51 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf074240-77cf-4338-86f1-84d580489c3d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6993b40-26d3-4047-836d-2f0bb7386732"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-741ecd22-12c2-4aec-87db-a2f7a4ef3f92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-741ecd22-12c2-4aec-87db-a2f7a4ef3f92
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-741ecd22-12c2-4aec-87db-a2f7a4ef3f92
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
correlation: qa-fee03b07-d609-4c0d-b052-75fd59e5c3a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fee03b07-d609-4c0d-b052-75fd59e5c3a1
Content-Type: application/json

--- request body ---
{"handle":"qa-cf03f3b864ba","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fee03b07-d609-4c0d-b052-75fd59e5c3a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fee03b07-d609-4c0d-b052-75fd59e5c3a1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7fe6dbf-3759-4df2-b0fb-5213d4c9cf31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7fe6dbf-3759-4df2-b0fb-5213d4c9cf31
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7fe6dbf-3759-4df2-b0fb-5213d4c9cf31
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
correlation: qa-3462540c-3898-426f-b14a-54a137697025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3462540c-3898-426f-b14a-54a137697025
Content-Type: application/json

--- request body ---
{"handle":"qa-076f6e6e5728","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3462540c-3898-426f-b14a-54a137697025
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3462540c-3898-426f-b14a-54a137697025"}
```
