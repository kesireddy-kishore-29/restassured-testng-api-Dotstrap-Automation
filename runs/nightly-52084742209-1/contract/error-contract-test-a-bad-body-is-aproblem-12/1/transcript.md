# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-5601b86f-4447-464d-bac8-dfbf8eea4b51` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-b1afc799-88b0-4bc9-b3a0-9feffa29cd0c` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-b3733023-682a-42eb-80c7-10dd01e360a8` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-3f253e71-2ba1-4aa8-8e16-8bb28cf0c4c1` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 26 | `qa-60ff99e4-dca7-458b-b7f5-dd99ee47e721` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-f863751d-0612-41d4-b027-a0f6bbfc9873` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-aacfdb00-f81d-46f8-b298-05c14780872b` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-5df3a5c9-f894-4392-96a6-1386b1f53727` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ea9c4885-7254-4725-a711-1284437e2302` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-62aea482-b870-4f83-8198-e5d118b04cbe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5601b86f-4447-464d-bac8-dfbf8eea4b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5601b86f-4447-464d-bac8-dfbf8eea4b51
Content-Type: application/json

--- request body ---
{"handle":"qa-57a58dcc9f39","displayName":"QA 57a58dcc9f39","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5601b86f-4447-464d-bac8-dfbf8eea4b51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Location: /v1/accounts/qa-57a58dcc9f39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a54de2b-4295-4eca-a228-b66d082510e6","handle":"qa-57a58dcc9f39","displayName":"QA 57a58dcc9f39","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.294060781Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b1afc799-88b0-4bc9-b3a0-9feffa29cd0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1afc799-88b0-4bc9-b3a0-9feffa29cd0c
Content-Type: application/json

--- request body ---
{"handle":"qa-ff4efc78b029","displayName":"QA ff4efc78b029","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1afc799-88b0-4bc9-b3a0-9feffa29cd0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Location: /v1/accounts/qa-ff4efc78b029
X-Served-Region: eu
Content-Length: 181

{"id":"acc_38ff6ff2-50b8-435e-bcd6-470a3aa9cf24","handle":"qa-ff4efc78b029","displayName":"QA ff4efc78b029","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.324075858Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b3733023-682a-42eb-80c7-10dd01e360a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3733023-682a-42eb-80c7-10dd01e360a8
Content-Type: application/json

--- request body ---
{"handle":"qa-57a58dcc9f39","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3733023-682a-42eb-80c7-10dd01e360a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a54de2b-4295-4eca-a228-b66d082510e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3f253e71-2ba1-4aa8-8e16-8bb28cf0c4c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f253e71-2ba1-4aa8-8e16-8bb28cf0c4c1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ff4efc78b029","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f253e71-2ba1-4aa8-8e16-8bb28cf0c4c1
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
Location: /v1/conversations/cnv_5dc08fe1-8cc6-4f8f-a0c6-38c4cae373ff
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5dc08fe1-8cc6-4f8f-a0c6-38c4cae373ff","subject":"Error contract","status":"open","region":"eu","participants":["qa-57a58dcc9f39","qa-ff4efc78b029"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.348852403Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5dc08fe1-8cc6-4f8f-a0c6-38c4cae373ff/messages
correlation: qa-60ff99e4-dca7-458b-b7f5-dd99ee47e721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60ff99e4-dca7-458b-b7f5-dd99ee47e721
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60ff99e4-dca7-458b-b7f5-dd99ee47e721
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_5dc08fe1-8cc6-4f8f-a0c6-38c4cae373ff/messages","correlationId":"qa-60ff99e4-dca7-458b-b7f5-dd99ee47e721"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f863751d-0612-41d4-b027-a0f6bbfc9873

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f863751d-0612-41d4-b027-a0f6bbfc9873
Content-Type: application/json

--- request body ---
{"handle":"qa-ff4efc78b029","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f863751d-0612-41d4-b027-a0f6bbfc9873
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_38ff6ff2-50b8-435e-bcd6-470a3aa9cf24"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aacfdb00-f81d-46f8-b298-05c14780872b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aacfdb00-f81d-46f8-b298-05c14780872b
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aacfdb00-f81d-46f8-b298-05c14780872b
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
correlation: qa-5df3a5c9-f894-4392-96a6-1386b1f53727

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5df3a5c9-f894-4392-96a6-1386b1f53727
Content-Type: application/json

--- request body ---
{"handle":"qa-ff4efc78b029","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5df3a5c9-f894-4392-96a6-1386b1f53727
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5df3a5c9-f894-4392-96a6-1386b1f53727"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea9c4885-7254-4725-a711-1284437e2302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9c4885-7254-4725-a711-1284437e2302
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea9c4885-7254-4725-a711-1284437e2302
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
correlation: qa-62aea482-b870-4f83-8198-e5d118b04cbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62aea482-b870-4f83-8198-e5d118b04cbe
Content-Type: application/json

--- request body ---
{"handle":"qa-57a58dcc9f39","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62aea482-b870-4f83-8198-e5d118b04cbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-62aea482-b870-4f83-8198-e5d118b04cbe"}
```
