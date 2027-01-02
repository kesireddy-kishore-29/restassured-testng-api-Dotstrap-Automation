# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-f4838df1-7f2b-49e0-9816-04ca020f0270` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-486c8d9b-fcb4-4612-b376-e5732216b1c0` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-eb276bc6-d665-4134-b36c-b6331671977f` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-c45051d6-14ca-4b49-b289-63883b55473c` |
| 5 | `POST /v1/credits/purchases` | 422 | 11 | `qa-36254169-973b-48f5-bef4-205d3e3437c3` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-6da99678-c66b-4680-9ccf-873fcca4bc5a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-fb7b9860-893e-4d58-90bc-7a4508fcbb2c` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-c0e707ec-99c1-4e6b-973b-a063bb2e4431` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a90171b1-340b-4bfe-8d41-97dfc632403e` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-504fdf83-16c0-400f-b98a-296b52017a87` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f4838df1-7f2b-49e0-9816-04ca020f0270

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4838df1-7f2b-49e0-9816-04ca020f0270
Content-Type: application/json

--- request body ---
{"handle":"qa-066dcc6d6110","displayName":"QA 066dcc6d6110","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4838df1-7f2b-49e0-9816-04ca020f0270
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Location: /v1/accounts/qa-066dcc6d6110
X-Served-Region: eu
Content-Length: 181

{"id":"acc_daf02053-bb35-4b41-bf14-a672e290abdb","handle":"qa-066dcc6d6110","displayName":"QA 066dcc6d6110","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.206616448Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-486c8d9b-fcb4-4612-b376-e5732216b1c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-486c8d9b-fcb4-4612-b376-e5732216b1c0
Content-Type: application/json

--- request body ---
{"handle":"qa-e9328298492e","displayName":"QA e9328298492e","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-486c8d9b-fcb4-4612-b376-e5732216b1c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Location: /v1/accounts/qa-e9328298492e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb6fb071-93f1-43e0-b97c-cb8dda04d3ca","handle":"qa-e9328298492e","displayName":"QA e9328298492e","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.249584822Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eb276bc6-d665-4134-b36c-b6331671977f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb276bc6-d665-4134-b36c-b6331671977f
Content-Type: application/json

--- request body ---
{"handle":"qa-066dcc6d6110","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb276bc6-d665-4134-b36c-b6331671977f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_daf02053-bb35-4b41-bf14-a672e290abdb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c45051d6-14ca-4b49-b289-63883b55473c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c45051d6-14ca-4b49-b289-63883b55473c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e9328298492e","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c45051d6-14ca-4b49-b289-63883b55473c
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
Location: /v1/conversations/cnv_9f78b8f3-0e2b-4978-a19c-fb124948435e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9f78b8f3-0e2b-4978-a19c-fb124948435e","subject":"Error contract","status":"open","region":"eu","participants":["qa-066dcc6d6110","qa-e9328298492e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.301776563Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-36254169-973b-48f5-bef4-205d3e3437c3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-142dda3c55814a6ca4154a618a77b181
X-Correlation-Id: qa-36254169-973b-48f5-bef4-205d3e3437c3
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36254169-973b-48f5-bef4-205d3e3437c3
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-36254169-973b-48f5-bef4-205d3e3437c3","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6da99678-c66b-4680-9ccf-873fcca4bc5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6da99678-c66b-4680-9ccf-873fcca4bc5a
Content-Type: application/json

--- request body ---
{"handle":"qa-e9328298492e","password":"****"}

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6da99678-c66b-4680-9ccf-873fcca4bc5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb6fb071-93f1-43e0-b97c-cb8dda04d3ca"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fb7b9860-893e-4d58-90bc-7a4508fcbb2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb7b9860-893e-4d58-90bc-7a4508fcbb2c
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fb7b9860-893e-4d58-90bc-7a4508fcbb2c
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
correlation: qa-c0e707ec-99c1-4e6b-973b-a063bb2e4431

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e707ec-99c1-4e6b-973b-a063bb2e4431
Content-Type: application/json

--- request body ---
{"handle":"qa-e9328298492e","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0e707ec-99c1-4e6b-973b-a063bb2e4431
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0e707ec-99c1-4e6b-973b-a063bb2e4431"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a90171b1-340b-4bfe-8d41-97dfc632403e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a90171b1-340b-4bfe-8d41-97dfc632403e
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a90171b1-340b-4bfe-8d41-97dfc632403e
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
correlation: qa-504fdf83-16c0-400f-b98a-296b52017a87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-504fdf83-16c0-400f-b98a-296b52017a87
Content-Type: application/json

--- request body ---
{"handle":"qa-066dcc6d6110","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-504fdf83-16c0-400f-b98a-296b52017a87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-504fdf83-16c0-400f-b98a-296b52017a87"}
```
