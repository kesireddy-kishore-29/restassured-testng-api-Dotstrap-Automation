# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-f3e1cd78-0e43-4226-a384-d711d3c35378` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-5e5ffc9b-209a-4295-9671-2f3fe6589620` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-426e3843-ac88-41cc-91c7-b6b22033a420` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-b0082c66-9b1a-4cd5-b1de-1046df1e20d4` |
| 5 | `GET /v1/credits/balance` | 503 | 21 | `qa-c11882c6-9614-4dbb-be3d-da61fa3b1195` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-32b83e5a-f3ff-4aaf-ab3e-85b8272e81be` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f63776d4-4808-4343-8ad0-b7e5725d2738` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-5ecd1238-b6bb-4805-a2b8-450dc9cc2722` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-e4f53b77-9e88-4bdf-89ff-2386d1e1548c` |
| 10 | `POST /v1/auth/token` | 401 | 67 | `qa-381ddf8d-ba08-4b71-b2b3-ec8915dd5aff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f3e1cd78-0e43-4226-a384-d711d3c35378

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3e1cd78-0e43-4226-a384-d711d3c35378
Content-Type: application/json

--- request body ---
{"handle":"qa-e28c9301260b","displayName":"QA e28c9301260b","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3e1cd78-0e43-4226-a384-d711d3c35378
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 6
Location: /v1/accounts/qa-e28c9301260b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d454af0-3c1d-47f0-99d4-065451d69aac","handle":"qa-e28c9301260b","displayName":"QA e28c9301260b","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.977810332Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e5ffc9b-209a-4295-9671-2f3fe6589620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e5ffc9b-209a-4295-9671-2f3fe6589620
Content-Type: application/json

--- request body ---
{"handle":"qa-93f7255a63f9","displayName":"QA 93f7255a63f9","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e5ffc9b-209a-4295-9671-2f3fe6589620
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 6
Location: /v1/accounts/qa-93f7255a63f9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cf361317-abde-422b-8ef1-0609e2d70780","handle":"qa-93f7255a63f9","displayName":"QA 93f7255a63f9","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.022978370Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-426e3843-ac88-41cc-91c7-b6b22033a420

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426e3843-ac88-41cc-91c7-b6b22033a420
Content-Type: application/json

--- request body ---
{"handle":"qa-e28c9301260b","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-426e3843-ac88-41cc-91c7-b6b22033a420
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1d454af0-3c1d-47f0-99d4-065451d69aac"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b0082c66-9b1a-4cd5-b1de-1046df1e20d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0082c66-9b1a-4cd5-b1de-1046df1e20d4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-93f7255a63f9","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0082c66-9b1a-4cd5-b1de-1046df1e20d4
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
Location: /v1/conversations/cnv_337f9485-4e2f-4664-b8a4-f98b452e0e9d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_337f9485-4e2f-4664-b8a4-f98b452e0e9d","subject":"Error contract","status":"open","region":"eu","participants":["qa-e28c9301260b","qa-93f7255a63f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.119418843Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-c11882c6-9614-4dbb-be3d-da61fa3b1195

--- request headers ---
Accept: application/json
X-Fault-Key: 9ad00201-c488-4e85-970e-fdabd0a9f426
X-Fault: unavailable-once
X-Correlation-Id: qa-c11882c6-9614-4dbb-be3d-da61fa3b1195
Content-Type: application/json

--- response: 503 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c11882c6-9614-4dbb-be3d-da61fa3b1195
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-c11882c6-9614-4dbb-be3d-da61fa3b1195"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-32b83e5a-f3ff-4aaf-ab3e-85b8272e81be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32b83e5a-f3ff-4aaf-ab3e-85b8272e81be
Content-Type: application/json

--- request body ---
{"handle":"qa-93f7255a63f9","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-32b83e5a-f3ff-4aaf-ab3e-85b8272e81be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cf361317-abde-422b-8ef1-0609e2d70780"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f63776d4-4808-4343-8ad0-b7e5725d2738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f63776d4-4808-4343-8ad0-b7e5725d2738
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f63776d4-4808-4343-8ad0-b7e5725d2738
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
correlation: qa-5ecd1238-b6bb-4805-a2b8-450dc9cc2722

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ecd1238-b6bb-4805-a2b8-450dc9cc2722
Content-Type: application/json

--- request body ---
{"handle":"qa-93f7255a63f9","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ecd1238-b6bb-4805-a2b8-450dc9cc2722
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5ecd1238-b6bb-4805-a2b8-450dc9cc2722"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4f53b77-9e88-4bdf-89ff-2386d1e1548c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4f53b77-9e88-4bdf-89ff-2386d1e1548c
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4f53b77-9e88-4bdf-89ff-2386d1e1548c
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
correlation: qa-381ddf8d-ba08-4b71-b2b3-ec8915dd5aff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-381ddf8d-ba08-4b71-b2b3-ec8915dd5aff
Content-Type: application/json

--- request body ---
{"handle":"qa-e28c9301260b","password":"****"}

--- response: 401 in 67 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-381ddf8d-ba08-4b71-b2b3-ec8915dd5aff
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-381ddf8d-ba08-4b71-b2b3-ec8915dd5aff"}
```
