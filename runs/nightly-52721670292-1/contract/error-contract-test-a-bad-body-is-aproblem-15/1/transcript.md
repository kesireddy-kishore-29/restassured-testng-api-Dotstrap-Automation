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
| 1 | `POST /v1/accounts` | 201 | 61 | `qa-89edd4ee-ec21-4750-bd3c-d341a472dc52` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-849037d9-308f-4663-9937-c3c71ef85797` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-0040ffe5-5933-4d4c-bdd9-c474279574e8` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-e25eeb8c-2774-488e-94df-fae448cd51bd` |
| 5 | `POST /v1/credits/purchases` | 400 | 35 | `qa-499957e9-23ad-48fa-b507-42d04a176fcd` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-58b3bcb4-e90f-425b-a859-5d87110c6062` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-21d7a6dd-f99e-49e0-ab8e-03b29a0dd856` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-8f48b7e3-6cec-4c24-ae22-56e4488dfa7e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-1e692f44-70e3-4e08-8864-9c287ca73428` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-85f34972-47ab-4a24-ae02-7083ae015014` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-89edd4ee-ec21-4750-bd3c-d341a472dc52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89edd4ee-ec21-4750-bd3c-d341a472dc52
Content-Type: application/json

--- request body ---
{"handle":"qa-143e8f0c40d6","displayName":"QA 143e8f0c40d6","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-89edd4ee-ec21-4750-bd3c-d341a472dc52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 8
Location: /v1/accounts/qa-143e8f0c40d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95a31334-2c83-4a67-9c7e-362c8352febf","handle":"qa-143e8f0c40d6","displayName":"QA 143e8f0c40d6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.077861592Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-849037d9-308f-4663-9937-c3c71ef85797

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-849037d9-308f-4663-9937-c3c71ef85797
Content-Type: application/json

--- request body ---
{"handle":"qa-d37a11e1a41c","displayName":"QA d37a11e1a41c","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-849037d9-308f-4663-9937-c3c71ef85797
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 8
Location: /v1/accounts/qa-d37a11e1a41c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ca0fb8f0-b4f7-4e2e-872d-9dda0e91dfeb","handle":"qa-d37a11e1a41c","displayName":"QA d37a11e1a41c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.119012392Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0040ffe5-5933-4d4c-bdd9-c474279574e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0040ffe5-5933-4d4c-bdd9-c474279574e8
Content-Type: application/json

--- request body ---
{"handle":"qa-143e8f0c40d6","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0040ffe5-5933-4d4c-bdd9-c474279574e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95a31334-2c83-4a67-9c7e-362c8352febf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e25eeb8c-2774-488e-94df-fae448cd51bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e25eeb8c-2774-488e-94df-fae448cd51bd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d37a11e1a41c","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e25eeb8c-2774-488e-94df-fae448cd51bd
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
Location: /v1/conversations/cnv_afe9b908-4759-41b8-8eb7-624e9422f4c6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_afe9b908-4759-41b8-8eb7-624e9422f4c6","subject":"Error contract","status":"open","region":"eu","participants":["qa-143e8f0c40d6","qa-d37a11e1a41c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.193103226Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-499957e9-23ad-48fa-b507-42d04a176fcd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a06b9604ce194ebfbf9265cbd8e5b36a
X-Correlation-Id: qa-499957e9-23ad-48fa-b507-42d04a176fcd
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-499957e9-23ad-48fa-b507-42d04a176fcd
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-499957e9-23ad-48fa-b507-42d04a176fcd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-58b3bcb4-e90f-425b-a859-5d87110c6062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58b3bcb4-e90f-425b-a859-5d87110c6062
Content-Type: application/json

--- request body ---
{"handle":"qa-d37a11e1a41c","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-58b3bcb4-e90f-425b-a859-5d87110c6062
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ca0fb8f0-b4f7-4e2e-872d-9dda0e91dfeb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21d7a6dd-f99e-49e0-ab8e-03b29a0dd856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d7a6dd-f99e-49e0-ab8e-03b29a0dd856
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21d7a6dd-f99e-49e0-ab8e-03b29a0dd856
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
correlation: qa-8f48b7e3-6cec-4c24-ae22-56e4488dfa7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f48b7e3-6cec-4c24-ae22-56e4488dfa7e
Content-Type: application/json

--- request body ---
{"handle":"qa-d37a11e1a41c","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f48b7e3-6cec-4c24-ae22-56e4488dfa7e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f48b7e3-6cec-4c24-ae22-56e4488dfa7e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e692f44-70e3-4e08-8864-9c287ca73428

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e692f44-70e3-4e08-8864-9c287ca73428
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e692f44-70e3-4e08-8864-9c287ca73428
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
correlation: qa-85f34972-47ab-4a24-ae02-7083ae015014

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85f34972-47ab-4a24-ae02-7083ae015014
Content-Type: application/json

--- request body ---
{"handle":"qa-143e8f0c40d6","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85f34972-47ab-4a24-ae02-7083ae015014
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-85f34972-47ab-4a24-ae02-7083ae015014"}
```
