# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-e3d3d7da-914e-450f-bed1-8c179982f593` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-0bce68f7-9b35-41fc-b7af-c51c8ded9c78` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-48bec57c-5d5b-47c9-b079-603057a84068` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-c1729749-d569-4b52-97cd-03cb1104ef8a` |
| 5 | `POST /v1/credits/purchases` | 400 | 9 | `qa-12981b4c-6033-40a5-a861-b0cd13fa91e3` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-9d8c397d-3ca9-465b-9db0-8c99e37d2a24` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-cf26eac5-3d24-4219-9a58-a5131744d5d9` |
| 8 | `POST /v1/auth/token` | 401 | 43 | `qa-fa773d5b-b15d-4b2a-93f0-094510678d12` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-8934fac7-ac4a-4a7d-9db4-0c2ab1900075` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-effb6455-ca86-46ea-849f-d0aea20bdcea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e3d3d7da-914e-450f-bed1-8c179982f593

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3d3d7da-914e-450f-bed1-8c179982f593
Content-Type: application/json

--- request body ---
{"handle":"qa-dd1d17a1367d","displayName":"QA dd1d17a1367d","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3d3d7da-914e-450f-bed1-8c179982f593
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Location: /v1/accounts/qa-dd1d17a1367d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_842cc3b0-9223-43d5-85e1-1a9135c5403e","handle":"qa-dd1d17a1367d","displayName":"QA dd1d17a1367d","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.333801955Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0bce68f7-9b35-41fc-b7af-c51c8ded9c78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bce68f7-9b35-41fc-b7af-c51c8ded9c78
Content-Type: application/json

--- request body ---
{"handle":"qa-ba3c48c0158a","displayName":"QA ba3c48c0158a","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bce68f7-9b35-41fc-b7af-c51c8ded9c78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Location: /v1/accounts/qa-ba3c48c0158a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b17c321-6eaa-45b8-91de-b51bb60311d9","handle":"qa-ba3c48c0158a","displayName":"QA ba3c48c0158a","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.361597802Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-48bec57c-5d5b-47c9-b079-603057a84068

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48bec57c-5d5b-47c9-b079-603057a84068
Content-Type: application/json

--- request body ---
{"handle":"qa-dd1d17a1367d","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-48bec57c-5d5b-47c9-b079-603057a84068
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_842cc3b0-9223-43d5-85e1-1a9135c5403e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c1729749-d569-4b52-97cd-03cb1104ef8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1729749-d569-4b52-97cd-03cb1104ef8a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ba3c48c0158a","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1729749-d569-4b52-97cd-03cb1104ef8a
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
Location: /v1/conversations/cnv_e2dfefde-a446-4a1b-9a09-c99f52ea8f46
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e2dfefde-a446-4a1b-9a09-c99f52ea8f46","subject":"Error contract","status":"open","region":"eu","participants":["qa-dd1d17a1367d","qa-ba3c48c0158a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.415665149Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-12981b4c-6033-40a5-a861-b0cd13fa91e3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3918110c5da7455bb204bf131af47f51
X-Correlation-Id: qa-12981b4c-6033-40a5-a861-b0cd13fa91e3
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12981b4c-6033-40a5-a861-b0cd13fa91e3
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-12981b4c-6033-40a5-a861-b0cd13fa91e3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9d8c397d-3ca9-465b-9db0-8c99e37d2a24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d8c397d-3ca9-465b-9db0-8c99e37d2a24
Content-Type: application/json

--- request body ---
{"handle":"qa-ba3c48c0158a","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d8c397d-3ca9-465b-9db0-8c99e37d2a24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b17c321-6eaa-45b8-91de-b51bb60311d9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf26eac5-3d24-4219-9a58-a5131744d5d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf26eac5-3d24-4219-9a58-a5131744d5d9
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf26eac5-3d24-4219-9a58-a5131744d5d9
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
correlation: qa-fa773d5b-b15d-4b2a-93f0-094510678d12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa773d5b-b15d-4b2a-93f0-094510678d12
Content-Type: application/json

--- request body ---
{"handle":"qa-ba3c48c0158a","password":"****"}

--- response: 401 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa773d5b-b15d-4b2a-93f0-094510678d12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa773d5b-b15d-4b2a-93f0-094510678d12"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8934fac7-ac4a-4a7d-9db4-0c2ab1900075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8934fac7-ac4a-4a7d-9db4-0c2ab1900075
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8934fac7-ac4a-4a7d-9db4-0c2ab1900075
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
correlation: qa-effb6455-ca86-46ea-849f-d0aea20bdcea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-effb6455-ca86-46ea-849f-d0aea20bdcea
Content-Type: application/json

--- request body ---
{"handle":"qa-dd1d17a1367d","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-effb6455-ca86-46ea-849f-d0aea20bdcea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-effb6455-ca86-46ea-849f-d0aea20bdcea"}
```
