# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[0]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-97e04481-dd83-4ac1-81c8-2e01929ff326` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-38464913-2299-4138-a6b2-f2c1862ed629` |
| 3 | `POST /v1/accounts` | 201 | 37 | `qa-4b928537-0ec9-428d-baa2-d39c6fcd7ff4` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-10127cc7-c18c-4e8b-808c-5bc4c1ed501c` |
| 5 | `POST /v1/conversations` | 201 | 7 | `qa-536a6314-b3d5-4df7-9d30-11bee5a78e5a` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-81c1bbd2-eec8-43ea-a3db-b9396125afcf` |
| 7 | `GET /v1/conversations/{id}` | 403 | 7 | `qa-ed76d10b-4001-4ed5-b103-7e4758d59ac1` |
| 8 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-556b3b2c-3137-425e-ae31-6e0a6a251d79` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-7a639f43-7c05-43d8-acc0-49c35e9bf3a7` |
| 10 | `POST /v1/auth/token` | 200 | 23 | `qa-43e469d1-ae6f-45c8-8f41-cd7298649785` |
| 11 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-f5b4d756-0193-4b31-a6ca-ea99d28f9e87` |
| 12 | `POST /v1/auth/token` | 401 | 24 | `qa-e776a071-7b36-4651-978c-984affcee466` |
| 13 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-5abb3338-e956-40cd-8cfe-a2fe006405bb` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-390986c3-9b6f-4b74-b22d-f68991dfbdff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-97e04481-dd83-4ac1-81c8-2e01929ff326

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97e04481-dd83-4ac1-81c8-2e01929ff326
Content-Type: application/json

--- request body ---
{"handle":"qa-b6566dbd6e4f","displayName":"QA b6566dbd6e4f","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-97e04481-dd83-4ac1-81c8-2e01929ff326
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Location: /v1/accounts/qa-b6566dbd6e4f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4ddfeb0b-0440-4fef-9f4f-f18d50db85f1","handle":"qa-b6566dbd6e4f","displayName":"QA b6566dbd6e4f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.030265484Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-38464913-2299-4138-a6b2-f2c1862ed629

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38464913-2299-4138-a6b2-f2c1862ed629
Content-Type: application/json

--- request body ---
{"handle":"qa-7cfae1794c93","displayName":"QA 7cfae1794c93","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-38464913-2299-4138-a6b2-f2c1862ed629
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 10
Location: /v1/accounts/qa-7cfae1794c93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_434976af-1daa-4b78-9c18-bff3154f5873","handle":"qa-7cfae1794c93","displayName":"QA 7cfae1794c93","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.071024879Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-4b928537-0ec9-428d-baa2-d39c6fcd7ff4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b928537-0ec9-428d-baa2-d39c6fcd7ff4
Content-Type: application/json

--- request body ---
{"handle":"qa-9dd2656e9286","displayName":"QA 9dd2656e9286","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b928537-0ec9-428d-baa2-d39c6fcd7ff4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Location: /v1/accounts/qa-9dd2656e9286
X-Served-Region: eu
Content-Length: 181

{"id":"acc_23ea2b01-f9ce-4293-a411-4e578ce831ad","handle":"qa-9dd2656e9286","displayName":"QA 9dd2656e9286","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.131622435Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-10127cc7-c18c-4e8b-808c-5bc4c1ed501c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10127cc7-c18c-4e8b-808c-5bc4c1ed501c
Content-Type: application/json

--- request body ---
{"handle":"qa-b6566dbd6e4f","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-10127cc7-c18c-4e8b-808c-5bc4c1ed501c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4ddfeb0b-0440-4fef-9f4f-f18d50db85f1"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-536a6314-b3d5-4df7-9d30-11bee5a78e5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-536a6314-b3d5-4df7-9d30-11bee5a78e5a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7cfae1794c93","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-536a6314-b3d5-4df7-9d30-11bee5a78e5a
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
Location: /v1/conversations/cnv_e0b247ea-ada5-4743-909f-4d093e8ffc9b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e0b247ea-ada5-4743-909f-4d093e8ffc9b","subject":"Error contract","status":"open","region":"eu","participants":["qa-b6566dbd6e4f","qa-7cfae1794c93"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.184790425Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-81c1bbd2-eec8-43ea-a3db-b9396125afcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81c1bbd2-eec8-43ea-a3db-b9396125afcf
Content-Type: application/json

--- request body ---
{"handle":"qa-9dd2656e9286","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-81c1bbd2-eec8-43ea-a3db-b9396125afcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_23ea2b01-f9ce-4293-a411-4e578ce831ad"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_e0b247ea-ada5-4743-909f-4d093e8ffc9b
correlation: qa-ed76d10b-4001-4ed5-b103-7e4758d59ac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed76d10b-4001-4ed5-b103-7e4758d59ac1
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed76d10b-4001-4ed5-b103-7e4758d59ac1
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e0b247ea-ada5-4743-909f-4d093e8ffc9b","correlationId":"qa-ed76d10b-4001-4ed5-b103-7e4758d59ac1"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-556b3b2c-3137-425e-ae31-6e0a6a251d79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-556b3b2c-3137-425e-ae31-6e0a6a251d79
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-556b3b2c-3137-425e-ae31-6e0a6a251d79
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-7a639f43-7c05-43d8-acc0-49c35e9bf3a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a639f43-7c05-43d8-acc0-49c35e9bf3a7
Content-Type: application/json

--- request body ---
{"handle":"qa-9dd2656e9286","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a639f43-7c05-43d8-acc0-49c35e9bf3a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a639f43-7c05-43d8-acc0-49c35e9bf3a7"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-43e469d1-ae6f-45c8-8f41-cd7298649785

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43e469d1-ae6f-45c8-8f41-cd7298649785
Content-Type: application/json

--- request body ---
{"handle":"qa-7cfae1794c93","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-43e469d1-ae6f-45c8-8f41-cd7298649785
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_434976af-1daa-4b78-9c18-bff3154f5873"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f5b4d756-0193-4b31-a6ca-ea99d28f9e87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5b4d756-0193-4b31-a6ca-ea99d28f9e87
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f5b4d756-0193-4b31-a6ca-ea99d28f9e87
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-e776a071-7b36-4651-978c-984affcee466

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e776a071-7b36-4651-978c-984affcee466
Content-Type: application/json

--- request body ---
{"handle":"qa-7cfae1794c93","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e776a071-7b36-4651-978c-984affcee466
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e776a071-7b36-4651-978c-984affcee466"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5abb3338-e956-40cd-8cfe-a2fe006405bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5abb3338-e956-40cd-8cfe-a2fe006405bb
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5abb3338-e956-40cd-8cfe-a2fe006405bb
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-390986c3-9b6f-4b74-b22d-f68991dfbdff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-390986c3-9b6f-4b74-b22d-f68991dfbdff
Content-Type: application/json

--- request body ---
{"handle":"qa-b6566dbd6e4f","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-390986c3-9b6f-4b74-b22d-f68991dfbdff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-390986c3-9b6f-4b74-b22d-f68991dfbdff"}
```
