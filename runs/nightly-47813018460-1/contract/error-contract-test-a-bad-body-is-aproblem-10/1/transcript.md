# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-3bfd4153-fc53-4df7-98b9-dcce04d07dcc` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-4d847c81-2ed6-45ae-9a23-289f955ad46c` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-87c57d6d-44d2-4fd4-80a4-9aa0713fde14` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-2f4ccd2c-5cb3-4803-91ce-ac03c70f2976` |
| 5 | `POST /v1/conversations` | 415 | 18 | `qa-8415790f-20b2-436b-b8ee-d8f1429450fd` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-4ec61080-f8b3-4271-aa4a-47e5c2664b75` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-0237a40d-8fdb-49cc-ad0f-9855cdd3e442` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-3cbf33e8-0182-430f-a1bc-e44a57bac66e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-59c7dfc1-02d6-4409-a000-2cbb54d5bfa3` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-2d44261c-7611-4668-97d3-cc9911bcfa2e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3bfd4153-fc53-4df7-98b9-dcce04d07dcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bfd4153-fc53-4df7-98b9-dcce04d07dcc
Content-Type: application/json

--- request body ---
{"handle":"qa-3a5b300d6d63","displayName":"QA 3a5b300d6d63","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bfd4153-fc53-4df7-98b9-dcce04d07dcc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Location: /v1/accounts/qa-3a5b300d6d63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a93977d6-f8a2-4ff4-9fba-106c9de0c2f6","handle":"qa-3a5b300d6d63","displayName":"QA 3a5b300d6d63","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.827379722Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4d847c81-2ed6-45ae-9a23-289f955ad46c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d847c81-2ed6-45ae-9a23-289f955ad46c
Content-Type: application/json

--- request body ---
{"handle":"qa-52050edb876e","displayName":"QA 52050edb876e","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d847c81-2ed6-45ae-9a23-289f955ad46c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Location: /v1/accounts/qa-52050edb876e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94743f58-c64c-4209-8b1e-20f230fc3d06","handle":"qa-52050edb876e","displayName":"QA 52050edb876e","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.876413997Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-87c57d6d-44d2-4fd4-80a4-9aa0713fde14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87c57d6d-44d2-4fd4-80a4-9aa0713fde14
Content-Type: application/json

--- request body ---
{"handle":"qa-3a5b300d6d63","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-87c57d6d-44d2-4fd4-80a4-9aa0713fde14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a93977d6-f8a2-4ff4-9fba-106c9de0c2f6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2f4ccd2c-5cb3-4803-91ce-ac03c70f2976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f4ccd2c-5cb3-4803-91ce-ac03c70f2976
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-52050edb876e","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f4ccd2c-5cb3-4803-91ce-ac03c70f2976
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
Location: /v1/conversations/cnv_f6af6546-1e56-460b-8821-73bfe2878dbd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f6af6546-1e56-460b-8821-73bfe2878dbd","subject":"Error contract","status":"open","region":"eu","participants":["qa-3a5b300d6d63","qa-52050edb876e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.983017663Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8415790f-20b2-436b-b8ee-d8f1429450fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8415790f-20b2-436b-b8ee-d8f1429450fd
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8415790f-20b2-436b-b8ee-d8f1429450fd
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-8415790f-20b2-436b-b8ee-d8f1429450fd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4ec61080-f8b3-4271-aa4a-47e5c2664b75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ec61080-f8b3-4271-aa4a-47e5c2664b75
Content-Type: application/json

--- request body ---
{"handle":"qa-52050edb876e","password":"****"}

--- response: 200 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ec61080-f8b3-4271-aa4a-47e5c2664b75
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94743f58-c64c-4209-8b1e-20f230fc3d06"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0237a40d-8fdb-49cc-ad0f-9855cdd3e442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0237a40d-8fdb-49cc-ad0f-9855cdd3e442
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0237a40d-8fdb-49cc-ad0f-9855cdd3e442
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
correlation: qa-3cbf33e8-0182-430f-a1bc-e44a57bac66e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cbf33e8-0182-430f-a1bc-e44a57bac66e
Content-Type: application/json

--- request body ---
{"handle":"qa-52050edb876e","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3cbf33e8-0182-430f-a1bc-e44a57bac66e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3cbf33e8-0182-430f-a1bc-e44a57bac66e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59c7dfc1-02d6-4409-a000-2cbb54d5bfa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59c7dfc1-02d6-4409-a000-2cbb54d5bfa3
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59c7dfc1-02d6-4409-a000-2cbb54d5bfa3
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
correlation: qa-2d44261c-7611-4668-97d3-cc9911bcfa2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d44261c-7611-4668-97d3-cc9911bcfa2e
Content-Type: application/json

--- request body ---
{"handle":"qa-3a5b300d6d63","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d44261c-7611-4668-97d3-cc9911bcfa2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d44261c-7611-4668-97d3-cc9911bcfa2e"}
```
