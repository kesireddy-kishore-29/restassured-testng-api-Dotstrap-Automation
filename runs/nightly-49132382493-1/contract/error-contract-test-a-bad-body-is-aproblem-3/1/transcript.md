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
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-127a0a41-036e-4056-80ff-81204f978312` |
| 2 | `POST /v1/accounts` | 201 | 55 | `qa-296c8659-8ec6-4e18-8b69-83c5f988d0eb` |
| 3 | `POST /v1/auth/token` | 200 | 74 | `qa-88182eff-fbe4-4540-bda3-be7593f30bad` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-f225e984-827c-4d51-a9a2-3ee66020541d` |
| 5 | `POST /v1/accounts` | 400 | 30 | `qa-38a9843d-2a9c-4ff0-afe7-4f593d25142d` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-580fbc17-469d-42a0-b5bd-ff7e68cb4e7b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-59e2ecb1-f224-46cc-9e04-3531806979cf` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-b1ee9745-7d8e-465d-b30a-ef551832c7ce` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-d8de7831-a953-419e-bf00-538a6828726d` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-e831494b-31ac-4b3d-aa41-e82c22165ca7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-127a0a41-036e-4056-80ff-81204f978312

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-127a0a41-036e-4056-80ff-81204f978312
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6969d7ec8d","displayName":"QA ec6969d7ec8d","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-127a0a41-036e-4056-80ff-81204f978312
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-ec6969d7ec8d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef3cd55f-7241-470c-9eb4-d927f95760e6","handle":"qa-ec6969d7ec8d","displayName":"QA ec6969d7ec8d","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.290102077Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-296c8659-8ec6-4e18-8b69-83c5f988d0eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-296c8659-8ec6-4e18-8b69-83c5f988d0eb
Content-Type: application/json

--- request body ---
{"handle":"qa-2085264124d3","displayName":"QA 2085264124d3","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-296c8659-8ec6-4e18-8b69-83c5f988d0eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-2085264124d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1037ed10-e468-4d61-8a07-6b9eb35b3ad3","handle":"qa-2085264124d3","displayName":"QA 2085264124d3","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.363317443Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-88182eff-fbe4-4540-bda3-be7593f30bad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88182eff-fbe4-4540-bda3-be7593f30bad
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6969d7ec8d","password":"****"}

--- response: 200 in 74 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-88182eff-fbe4-4540-bda3-be7593f30bad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef3cd55f-7241-470c-9eb4-d927f95760e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f225e984-827c-4d51-a9a2-3ee66020541d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f225e984-827c-4d51-a9a2-3ee66020541d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2085264124d3","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-f225e984-827c-4d51-a9a2-3ee66020541d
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
Location: /v1/conversations/cnv_09dd0b18-6da8-465b-a6b6-58a858fd8de4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_09dd0b18-6da8-465b-a6b6-58a858fd8de4","subject":"Error contract","status":"open","region":"eu","participants":["qa-ec6969d7ec8d","qa-2085264124d3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.508644116Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-38a9843d-2a9c-4ff0-afe7-4f593d25142d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38a9843d-2a9c-4ff0-afe7-4f593d25142d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38a9843d-2a9c-4ff0-afe7-4f593d25142d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-38a9843d-2a9c-4ff0-afe7-4f593d25142d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-580fbc17-469d-42a0-b5bd-ff7e68cb4e7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-580fbc17-469d-42a0-b5bd-ff7e68cb4e7b
Content-Type: application/json

--- request body ---
{"handle":"qa-2085264124d3","password":"****"}

--- response: 200 in 52 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-580fbc17-469d-42a0-b5bd-ff7e68cb4e7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1037ed10-e468-4d61-8a07-6b9eb35b3ad3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59e2ecb1-f224-46cc-9e04-3531806979cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59e2ecb1-f224-46cc-9e04-3531806979cf
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59e2ecb1-f224-46cc-9e04-3531806979cf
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
correlation: qa-b1ee9745-7d8e-465d-b30a-ef551832c7ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1ee9745-7d8e-465d-b30a-ef551832c7ce
Content-Type: application/json

--- request body ---
{"handle":"qa-2085264124d3","password":"****"}

--- response: 401 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1ee9745-7d8e-465d-b30a-ef551832c7ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1ee9745-7d8e-465d-b30a-ef551832c7ce"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d8de7831-a953-419e-bf00-538a6828726d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8de7831-a953-419e-bf00-538a6828726d
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d8de7831-a953-419e-bf00-538a6828726d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e831494b-31ac-4b3d-aa41-e82c22165ca7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e831494b-31ac-4b3d-aa41-e82c22165ca7
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6969d7ec8d","password":"****"}

--- response: 401 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e831494b-31ac-4b3d-aa41-e82c22165ca7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e831494b-31ac-4b3d-aa41-e82c22165ca7"}
```
