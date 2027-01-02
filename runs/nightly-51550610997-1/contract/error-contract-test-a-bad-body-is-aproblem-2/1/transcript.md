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
| 1 | `POST /v1/accounts` | 201 | 464 | `qa-f9372573-767c-488b-9b72-9dced0d16a98` |
| 2 | `POST /v1/accounts` | 201 | 79 | `qa-d40a37dd-29a2-47e7-9771-0ffce0acd61a` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-33e8e8c9-58d0-40d0-af1e-e727a75de31a` |
| 4 | `POST /v1/conversations` | 201 | 87 | `qa-9b49b3a7-f281-431f-9599-eb44257276db` |
| 5 | `POST /v1/auth/token` | 422 | 48 | `qa-077db69d-62c9-43c0-bc13-b2b02e0d6576` |
| 6 | `POST /v1/auth/token` | 200 | 63 | `qa-45920227-ce51-4e27-ac4f-e3a9415df969` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-5d19e0b2-a52d-4db1-99f0-11d2e878d262` |
| 8 | `POST /v1/auth/token` | 401 | 45 | `qa-aad891f0-1c1e-4bbb-a214-087f656c4240` |
| 9 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-3e5a891d-bec9-4aa3-8955-2199b0e1ab68` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-68e21f5e-7c00-4e75-9e24-d56992135645` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f9372573-767c-488b-9b72-9dced0d16a98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9372573-767c-488b-9b72-9dced0d16a98
Content-Type: application/json

--- request body ---
{"handle":"qa-71e5486a78a3","displayName":"QA 71e5486a78a3","password":"****","region":"eu"}

--- response: 201 in 464 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9372573-767c-488b-9b72-9dced0d16a98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Location: /v1/accounts/qa-71e5486a78a3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_508d789f-1fa7-4e57-978d-90e39d1697cc","handle":"qa-71e5486a78a3","displayName":"QA 71e5486a78a3","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.390628923Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d40a37dd-29a2-47e7-9771-0ffce0acd61a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d40a37dd-29a2-47e7-9771-0ffce0acd61a
Content-Type: application/json

--- request body ---
{"handle":"qa-6ca28d238409","displayName":"QA 6ca28d238409","password":"****","region":"eu"}

--- response: 201 in 79 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d40a37dd-29a2-47e7-9771-0ffce0acd61a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-6ca28d238409
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e917213b-defb-480c-9817-54de7c5a3cce","handle":"qa-6ca28d238409","displayName":"QA 6ca28d238409","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.896295987Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-33e8e8c9-58d0-40d0-af1e-e727a75de31a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33e8e8c9-58d0-40d0-af1e-e727a75de31a
Content-Type: application/json

--- request body ---
{"handle":"qa-71e5486a78a3","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-33e8e8c9-58d0-40d0-af1e-e727a75de31a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_508d789f-1fa7-4e57-978d-90e39d1697cc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9b49b3a7-f281-431f-9599-eb44257276db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b49b3a7-f281-431f-9599-eb44257276db
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6ca28d238409","subject":"Error contract","message":"Hi"}

--- response: 201 in 87 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b49b3a7-f281-431f-9599-eb44257276db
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
Location: /v1/conversations/cnv_50cc9545-bb6a-4cc3-b7ba-a3dc05933b09
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_50cc9545-bb6a-4cc3-b7ba-a3dc05933b09","subject":"Error contract","status":"open","region":"eu","participants":["qa-71e5486a78a3","qa-6ca28d238409"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.093708274Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-077db69d-62c9-43c0-bc13-b2b02e0d6576

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-077db69d-62c9-43c0-bc13-b2b02e0d6576
Content-Type: application/json

--- request body ---
{"handle":"qa-71e5486a78a3","password":"****","ttlSeconds":0}

--- response: 422 in 48 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-077db69d-62c9-43c0-bc13-b2b02e0d6576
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
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-077db69d-62c9-43c0-bc13-b2b02e0d6576","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-45920227-ce51-4e27-ac4f-e3a9415df969

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45920227-ce51-4e27-ac4f-e3a9415df969
Content-Type: application/json

--- request body ---
{"handle":"qa-6ca28d238409","password":"****"}

--- response: 200 in 63 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-45920227-ce51-4e27-ac4f-e3a9415df969
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e917213b-defb-480c-9817-54de7c5a3cce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5d19e0b2-a52d-4db1-99f0-11d2e878d262

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d19e0b2-a52d-4db1-99f0-11d2e878d262
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5d19e0b2-a52d-4db1-99f0-11d2e878d262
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
correlation: qa-aad891f0-1c1e-4bbb-a214-087f656c4240

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aad891f0-1c1e-4bbb-a214-087f656c4240
Content-Type: application/json

--- request body ---
{"handle":"qa-6ca28d238409","password":"****"}

--- response: 401 in 45 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aad891f0-1c1e-4bbb-a214-087f656c4240
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aad891f0-1c1e-4bbb-a214-087f656c4240"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e5a891d-bec9-4aa3-8955-2199b0e1ab68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e5a891d-bec9-4aa3-8955-2199b0e1ab68
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e5a891d-bec9-4aa3-8955-2199b0e1ab68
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
correlation: qa-68e21f5e-7c00-4e75-9e24-d56992135645

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68e21f5e-7c00-4e75-9e24-d56992135645
Content-Type: application/json

--- request body ---
{"handle":"qa-71e5486a78a3","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68e21f5e-7c00-4e75-9e24-d56992135645
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68e21f5e-7c00-4e75-9e24-d56992135645"}
```
