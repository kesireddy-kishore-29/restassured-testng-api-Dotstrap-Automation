# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 59 | `qa-811bfc13-4fb7-4b62-863b-2160914f48ff` |
| 2 | `POST /v1/accounts` | 201 | 78 | `qa-a1a2d31c-c0fc-4458-b7cb-96c0eb6b0d70` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-6de1c5b1-5af5-41de-95a7-7e8e562596f6` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-f0202ea6-9c6a-406c-b806-9a10123a8686` |
| 5 | `GET /v1/credits/ledger` | 503 | 17 | `qa-b7374c7d-c20a-40fc-a392-cec0c32a0a0a` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-86debdd6-7705-495c-bac9-3a8d6f429030` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-b3a91428-ee59-4bfd-985d-84201ce5676c` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-f5eef284-9c6f-460f-8bc0-63b0a2cd797a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-9013d99d-f973-4bf3-875b-3baa03bb528c` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-fc5be671-3b09-485d-a0d3-a090512f2b04` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-811bfc13-4fb7-4b62-863b-2160914f48ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-811bfc13-4fb7-4b62-863b-2160914f48ff
Content-Type: application/json

--- request body ---
{"handle":"qa-96f73514ebb5","displayName":"QA 96f73514ebb5","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-811bfc13-4fb7-4b62-863b-2160914f48ff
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
Location: /v1/accounts/qa-96f73514ebb5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cee8c186-3d50-4553-a61b-c99d71a58018","handle":"qa-96f73514ebb5","displayName":"QA 96f73514ebb5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.377610764Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a1a2d31c-c0fc-4458-b7cb-96c0eb6b0d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1a2d31c-c0fc-4458-b7cb-96c0eb6b0d70
Content-Type: application/json

--- request body ---
{"handle":"qa-f68847573646","displayName":"QA f68847573646","password":"****","region":"eu"}

--- response: 201 in 78 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1a2d31c-c0fc-4458-b7cb-96c0eb6b0d70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Location: /v1/accounts/qa-f68847573646
X-Served-Region: eu
Content-Length: 181

{"id":"acc_979da07e-aef9-4c4a-af6a-c769b86885dc","handle":"qa-f68847573646","displayName":"QA f68847573646","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.499356510Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6de1c5b1-5af5-41de-95a7-7e8e562596f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6de1c5b1-5af5-41de-95a7-7e8e562596f6
Content-Type: application/json

--- request body ---
{"handle":"qa-96f73514ebb5","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-6de1c5b1-5af5-41de-95a7-7e8e562596f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cee8c186-3d50-4553-a61b-c99d71a58018"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f0202ea6-9c6a-406c-b806-9a10123a8686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0202ea6-9c6a-406c-b806-9a10123a8686
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f68847573646","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0202ea6-9c6a-406c-b806-9a10123a8686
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
Location: /v1/conversations/cnv_26137daa-c31f-461b-877d-9e1fb2676fdd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_26137daa-c31f-461b-877d-9e1fb2676fdd","subject":"Error contract","status":"open","region":"eu","participants":["qa-96f73514ebb5","qa-f68847573646"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.564715304Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b7374c7d-c20a-40fc-a392-cec0c32a0a0a

--- request headers ---
Accept: application/json
X-Fault-Key: adaf062a-9e3c-41eb-b713-c2de4f26d8d3
X-Fault: unavailable-once
X-Correlation-Id: qa-b7374c7d-c20a-40fc-a392-cec0c32a0a0a
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7374c7d-c20a-40fc-a392-cec0c32a0a0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-b7374c7d-c20a-40fc-a392-cec0c32a0a0a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-86debdd6-7705-495c-bac9-3a8d6f429030

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86debdd6-7705-495c-bac9-3a8d6f429030
Content-Type: application/json

--- request body ---
{"handle":"qa-f68847573646","password":"****"}

--- response: 200 in 44 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-86debdd6-7705-495c-bac9-3a8d6f429030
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_979da07e-aef9-4c4a-af6a-c769b86885dc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3a91428-ee59-4bfd-985d-84201ce5676c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3a91428-ee59-4bfd-985d-84201ce5676c
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3a91428-ee59-4bfd-985d-84201ce5676c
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
correlation: qa-f5eef284-9c6f-460f-8bc0-63b0a2cd797a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5eef284-9c6f-460f-8bc0-63b0a2cd797a
Content-Type: application/json

--- request body ---
{"handle":"qa-f68847573646","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5eef284-9c6f-460f-8bc0-63b0a2cd797a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f5eef284-9c6f-460f-8bc0-63b0a2cd797a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9013d99d-f973-4bf3-875b-3baa03bb528c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9013d99d-f973-4bf3-875b-3baa03bb528c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9013d99d-f973-4bf3-875b-3baa03bb528c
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
correlation: qa-fc5be671-3b09-485d-a0d3-a090512f2b04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc5be671-3b09-485d-a0d3-a090512f2b04
Content-Type: application/json

--- request body ---
{"handle":"qa-96f73514ebb5","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc5be671-3b09-485d-a0d3-a090512f2b04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc5be671-3b09-485d-a0d3-a090512f2b04"}
```
