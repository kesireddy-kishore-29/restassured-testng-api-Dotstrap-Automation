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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-7ad8bfb5-a14e-47e1-a48e-b01dbea12e6b` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-1bcaf33e-aebb-44bd-9442-37095e7f5ede` |
| 3 | `POST /v1/auth/token` | 200 | 70 | `qa-41c3060c-0872-4e22-a49a-7ebcd97f84e4` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-ac21d582-b7df-4253-8540-cc097f03eb3e` |
| 5 | `GET /v1/credits/balance` | 503 | 16 | `qa-ccd4bd1a-8ce7-464b-bce6-675b612db3a4` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-4b98e027-ab10-4a57-a4a4-808ffd310ff9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-7cc5d708-0f86-4fba-9b0c-07ea46c96568` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-4810cc90-424c-4424-a8ec-4d0c184374af` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-ed623599-0f9f-43c9-ba99-d215a4f8a90b` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-70f285d7-9191-45a1-99f8-375974a6ac1a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7ad8bfb5-a14e-47e1-a48e-b01dbea12e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ad8bfb5-a14e-47e1-a48e-b01dbea12e6b
Content-Type: application/json

--- request body ---
{"handle":"qa-093093b8da9b","displayName":"QA 093093b8da9b","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ad8bfb5-a14e-47e1-a48e-b01dbea12e6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Location: /v1/accounts/qa-093093b8da9b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a16d3d3c-4cc3-41fd-b882-9d22c082aa07","handle":"qa-093093b8da9b","displayName":"QA 093093b8da9b","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.068521199Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1bcaf33e-aebb-44bd-9442-37095e7f5ede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bcaf33e-aebb-44bd-9442-37095e7f5ede
Content-Type: application/json

--- request body ---
{"handle":"qa-c566eb6c4ea0","displayName":"QA c566eb6c4ea0","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bcaf33e-aebb-44bd-9442-37095e7f5ede
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Location: /v1/accounts/qa-c566eb6c4ea0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a282f061-5fc1-4a3a-9630-5e0af3464567","handle":"qa-c566eb6c4ea0","displayName":"QA c566eb6c4ea0","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.126316702Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-41c3060c-0872-4e22-a49a-7ebcd97f84e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41c3060c-0872-4e22-a49a-7ebcd97f84e4
Content-Type: application/json

--- request body ---
{"handle":"qa-093093b8da9b","password":"****"}

--- response: 200 in 70 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-41c3060c-0872-4e22-a49a-7ebcd97f84e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a16d3d3c-4cc3-41fd-b882-9d22c082aa07"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ac21d582-b7df-4253-8540-cc097f03eb3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac21d582-b7df-4253-8540-cc097f03eb3e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c566eb6c4ea0","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac21d582-b7df-4253-8540-cc097f03eb3e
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
Location: /v1/conversations/cnv_348f7cb6-b4ee-4505-a60d-7b615781a93e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_348f7cb6-b4ee-4505-a60d-7b615781a93e","subject":"Error contract","status":"open","region":"eu","participants":["qa-093093b8da9b","qa-c566eb6c4ea0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.251196493Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-ccd4bd1a-8ce7-464b-bce6-675b612db3a4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 9f485c25-b620-4184-a8c9-2cd12446bdd1
X-Correlation-Id: qa-ccd4bd1a-8ce7-464b-bce6-675b612db3a4
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccd4bd1a-8ce7-464b-bce6-675b612db3a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-ccd4bd1a-8ce7-464b-bce6-675b612db3a4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4b98e027-ab10-4a57-a4a4-808ffd310ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b98e027-ab10-4a57-a4a4-808ffd310ff9
Content-Type: application/json

--- request body ---
{"handle":"qa-c566eb6c4ea0","password":"****"}

--- response: 200 in 55 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b98e027-ab10-4a57-a4a4-808ffd310ff9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a282f061-5fc1-4a3a-9630-5e0af3464567"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7cc5d708-0f86-4fba-9b0c-07ea46c96568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cc5d708-0f86-4fba-9b0c-07ea46c96568
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7cc5d708-0f86-4fba-9b0c-07ea46c96568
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
correlation: qa-4810cc90-424c-4424-a8ec-4d0c184374af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4810cc90-424c-4424-a8ec-4d0c184374af
Content-Type: application/json

--- request body ---
{"handle":"qa-c566eb6c4ea0","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4810cc90-424c-4424-a8ec-4d0c184374af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4810cc90-424c-4424-a8ec-4d0c184374af"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed623599-0f9f-43c9-ba99-d215a4f8a90b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed623599-0f9f-43c9-ba99-d215a4f8a90b
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed623599-0f9f-43c9-ba99-d215a4f8a90b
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
correlation: qa-70f285d7-9191-45a1-99f8-375974a6ac1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70f285d7-9191-45a1-99f8-375974a6ac1a
Content-Type: application/json

--- request body ---
{"handle":"qa-093093b8da9b","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70f285d7-9191-45a1-99f8-375974a6ac1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-70f285d7-9191-45a1-99f8-375974a6ac1a"}
```
