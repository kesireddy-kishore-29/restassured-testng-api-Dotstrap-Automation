# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-f2ae7c07-6ba8-4ade-b21b-d808c2a56bae` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-3cb19b44-1554-45b5-9d1d-1b7ebe46615b` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-ca5962f5-af65-45a6-b20f-13c408c29a69` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-b400a6e9-513d-4c2e-ba33-5ce921a53be6` |
| 5 | `POST /v1/conversations` | 400 | 24 | `qa-55c8539c-e4eb-431f-b629-bfea19f89e17` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-d4b33a60-ec16-4f25-bf36-a4869eececc5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-60435ae9-8525-46b2-a98f-e7e76042cec7` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-021f3630-fb51-47be-befd-5f6c062a8237` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-a5994c96-e0d3-4409-a0ba-b8cb881b1879` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-9cd34b3b-d734-467b-b573-9a82d82efaac` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f2ae7c07-6ba8-4ade-b21b-d808c2a56bae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2ae7c07-6ba8-4ade-b21b-d808c2a56bae
Content-Type: application/json

--- request body ---
{"handle":"qa-3c7b13d0511d","displayName":"QA 3c7b13d0511d","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2ae7c07-6ba8-4ade-b21b-d808c2a56bae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Location: /v1/accounts/qa-3c7b13d0511d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1e44750-78f1-457a-b635-1b6f1a64f8ec","handle":"qa-3c7b13d0511d","displayName":"QA 3c7b13d0511d","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.825120807Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3cb19b44-1554-45b5-9d1d-1b7ebe46615b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cb19b44-1554-45b5-9d1d-1b7ebe46615b
Content-Type: application/json

--- request body ---
{"handle":"qa-610c97814fee","displayName":"QA 610c97814fee","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cb19b44-1554-45b5-9d1d-1b7ebe46615b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Location: /v1/accounts/qa-610c97814fee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_03c9bc05-e3af-44af-9964-1c3eec596f89","handle":"qa-610c97814fee","displayName":"QA 610c97814fee","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.899978239Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ca5962f5-af65-45a6-b20f-13c408c29a69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca5962f5-af65-45a6-b20f-13c408c29a69
Content-Type: application/json

--- request body ---
{"handle":"qa-3c7b13d0511d","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca5962f5-af65-45a6-b20f-13c408c29a69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1e44750-78f1-457a-b635-1b6f1a64f8ec"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b400a6e9-513d-4c2e-ba33-5ce921a53be6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b400a6e9-513d-4c2e-ba33-5ce921a53be6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-610c97814fee","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b400a6e9-513d-4c2e-ba33-5ce921a53be6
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
Location: /v1/conversations/cnv_9e3998af-c40b-43e5-85fa-e1d049f8badf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9e3998af-c40b-43e5-85fa-e1d049f8badf","subject":"Error contract","status":"open","region":"eu","participants":["qa-3c7b13d0511d","qa-610c97814fee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.029662571Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-55c8539c-e4eb-431f-b629-bfea19f89e17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c8539c-e4eb-431f-b629-bfea19f89e17
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55c8539c-e4eb-431f-b629-bfea19f89e17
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-55c8539c-e4eb-431f-b629-bfea19f89e17"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d4b33a60-ec16-4f25-bf36-a4869eececc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4b33a60-ec16-4f25-bf36-a4869eececc5
Content-Type: application/json

--- request body ---
{"handle":"qa-610c97814fee","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4b33a60-ec16-4f25-bf36-a4869eececc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_03c9bc05-e3af-44af-9964-1c3eec596f89"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-60435ae9-8525-46b2-a98f-e7e76042cec7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60435ae9-8525-46b2-a98f-e7e76042cec7
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-60435ae9-8525-46b2-a98f-e7e76042cec7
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
correlation: qa-021f3630-fb51-47be-befd-5f6c062a8237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-021f3630-fb51-47be-befd-5f6c062a8237
Content-Type: application/json

--- request body ---
{"handle":"qa-610c97814fee","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-021f3630-fb51-47be-befd-5f6c062a8237
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-021f3630-fb51-47be-befd-5f6c062a8237"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a5994c96-e0d3-4409-a0ba-b8cb881b1879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5994c96-e0d3-4409-a0ba-b8cb881b1879
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a5994c96-e0d3-4409-a0ba-b8cb881b1879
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
correlation: qa-9cd34b3b-d734-467b-b573-9a82d82efaac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cd34b3b-d734-467b-b573-9a82d82efaac
Content-Type: application/json

--- request body ---
{"handle":"qa-3c7b13d0511d","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cd34b3b-d734-467b-b573-9a82d82efaac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9cd34b3b-d734-467b-b573-9a82d82efaac"}
```
