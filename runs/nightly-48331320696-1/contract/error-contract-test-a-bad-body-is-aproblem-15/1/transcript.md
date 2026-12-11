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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-e1547316-21ce-4138-9a4a-e5ba43b7520e` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-d780b1c3-9437-45cb-a981-130a166b20bb` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-c4d21289-c69e-4f46-ba04-9bfb3f466f32` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-5c1cb090-8b8a-4520-93fb-f4d953ed0ffa` |
| 5 | `POST /v1/credits/purchases` | 400 | 8 | `qa-d09e3ad5-91e3-4542-9110-cb6cc473e8ed` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-6f892b66-51d1-446b-8594-85bf8d597553` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-472aca92-4839-4305-9c98-9feb4d810de7` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-25889a40-4df6-4a9e-9141-c68733debc77` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-a677bb44-4d49-4d4e-9c20-1ee84c2b00db` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-f4382ca8-a105-4257-baf5-821a0915c165` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e1547316-21ce-4138-9a4a-e5ba43b7520e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1547316-21ce-4138-9a4a-e5ba43b7520e
Content-Type: application/json

--- request body ---
{"handle":"qa-93b76cb377a8","displayName":"QA 93b76cb377a8","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1547316-21ce-4138-9a4a-e5ba43b7520e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Location: /v1/accounts/qa-93b76cb377a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_078d26e8-0f8f-4a0b-a244-864c8e978102","handle":"qa-93b76cb377a8","displayName":"QA 93b76cb377a8","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.172513186Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d780b1c3-9437-45cb-a981-130a166b20bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d780b1c3-9437-45cb-a981-130a166b20bb
Content-Type: application/json

--- request body ---
{"handle":"qa-928eb0e69bd5","displayName":"QA 928eb0e69bd5","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d780b1c3-9437-45cb-a981-130a166b20bb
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
Location: /v1/accounts/qa-928eb0e69bd5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76d11b09-2a6d-4a80-b22c-f088be9067c9","handle":"qa-928eb0e69bd5","displayName":"QA 928eb0e69bd5","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.195989319Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c4d21289-c69e-4f46-ba04-9bfb3f466f32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4d21289-c69e-4f46-ba04-9bfb3f466f32
Content-Type: application/json

--- request body ---
{"handle":"qa-93b76cb377a8","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4d21289-c69e-4f46-ba04-9bfb3f466f32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_078d26e8-0f8f-4a0b-a244-864c8e978102"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5c1cb090-8b8a-4520-93fb-f4d953ed0ffa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c1cb090-8b8a-4520-93fb-f4d953ed0ffa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-928eb0e69bd5","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c1cb090-8b8a-4520-93fb-f4d953ed0ffa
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
Location: /v1/conversations/cnv_85f85743-2496-4126-bfcd-dfcb97822e9f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_85f85743-2496-4126-bfcd-dfcb97822e9f","subject":"Error contract","status":"open","region":"eu","participants":["qa-93b76cb377a8","qa-928eb0e69bd5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.240775409Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d09e3ad5-91e3-4542-9110-cb6cc473e8ed

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b46373b03a274bc4b654ef4ace79b8b7
X-Correlation-Id: qa-d09e3ad5-91e3-4542-9110-cb6cc473e8ed
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d09e3ad5-91e3-4542-9110-cb6cc473e8ed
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-d09e3ad5-91e3-4542-9110-cb6cc473e8ed"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6f892b66-51d1-446b-8594-85bf8d597553

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f892b66-51d1-446b-8594-85bf8d597553
Content-Type: application/json

--- request body ---
{"handle":"qa-928eb0e69bd5","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f892b66-51d1-446b-8594-85bf8d597553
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76d11b09-2a6d-4a80-b22c-f088be9067c9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-472aca92-4839-4305-9c98-9feb4d810de7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-472aca92-4839-4305-9c98-9feb4d810de7
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-472aca92-4839-4305-9c98-9feb4d810de7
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
correlation: qa-25889a40-4df6-4a9e-9141-c68733debc77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25889a40-4df6-4a9e-9141-c68733debc77
Content-Type: application/json

--- request body ---
{"handle":"qa-928eb0e69bd5","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25889a40-4df6-4a9e-9141-c68733debc77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25889a40-4df6-4a9e-9141-c68733debc77"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a677bb44-4d49-4d4e-9c20-1ee84c2b00db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a677bb44-4d49-4d4e-9c20-1ee84c2b00db
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a677bb44-4d49-4d4e-9c20-1ee84c2b00db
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
correlation: qa-f4382ca8-a105-4257-baf5-821a0915c165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4382ca8-a105-4257-baf5-821a0915c165
Content-Type: application/json

--- request body ---
{"handle":"qa-93b76cb377a8","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4382ca8-a105-4257-baf5-821a0915c165
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4382ca8-a105-4257-baf5-821a0915c165"}
```
