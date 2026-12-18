# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-72dc7039-89fa-4977-bec2-89ebd5772b94` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-cdf16487-2396-497e-a2d9-f018760b7d0f` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-30ece635-0a9b-480f-993f-4f55117eee3c` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-c92e92f6-ff03-40bf-aec2-ec763feb09b0` |
| 5 | `POST /v1/conversations` | 422 | 16 | `qa-4f87c7a1-2eca-447e-aa14-cf9ea2884dae` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-2e0695b5-9115-44e5-a765-f666631df91f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-b30a4c19-5525-44be-8a5c-79acdbbfa691` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-99ab9e3d-9557-400c-ac1f-a9a65c64ad49` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-2509f48c-27ae-40e3-b418-4ecdac74d186` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-f1d02435-fb5a-44aa-808f-61e8fb4b730f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-72dc7039-89fa-4977-bec2-89ebd5772b94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72dc7039-89fa-4977-bec2-89ebd5772b94
Content-Type: application/json

--- request body ---
{"handle":"qa-2428cffe1e1a","displayName":"QA 2428cffe1e1a","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-72dc7039-89fa-4977-bec2-89ebd5772b94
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
Location: /v1/accounts/qa-2428cffe1e1a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_52288e1c-e4b1-40d8-83ed-1115aba82dee","handle":"qa-2428cffe1e1a","displayName":"QA 2428cffe1e1a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.458600660Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cdf16487-2396-497e-a2d9-f018760b7d0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdf16487-2396-497e-a2d9-f018760b7d0f
Content-Type: application/json

--- request body ---
{"handle":"qa-0c748e34ca4a","displayName":"QA 0c748e34ca4a","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdf16487-2396-497e-a2d9-f018760b7d0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Location: /v1/accounts/qa-0c748e34ca4a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ec864680-1624-46c2-8852-601914c16198","handle":"qa-0c748e34ca4a","displayName":"QA 0c748e34ca4a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.517617258Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-30ece635-0a9b-480f-993f-4f55117eee3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30ece635-0a9b-480f-993f-4f55117eee3c
Content-Type: application/json

--- request body ---
{"handle":"qa-2428cffe1e1a","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-30ece635-0a9b-480f-993f-4f55117eee3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_52288e1c-e4b1-40d8-83ed-1115aba82dee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c92e92f6-ff03-40bf-aec2-ec763feb09b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c92e92f6-ff03-40bf-aec2-ec763feb09b0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0c748e34ca4a","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-c92e92f6-ff03-40bf-aec2-ec763feb09b0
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
Location: /v1/conversations/cnv_117bf673-d7b7-44d1-8ce2-d8a5104e569d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_117bf673-d7b7-44d1-8ce2-d8a5104e569d","subject":"Error contract","status":"open","region":"eu","participants":["qa-2428cffe1e1a","qa-0c748e34ca4a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.607946145Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4f87c7a1-2eca-447e-aa14-cf9ea2884dae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f87c7a1-2eca-447e-aa14-cf9ea2884dae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0c748e34ca4a","subject":" ","message":"Hi"}

--- response: 422 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f87c7a1-2eca-447e-aa14-cf9ea2884dae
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-4f87c7a1-2eca-447e-aa14-cf9ea2884dae","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2e0695b5-9115-44e5-a765-f666631df91f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e0695b5-9115-44e5-a765-f666631df91f
Content-Type: application/json

--- request body ---
{"handle":"qa-0c748e34ca4a","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e0695b5-9115-44e5-a765-f666631df91f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ec864680-1624-46c2-8852-601914c16198"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b30a4c19-5525-44be-8a5c-79acdbbfa691

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b30a4c19-5525-44be-8a5c-79acdbbfa691
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b30a4c19-5525-44be-8a5c-79acdbbfa691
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
correlation: qa-99ab9e3d-9557-400c-ac1f-a9a65c64ad49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99ab9e3d-9557-400c-ac1f-a9a65c64ad49
Content-Type: application/json

--- request body ---
{"handle":"qa-0c748e34ca4a","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99ab9e3d-9557-400c-ac1f-a9a65c64ad49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99ab9e3d-9557-400c-ac1f-a9a65c64ad49"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2509f48c-27ae-40e3-b418-4ecdac74d186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2509f48c-27ae-40e3-b418-4ecdac74d186
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2509f48c-27ae-40e3-b418-4ecdac74d186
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
correlation: qa-f1d02435-fb5a-44aa-808f-61e8fb4b730f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1d02435-fb5a-44aa-808f-61e8fb4b730f
Content-Type: application/json

--- request body ---
{"handle":"qa-2428cffe1e1a","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1d02435-fb5a-44aa-808f-61e8fb4b730f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1d02435-fb5a-44aa-808f-61e8fb4b730f"}
```
