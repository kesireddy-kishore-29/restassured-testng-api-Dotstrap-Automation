# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-fd6609b8-3b3c-4187-a715-c167197e5e03` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-8e0f397e-f2c7-44ca-b251-6db061e56939` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-d9d3de20-7a9a-43a5-8213-b5f6171a7cfa` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-8b43625f-222e-407d-91ff-848ee53cd268` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 18 | `qa-ce7bfd75-3a01-45c5-b37e-7ea89dd22214` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-3c153fc1-2ed2-4888-855f-8c120e2185fd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-057ead88-ce73-4344-9083-1d711a4249a6` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-883a9cc0-4394-45fa-952f-2c8ef6a14225` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-02b29d35-eef3-450c-a629-f58553e91821` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-0e6a030c-4ce5-4826-b788-84f43f2ac263` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fd6609b8-3b3c-4187-a715-c167197e5e03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd6609b8-3b3c-4187-a715-c167197e5e03
Content-Type: application/json

--- request body ---
{"handle":"qa-270acddab1a8","displayName":"QA 270acddab1a8","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd6609b8-3b3c-4187-a715-c167197e5e03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 8
Location: /v1/accounts/qa-270acddab1a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c3976e9-01b5-4c99-80bb-8c4dd181a2ec","handle":"qa-270acddab1a8","displayName":"QA 270acddab1a8","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.725727448Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8e0f397e-f2c7-44ca-b251-6db061e56939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e0f397e-f2c7-44ca-b251-6db061e56939
Content-Type: application/json

--- request body ---
{"handle":"qa-13f40dce3e23","displayName":"QA 13f40dce3e23","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e0f397e-f2c7-44ca-b251-6db061e56939
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 8
Location: /v1/accounts/qa-13f40dce3e23
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c3019f7-c031-499f-9e66-2ba896e2ccec","handle":"qa-13f40dce3e23","displayName":"QA 13f40dce3e23","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.755458819Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d9d3de20-7a9a-43a5-8213-b5f6171a7cfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9d3de20-7a9a-43a5-8213-b5f6171a7cfa
Content-Type: application/json

--- request body ---
{"handle":"qa-270acddab1a8","password":"****"}

--- response: 200 in 48 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9d3de20-7a9a-43a5-8213-b5f6171a7cfa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c3976e9-01b5-4c99-80bb-8c4dd181a2ec"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8b43625f-222e-407d-91ff-848ee53cd268

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b43625f-222e-407d-91ff-848ee53cd268
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-13f40dce3e23","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b43625f-222e-407d-91ff-848ee53cd268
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
Location: /v1/conversations/cnv_5fe0864a-07a5-4047-88e9-2728c7ed11a6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5fe0864a-07a5-4047-88e9-2728c7ed11a6","subject":"Error contract","status":"open","region":"eu","participants":["qa-270acddab1a8","qa-13f40dce3e23"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.860983652Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5fe0864a-07a5-4047-88e9-2728c7ed11a6/messages
correlation: qa-ce7bfd75-3a01-45c5-b37e-7ea89dd22214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce7bfd75-3a01-45c5-b37e-7ea89dd22214
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce7bfd75-3a01-45c5-b37e-7ea89dd22214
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_5fe0864a-07a5-4047-88e9-2728c7ed11a6/messages","correlationId":"qa-ce7bfd75-3a01-45c5-b37e-7ea89dd22214","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3c153fc1-2ed2-4888-855f-8c120e2185fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c153fc1-2ed2-4888-855f-8c120e2185fd
Content-Type: application/json

--- request body ---
{"handle":"qa-13f40dce3e23","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c153fc1-2ed2-4888-855f-8c120e2185fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c3019f7-c031-499f-9e66-2ba896e2ccec"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-057ead88-ce73-4344-9083-1d711a4249a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-057ead88-ce73-4344-9083-1d711a4249a6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-057ead88-ce73-4344-9083-1d711a4249a6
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
correlation: qa-883a9cc0-4394-45fa-952f-2c8ef6a14225

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-883a9cc0-4394-45fa-952f-2c8ef6a14225
Content-Type: application/json

--- request body ---
{"handle":"qa-13f40dce3e23","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-883a9cc0-4394-45fa-952f-2c8ef6a14225
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-883a9cc0-4394-45fa-952f-2c8ef6a14225"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-02b29d35-eef3-450c-a629-f58553e91821

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b29d35-eef3-450c-a629-f58553e91821
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-02b29d35-eef3-450c-a629-f58553e91821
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
correlation: qa-0e6a030c-4ce5-4826-b788-84f43f2ac263

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e6a030c-4ce5-4826-b788-84f43f2ac263
Content-Type: application/json

--- request body ---
{"handle":"qa-270acddab1a8","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e6a030c-4ce5-4826-b788-84f43f2ac263
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e6a030c-4ce5-4826-b788-84f43f2ac263"}
```
