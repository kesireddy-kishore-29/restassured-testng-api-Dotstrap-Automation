# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 51 | `qa-44ca1477-2ede-44f8-bd04-75ec6033f52a` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-cb1ad9d7-49d4-4453-85c5-502de88a81dd` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-3a8a0c97-c0ca-443a-bb2c-eafa2abb5571` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-f16fa87c-b64a-4571-8578-f4a08e65f107` |
| 5 | `POST /v1/auth/token` | 400 | 17 | `qa-182f9aec-0e30-4df9-bba1-3f90505e49cb` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-3d29cf2d-c277-494b-928b-d0e9fda26210` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-79261c2c-77bd-412d-b94d-b1793b424993` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-0af70df3-22b1-447e-8bce-21b3518a2cc1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-6ba9f1c5-c22d-4089-b183-e174a91663cc` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-57ced4b1-0777-43d8-a3b9-f326197ff8e0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-44ca1477-2ede-44f8-bd04-75ec6033f52a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44ca1477-2ede-44f8-bd04-75ec6033f52a
Content-Type: application/json

--- request body ---
{"handle":"qa-8b0ad8a4b9b7","displayName":"QA 8b0ad8a4b9b7","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-44ca1477-2ede-44f8-bd04-75ec6033f52a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-8b0ad8a4b9b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_becf9db5-fd41-4002-a78f-6d4532e4fc08","handle":"qa-8b0ad8a4b9b7","displayName":"QA 8b0ad8a4b9b7","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.727294406Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cb1ad9d7-49d4-4453-85c5-502de88a81dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb1ad9d7-49d4-4453-85c5-502de88a81dd
Content-Type: application/json

--- request body ---
{"handle":"qa-b552e3897c5b","displayName":"QA b552e3897c5b","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb1ad9d7-49d4-4453-85c5-502de88a81dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-b552e3897c5b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b77e236-2b6f-4e92-b5e8-05775eb3918f","handle":"qa-b552e3897c5b","displayName":"QA b552e3897c5b","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.794063499Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3a8a0c97-c0ca-443a-bb2c-eafa2abb5571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a8a0c97-c0ca-443a-bb2c-eafa2abb5571
Content-Type: application/json

--- request body ---
{"handle":"qa-8b0ad8a4b9b7","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a8a0c97-c0ca-443a-bb2c-eafa2abb5571
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_becf9db5-fd41-4002-a78f-6d4532e4fc08"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f16fa87c-b64a-4571-8578-f4a08e65f107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f16fa87c-b64a-4571-8578-f4a08e65f107
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b552e3897c5b","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f16fa87c-b64a-4571-8578-f4a08e65f107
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
Location: /v1/conversations/cnv_ebaa62ab-519f-4a1c-9a8d-4d9de4b0a7ca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ebaa62ab-519f-4a1c-9a8d-4d9de4b0a7ca","subject":"Error contract","status":"open","region":"eu","participants":["qa-8b0ad8a4b9b7","qa-b552e3897c5b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.876105332Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-182f9aec-0e30-4df9-bba1-3f90505e49cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-182f9aec-0e30-4df9-bba1-3f90505e49cb
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-182f9aec-0e30-4df9-bba1-3f90505e49cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-182f9aec-0e30-4df9-bba1-3f90505e49cb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3d29cf2d-c277-494b-928b-d0e9fda26210

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d29cf2d-c277-494b-928b-d0e9fda26210
Content-Type: application/json

--- request body ---
{"handle":"qa-b552e3897c5b","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d29cf2d-c277-494b-928b-d0e9fda26210
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b77e236-2b6f-4e92-b5e8-05775eb3918f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79261c2c-77bd-412d-b94d-b1793b424993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79261c2c-77bd-412d-b94d-b1793b424993
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79261c2c-77bd-412d-b94d-b1793b424993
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
correlation: qa-0af70df3-22b1-447e-8bce-21b3518a2cc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0af70df3-22b1-447e-8bce-21b3518a2cc1
Content-Type: application/json

--- request body ---
{"handle":"qa-b552e3897c5b","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0af70df3-22b1-447e-8bce-21b3518a2cc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0af70df3-22b1-447e-8bce-21b3518a2cc1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6ba9f1c5-c22d-4089-b183-e174a91663cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ba9f1c5-c22d-4089-b183-e174a91663cc
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6ba9f1c5-c22d-4089-b183-e174a91663cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-57ced4b1-0777-43d8-a3b9-f326197ff8e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57ced4b1-0777-43d8-a3b9-f326197ff8e0
Content-Type: application/json

--- request body ---
{"handle":"qa-8b0ad8a4b9b7","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57ced4b1-0777-43d8-a3b9-f326197ff8e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-57ced4b1-0777-43d8-a3b9-f326197ff8e0"}
```
