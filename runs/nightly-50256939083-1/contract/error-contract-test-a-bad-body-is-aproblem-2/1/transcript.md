# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 423 | `qa-a3b4db10-cb0e-4bdd-a0b5-c5abb5f1c101` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-6e458b38-5085-48d0-acfc-4822787c60e0` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-7e207fd9-2e76-4995-8d1c-dfe8307c3634` |
| 4 | `POST /v1/conversations` | 201 | 50 | `qa-8496f242-5c9d-4e18-bf6d-f314c165c16a` |
| 5 | `POST /v1/auth/token` | 422 | 72 | `qa-88d3271d-ec44-4a79-a076-a56dfba07211` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-eaeb281a-283a-493d-a0b0-f2e04015d556` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-b6f76fc0-108b-4bc8-905b-2a670665a2ad` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-753e0b23-3efd-4ab5-82b6-82f56ac8e261` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-2763f45d-9b6b-4d44-ac14-6b69f30e8186` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-1970f414-9e39-49c9-8e9f-cf86f794e20d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a3b4db10-cb0e-4bdd-a0b5-c5abb5f1c101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3b4db10-cb0e-4bdd-a0b5-c5abb5f1c101
Content-Type: application/json

--- request body ---
{"handle":"qa-4988f7372113","displayName":"QA 4988f7372113","password":"****","region":"eu"}

--- response: 201 in 423 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3b4db10-cb0e-4bdd-a0b5-c5abb5f1c101
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-4988f7372113
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd07de3d-996b-4b28-9f3e-d05dfa331b63","handle":"qa-4988f7372113","displayName":"QA 4988f7372113","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.013013871Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6e458b38-5085-48d0-acfc-4822787c60e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e458b38-5085-48d0-acfc-4822787c60e0
Content-Type: application/json

--- request body ---
{"handle":"qa-04a71e005130","displayName":"QA 04a71e005130","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e458b38-5085-48d0-acfc-4822787c60e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-04a71e005130
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bb16db70-96a6-41a6-94a2-067582a4b6e3","handle":"qa-04a71e005130","displayName":"QA 04a71e005130","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.401166749Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7e207fd9-2e76-4995-8d1c-dfe8307c3634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e207fd9-2e76-4995-8d1c-dfe8307c3634
Content-Type: application/json

--- request body ---
{"handle":"qa-4988f7372113","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e207fd9-2e76-4995-8d1c-dfe8307c3634
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd07de3d-996b-4b28-9f3e-d05dfa331b63"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8496f242-5c9d-4e18-bf6d-f314c165c16a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8496f242-5c9d-4e18-bf6d-f314c165c16a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-04a71e005130","subject":"Error contract","message":"Hi"}

--- response: 201 in 50 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8496f242-5c9d-4e18-bf6d-f314c165c16a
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
Location: /v1/conversations/cnv_b272f581-a3ff-426c-821d-66b3038b8f59
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b272f581-a3ff-426c-821d-66b3038b8f59","subject":"Error contract","status":"open","region":"eu","participants":["qa-4988f7372113","qa-04a71e005130"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.547443257Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-88d3271d-ec44-4a79-a076-a56dfba07211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88d3271d-ec44-4a79-a076-a56dfba07211
Content-Type: application/json

--- request body ---
{"handle":"qa-4988f7372113","password":"****","ttlSeconds":0}

--- response: 422 in 72 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88d3271d-ec44-4a79-a076-a56dfba07211
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-88d3271d-ec44-4a79-a076-a56dfba07211","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eaeb281a-283a-493d-a0b0-f2e04015d556

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaeb281a-283a-493d-a0b0-f2e04015d556
Content-Type: application/json

--- request body ---
{"handle":"qa-04a71e005130","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaeb281a-283a-493d-a0b0-f2e04015d556
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb16db70-96a6-41a6-94a2-067582a4b6e3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b6f76fc0-108b-4bc8-905b-2a670665a2ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6f76fc0-108b-4bc8-905b-2a670665a2ad
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b6f76fc0-108b-4bc8-905b-2a670665a2ad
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
correlation: qa-753e0b23-3efd-4ab5-82b6-82f56ac8e261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-753e0b23-3efd-4ab5-82b6-82f56ac8e261
Content-Type: application/json

--- request body ---
{"handle":"qa-04a71e005130","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-753e0b23-3efd-4ab5-82b6-82f56ac8e261
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-753e0b23-3efd-4ab5-82b6-82f56ac8e261"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2763f45d-9b6b-4d44-ac14-6b69f30e8186

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2763f45d-9b6b-4d44-ac14-6b69f30e8186
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2763f45d-9b6b-4d44-ac14-6b69f30e8186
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
correlation: qa-1970f414-9e39-49c9-8e9f-cf86f794e20d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1970f414-9e39-49c9-8e9f-cf86f794e20d
Content-Type: application/json

--- request body ---
{"handle":"qa-4988f7372113","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1970f414-9e39-49c9-8e9f-cf86f794e20d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1970f414-9e39-49c9-8e9f-cf86f794e20d"}
```
