# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 60 | `qa-42a42d99-1e1e-4a7a-b54e-03f4be7092d7` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-bd6621be-774a-42cf-a6c2-154a4104484b` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-774cb902-a5ca-4486-b97e-5986810c344f` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-3f2c482b-6ec0-4f5b-ba34-3c2743d5786a` |
| 5 | `GET /v1/conversations` | 503 | 26 | `qa-967f070e-8c73-43c4-97cc-7fa8fba4ed14` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-f0bc6dad-7dab-471b-b1fd-4e3f6b9322dd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8ead942d-80d8-411e-ab2a-48cd0ec83506` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-4c811217-58a4-4a97-806a-ba97d0ddfe5d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-35f54289-e770-4672-8da6-d3d89da3e1d0` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-e1444dea-c572-43e8-907b-94502b9ee455` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-42a42d99-1e1e-4a7a-b54e-03f4be7092d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42a42d99-1e1e-4a7a-b54e-03f4be7092d7
Content-Type: application/json

--- request body ---
{"handle":"qa-c91109647ef9","displayName":"QA c91109647ef9","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-42a42d99-1e1e-4a7a-b54e-03f4be7092d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Location: /v1/accounts/qa-c91109647ef9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94279da9-2f97-45ad-9f97-8c04498087cd","handle":"qa-c91109647ef9","displayName":"QA c91109647ef9","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.623906043Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bd6621be-774a-42cf-a6c2-154a4104484b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd6621be-774a-42cf-a6c2-154a4104484b
Content-Type: application/json

--- request body ---
{"handle":"qa-a59e60d64523","displayName":"QA a59e60d64523","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd6621be-774a-42cf-a6c2-154a4104484b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Location: /v1/accounts/qa-a59e60d64523
X-Served-Region: eu
Content-Length: 181

{"id":"acc_de6c2acf-8765-4249-925e-2f6aa4bf1d20","handle":"qa-a59e60d64523","displayName":"QA a59e60d64523","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.659323457Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-774cb902-a5ca-4486-b97e-5986810c344f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-774cb902-a5ca-4486-b97e-5986810c344f
Content-Type: application/json

--- request body ---
{"handle":"qa-c91109647ef9","password":"****"}

--- response: 200 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-774cb902-a5ca-4486-b97e-5986810c344f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94279da9-2f97-45ad-9f97-8c04498087cd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3f2c482b-6ec0-4f5b-ba34-3c2743d5786a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f2c482b-6ec0-4f5b-ba34-3c2743d5786a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a59e60d64523","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f2c482b-6ec0-4f5b-ba34-3c2743d5786a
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
Location: /v1/conversations/cnv_01a75075-e1c9-45be-bbfa-960ea7f2010d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_01a75075-e1c9-45be-bbfa-960ea7f2010d","subject":"Error contract","status":"open","region":"eu","participants":["qa-c91109647ef9","qa-a59e60d64523"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.838679085Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-967f070e-8c73-43c4-97cc-7fa8fba4ed14

--- request headers ---
Accept: application/json
X-Fault-Key: fdb997f3-4ac9-4c7a-8d43-9ee2015f15fe
X-Fault: unavailable-once
X-Correlation-Id: qa-967f070e-8c73-43c4-97cc-7fa8fba4ed14
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-967f070e-8c73-43c4-97cc-7fa8fba4ed14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-967f070e-8c73-43c4-97cc-7fa8fba4ed14"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f0bc6dad-7dab-471b-b1fd-4e3f6b9322dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0bc6dad-7dab-471b-b1fd-4e3f6b9322dd
Content-Type: application/json

--- request body ---
{"handle":"qa-a59e60d64523","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0bc6dad-7dab-471b-b1fd-4e3f6b9322dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_de6c2acf-8765-4249-925e-2f6aa4bf1d20"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ead942d-80d8-411e-ab2a-48cd0ec83506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ead942d-80d8-411e-ab2a-48cd0ec83506
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ead942d-80d8-411e-ab2a-48cd0ec83506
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
correlation: qa-4c811217-58a4-4a97-806a-ba97d0ddfe5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c811217-58a4-4a97-806a-ba97d0ddfe5d
Content-Type: application/json

--- request body ---
{"handle":"qa-a59e60d64523","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c811217-58a4-4a97-806a-ba97d0ddfe5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c811217-58a4-4a97-806a-ba97d0ddfe5d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35f54289-e770-4672-8da6-d3d89da3e1d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35f54289-e770-4672-8da6-d3d89da3e1d0
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35f54289-e770-4672-8da6-d3d89da3e1d0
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
correlation: qa-e1444dea-c572-43e8-907b-94502b9ee455

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1444dea-c572-43e8-907b-94502b9ee455
Content-Type: application/json

--- request body ---
{"handle":"qa-c91109647ef9","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1444dea-c572-43e8-907b-94502b9ee455
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1444dea-c572-43e8-907b-94502b9ee455"}
```
