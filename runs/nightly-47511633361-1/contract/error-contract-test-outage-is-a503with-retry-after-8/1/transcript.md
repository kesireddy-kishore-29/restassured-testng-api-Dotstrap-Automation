# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-96580e50-a42d-4e62-87fe-ed352e9ec3bb` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-29a8f493-f65b-489f-9856-eb5bc50d3a5a` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-75bc775e-c7ee-47d1-a8de-dbbc6c22082d` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-e3b5184b-5b20-4259-8ccc-370efa59c365` |
| 5 | `GET /v1/conversations/{id}` | 503 | 17 | `qa-4aea1db7-2cc9-425e-a7f7-30cd62ec0bf9` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-e61709e7-b6c8-4e04-a560-4d7c91144933` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-beb36fb6-2652-46c5-988a-52d55cdd6741` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-69d287b8-0df9-4566-9049-26daae7611b9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-23fa2c32-2fcc-430a-be62-39754daa160f` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-9c32d9c1-702e-4cd0-bd06-1548a140eabc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-96580e50-a42d-4e62-87fe-ed352e9ec3bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96580e50-a42d-4e62-87fe-ed352e9ec3bb
Content-Type: application/json

--- request body ---
{"handle":"qa-7bc0c14268d5","displayName":"QA 7bc0c14268d5","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-96580e50-a42d-4e62-87fe-ed352e9ec3bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Location: /v1/accounts/qa-7bc0c14268d5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2387b8d7-8c53-4c56-b726-d60b9fb1b992","handle":"qa-7bc0c14268d5","displayName":"QA 7bc0c14268d5","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.903274220Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-29a8f493-f65b-489f-9856-eb5bc50d3a5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29a8f493-f65b-489f-9856-eb5bc50d3a5a
Content-Type: application/json

--- request body ---
{"handle":"qa-cc42fecbcb8a","displayName":"QA cc42fecbcb8a","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-29a8f493-f65b-489f-9856-eb5bc50d3a5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Location: /v1/accounts/qa-cc42fecbcb8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1c5df06-ac0d-4003-b28a-7ea4ac328008","handle":"qa-cc42fecbcb8a","displayName":"QA cc42fecbcb8a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.926910087Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-75bc775e-c7ee-47d1-a8de-dbbc6c22082d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75bc775e-c7ee-47d1-a8de-dbbc6c22082d
Content-Type: application/json

--- request body ---
{"handle":"qa-7bc0c14268d5","password":"****"}

--- response: 200 in 50 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-75bc775e-c7ee-47d1-a8de-dbbc6c22082d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2387b8d7-8c53-4c56-b726-d60b9fb1b992"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e3b5184b-5b20-4259-8ccc-370efa59c365

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b5184b-5b20-4259-8ccc-370efa59c365
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cc42fecbcb8a","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3b5184b-5b20-4259-8ccc-370efa59c365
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
Location: /v1/conversations/cnv_7d43895f-9ff3-4a76-9933-0b88f2336707
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7d43895f-9ff3-4a76-9933-0b88f2336707","subject":"Error contract","status":"open","region":"eu","participants":["qa-7bc0c14268d5","qa-cc42fecbcb8a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.014200937Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_7d43895f-9ff3-4a76-9933-0b88f2336707
correlation: qa-4aea1db7-2cc9-425e-a7f7-30cd62ec0bf9

--- request headers ---
Accept: application/json
X-Fault-Key: 4cfcee1e-671b-4a6c-afe4-72ba3364613e
X-Fault: unavailable-once
X-Correlation-Id: qa-4aea1db7-2cc9-425e-a7f7-30cd62ec0bf9
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4aea1db7-2cc9-425e-a7f7-30cd62ec0bf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_7d43895f-9ff3-4a76-9933-0b88f2336707","correlationId":"qa-4aea1db7-2cc9-425e-a7f7-30cd62ec0bf9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e61709e7-b6c8-4e04-a560-4d7c91144933

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61709e7-b6c8-4e04-a560-4d7c91144933
Content-Type: application/json

--- request body ---
{"handle":"qa-cc42fecbcb8a","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e61709e7-b6c8-4e04-a560-4d7c91144933
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1c5df06-ac0d-4003-b28a-7ea4ac328008"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-beb36fb6-2652-46c5-988a-52d55cdd6741

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beb36fb6-2652-46c5-988a-52d55cdd6741
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-beb36fb6-2652-46c5-988a-52d55cdd6741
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
correlation: qa-69d287b8-0df9-4566-9049-26daae7611b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69d287b8-0df9-4566-9049-26daae7611b9
Content-Type: application/json

--- request body ---
{"handle":"qa-cc42fecbcb8a","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69d287b8-0df9-4566-9049-26daae7611b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69d287b8-0df9-4566-9049-26daae7611b9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23fa2c32-2fcc-430a-be62-39754daa160f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23fa2c32-2fcc-430a-be62-39754daa160f
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23fa2c32-2fcc-430a-be62-39754daa160f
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
correlation: qa-9c32d9c1-702e-4cd0-bd06-1548a140eabc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c32d9c1-702e-4cd0-bd06-1548a140eabc
Content-Type: application/json

--- request body ---
{"handle":"qa-7bc0c14268d5","password":"****"}

--- response: 401 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c32d9c1-702e-4cd0-bd06-1548a140eabc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c32d9c1-702e-4cd0-bd06-1548a140eabc"}
```
