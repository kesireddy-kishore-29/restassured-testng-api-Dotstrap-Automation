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
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-3631b6f7-d25a-4ab8-a989-f20e0ceb3638` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-847d7dca-35cd-4a56-9466-d8a90b4b3263` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-bee80ab0-6666-41f0-870e-7ac5ab36504d` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-89bba74b-9b83-4771-bb43-d8e53359c74d` |
| 5 | `PATCH /v1/accounts/me` | 415 | 25 | `qa-d8579824-bb31-42b3-814d-0cdc91a1a7c0` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-b7fe320a-2aa1-4829-a595-3198d7b75f5d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-8f43b6d4-cf97-4a45-9ca7-fa38dace8dd1` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-b9eaccdf-3c6b-4dba-84c2-f325c3db0a8a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d63a064f-9578-42bc-becd-cd5268dfc625` |
| 10 | `POST /v1/auth/token` | 401 | 32 | `qa-df66a799-797d-468d-9734-86c379af861d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3631b6f7-d25a-4ab8-a989-f20e0ceb3638

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3631b6f7-d25a-4ab8-a989-f20e0ceb3638
Content-Type: application/json

--- request body ---
{"handle":"qa-52e23d4200e6","displayName":"QA 52e23d4200e6","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3631b6f7-d25a-4ab8-a989-f20e0ceb3638
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 7
Location: /v1/accounts/qa-52e23d4200e6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2c475d73-a890-44c6-8d7d-c7efab48427c","handle":"qa-52e23d4200e6","displayName":"QA 52e23d4200e6","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.086978705Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-847d7dca-35cd-4a56-9466-d8a90b4b3263

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-847d7dca-35cd-4a56-9466-d8a90b4b3263
Content-Type: application/json

--- request body ---
{"handle":"qa-59e53f55c033","displayName":"QA 59e53f55c033","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-847d7dca-35cd-4a56-9466-d8a90b4b3263
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 7
Location: /v1/accounts/qa-59e53f55c033
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b248067-0380-4b2a-8911-9f566935924e","handle":"qa-59e53f55c033","displayName":"QA 59e53f55c033","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.177723765Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bee80ab0-6666-41f0-870e-7ac5ab36504d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee80ab0-6666-41f0-870e-7ac5ab36504d
Content-Type: application/json

--- request body ---
{"handle":"qa-52e23d4200e6","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bee80ab0-6666-41f0-870e-7ac5ab36504d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2c475d73-a890-44c6-8d7d-c7efab48427c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-89bba74b-9b83-4771-bb43-d8e53359c74d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89bba74b-9b83-4771-bb43-d8e53359c74d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59e53f55c033","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-89bba74b-9b83-4771-bb43-d8e53359c74d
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
Location: /v1/conversations/cnv_8208971a-47e4-4f4a-acd3-5e965336213f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8208971a-47e4-4f4a-acd3-5e965336213f","subject":"Error contract","status":"open","region":"eu","participants":["qa-52e23d4200e6","qa-59e53f55c033"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.249748609Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-d8579824-bb31-42b3-814d-0cdc91a1a7c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8579824-bb31-42b3-814d-0cdc91a1a7c0
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8579824-bb31-42b3-814d-0cdc91a1a7c0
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-d8579824-bb31-42b3-814d-0cdc91a1a7c0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b7fe320a-2aa1-4829-a595-3198d7b75f5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7fe320a-2aa1-4829-a595-3198d7b75f5d
Content-Type: application/json

--- request body ---
{"handle":"qa-59e53f55c033","password":"****"}

--- response: 200 in 40 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7fe320a-2aa1-4829-a595-3198d7b75f5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b248067-0380-4b2a-8911-9f566935924e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f43b6d4-cf97-4a45-9ca7-fa38dace8dd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f43b6d4-cf97-4a45-9ca7-fa38dace8dd1
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f43b6d4-cf97-4a45-9ca7-fa38dace8dd1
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
correlation: qa-b9eaccdf-3c6b-4dba-84c2-f325c3db0a8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9eaccdf-3c6b-4dba-84c2-f325c3db0a8a
Content-Type: application/json

--- request body ---
{"handle":"qa-59e53f55c033","password":"****"}

--- response: 401 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9eaccdf-3c6b-4dba-84c2-f325c3db0a8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b9eaccdf-3c6b-4dba-84c2-f325c3db0a8a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d63a064f-9578-42bc-becd-cd5268dfc625

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d63a064f-9578-42bc-becd-cd5268dfc625
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d63a064f-9578-42bc-becd-cd5268dfc625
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
correlation: qa-df66a799-797d-468d-9734-86c379af861d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df66a799-797d-468d-9734-86c379af861d
Content-Type: application/json

--- request body ---
{"handle":"qa-52e23d4200e6","password":"****"}

--- response: 401 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df66a799-797d-468d-9734-86c379af861d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df66a799-797d-468d-9734-86c379af861d"}
```
