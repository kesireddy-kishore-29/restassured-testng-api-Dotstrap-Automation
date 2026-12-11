# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-2c9b4b9b-470a-4838-b597-90b8c879f2f3` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-110dbdf6-96b3-4ac2-88a5-fbeab5e36b79` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-b580c7cc-4960-46db-8a5e-eb2262b7fe47` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-19185f24-ce64-4fcf-ad90-df7cb3fb6cce` |
| 5 | `PATCH /v1/accounts/me` | 422 | 11 | `qa-063307ca-b650-4801-a195-d1320b4815a3` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-64aefdeb-ba32-422f-9467-f7a3a8f0fbaa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-c3957612-3008-4152-9280-4a13636701f7` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-8e9acb8b-5ce9-4d2d-81fd-dd81862370ef` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-e63e2780-a2c8-4aad-9bb6-b165bc0922e5` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-beb1a15d-85dc-4fa7-b0b8-686d9f8b70cd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2c9b4b9b-470a-4838-b597-90b8c879f2f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c9b4b9b-470a-4838-b597-90b8c879f2f3
Content-Type: application/json

--- request body ---
{"handle":"qa-a0fc7072b434","displayName":"QA a0fc7072b434","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c9b4b9b-470a-4838-b597-90b8c879f2f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Location: /v1/accounts/qa-a0fc7072b434
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57d3a26f-58a2-4386-87d2-a17ea00f81b7","handle":"qa-a0fc7072b434","displayName":"QA a0fc7072b434","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.263393386Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-110dbdf6-96b3-4ac2-88a5-fbeab5e36b79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-110dbdf6-96b3-4ac2-88a5-fbeab5e36b79
Content-Type: application/json

--- request body ---
{"handle":"qa-81f23040ce59","displayName":"QA 81f23040ce59","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-110dbdf6-96b3-4ac2-88a5-fbeab5e36b79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Location: /v1/accounts/qa-81f23040ce59
X-Served-Region: eu
Content-Length: 181

{"id":"acc_951aabfc-7bcd-433f-b80b-0219e40ed20c","handle":"qa-81f23040ce59","displayName":"QA 81f23040ce59","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.339559894Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b580c7cc-4960-46db-8a5e-eb2262b7fe47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b580c7cc-4960-46db-8a5e-eb2262b7fe47
Content-Type: application/json

--- request body ---
{"handle":"qa-a0fc7072b434","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-b580c7cc-4960-46db-8a5e-eb2262b7fe47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57d3a26f-58a2-4386-87d2-a17ea00f81b7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-19185f24-ce64-4fcf-ad90-df7cb3fb6cce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19185f24-ce64-4fcf-ad90-df7cb3fb6cce
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-81f23040ce59","subject":"Error contract","message":"Hi"}

--- response: 201 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-19185f24-ce64-4fcf-ad90-df7cb3fb6cce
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
Location: /v1/conversations/cnv_9a5c13c7-81fc-4830-9d02-5b08a54f2818
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9a5c13c7-81fc-4830-9d02-5b08a54f2818","subject":"Error contract","status":"open","region":"eu","participants":["qa-a0fc7072b434","qa-81f23040ce59"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.445000321Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-063307ca-b650-4801-a195-d1320b4815a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-063307ca-b650-4801-a195-d1320b4815a3
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-063307ca-b650-4801-a195-d1320b4815a3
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-063307ca-b650-4801-a195-d1320b4815a3","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-64aefdeb-ba32-422f-9467-f7a3a8f0fbaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64aefdeb-ba32-422f-9467-f7a3a8f0fbaa
Content-Type: application/json

--- request body ---
{"handle":"qa-81f23040ce59","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-64aefdeb-ba32-422f-9467-f7a3a8f0fbaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_951aabfc-7bcd-433f-b80b-0219e40ed20c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3957612-3008-4152-9280-4a13636701f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3957612-3008-4152-9280-4a13636701f7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3957612-3008-4152-9280-4a13636701f7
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
correlation: qa-8e9acb8b-5ce9-4d2d-81fd-dd81862370ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e9acb8b-5ce9-4d2d-81fd-dd81862370ef
Content-Type: application/json

--- request body ---
{"handle":"qa-81f23040ce59","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e9acb8b-5ce9-4d2d-81fd-dd81862370ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e9acb8b-5ce9-4d2d-81fd-dd81862370ef"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e63e2780-a2c8-4aad-9bb6-b165bc0922e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e63e2780-a2c8-4aad-9bb6-b165bc0922e5
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e63e2780-a2c8-4aad-9bb6-b165bc0922e5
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
correlation: qa-beb1a15d-85dc-4fa7-b0b8-686d9f8b70cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beb1a15d-85dc-4fa7-b0b8-686d9f8b70cd
Content-Type: application/json

--- request body ---
{"handle":"qa-a0fc7072b434","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-beb1a15d-85dc-4fa7-b0b8-686d9f8b70cd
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-beb1a15d-85dc-4fa7-b0b8-686d9f8b70cd"}
```
