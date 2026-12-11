# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-c500fcc2-437b-4cad-a1bd-0e45724d28b4` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-19c2caea-cc44-44df-b5e0-7130154fbab4` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-168428a2-4c15-4d15-aad9-fd46e3ea01b7` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-b6bc2e95-1eb8-459c-82b5-56eb82af9a7f` |
| 5 | `PATCH /v1/accounts/me` | 503 | 12 | `qa-3c37e521-aa2d-4213-8ba8-b2bd4a481143` |
| 6 | `POST /v1/auth/token` | 200 | 60 | `qa-2cd23919-07b4-40e6-a5d0-f57214a29ddf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-5ca9a15b-877d-403b-9fce-6a244f522238` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-5276067e-d977-4fa4-8cae-9cf9e8534b09` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8ca61f85-aae9-4ff6-9375-d17282e7bd4e` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-922b22d3-a72c-4310-840a-ec0651fd47cc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c500fcc2-437b-4cad-a1bd-0e45724d28b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c500fcc2-437b-4cad-a1bd-0e45724d28b4
Content-Type: application/json

--- request body ---
{"handle":"qa-9e26b44f5bf7","displayName":"QA 9e26b44f5bf7","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c500fcc2-437b-4cad-a1bd-0e45724d28b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-9e26b44f5bf7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14d36e58-d92a-4121-b62c-fafdace1575e","handle":"qa-9e26b44f5bf7","displayName":"QA 9e26b44f5bf7","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.940181036Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-19c2caea-cc44-44df-b5e0-7130154fbab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19c2caea-cc44-44df-b5e0-7130154fbab4
Content-Type: application/json

--- request body ---
{"handle":"qa-25fb8f00beb0","displayName":"QA 25fb8f00beb0","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-19c2caea-cc44-44df-b5e0-7130154fbab4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Location: /v1/accounts/qa-25fb8f00beb0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_66b9c90e-ee56-49f1-820b-1cb697c310d3","handle":"qa-25fb8f00beb0","displayName":"QA 25fb8f00beb0","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.988722741Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-168428a2-4c15-4d15-aad9-fd46e3ea01b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-168428a2-4c15-4d15-aad9-fd46e3ea01b7
Content-Type: application/json

--- request body ---
{"handle":"qa-9e26b44f5bf7","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-168428a2-4c15-4d15-aad9-fd46e3ea01b7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14d36e58-d92a-4121-b62c-fafdace1575e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b6bc2e95-1eb8-459c-82b5-56eb82af9a7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6bc2e95-1eb8-459c-82b5-56eb82af9a7f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-25fb8f00beb0","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6bc2e95-1eb8-459c-82b5-56eb82af9a7f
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
Location: /v1/conversations/cnv_b3e494eb-b0f7-4bc6-86c4-2b1b6860c9a8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b3e494eb-b0f7-4bc6-86c4-2b1b6860c9a8","subject":"Error contract","status":"open","region":"eu","participants":["qa-9e26b44f5bf7","qa-25fb8f00beb0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.058994496Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3c37e521-aa2d-4213-8ba8-b2bd4a481143

--- request headers ---
Accept: application/json
X-Fault-Key: 29ba8adf-e566-4c68-9592-e205a81dcd4e
X-Fault: unavailable-once
X-Correlation-Id: qa-3c37e521-aa2d-4213-8ba8-b2bd4a481143
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c37e521-aa2d-4213-8ba8-b2bd4a481143
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-3c37e521-aa2d-4213-8ba8-b2bd4a481143"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2cd23919-07b4-40e6-a5d0-f57214a29ddf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd23919-07b4-40e6-a5d0-f57214a29ddf
Content-Type: application/json

--- request body ---
{"handle":"qa-25fb8f00beb0","password":"****"}

--- response: 200 in 60 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cd23919-07b4-40e6-a5d0-f57214a29ddf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_66b9c90e-ee56-49f1-820b-1cb697c310d3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ca9a15b-877d-403b-9fce-6a244f522238

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca9a15b-877d-403b-9fce-6a244f522238
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ca9a15b-877d-403b-9fce-6a244f522238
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
correlation: qa-5276067e-d977-4fa4-8cae-9cf9e8534b09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5276067e-d977-4fa4-8cae-9cf9e8534b09
Content-Type: application/json

--- request body ---
{"handle":"qa-25fb8f00beb0","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5276067e-d977-4fa4-8cae-9cf9e8534b09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5276067e-d977-4fa4-8cae-9cf9e8534b09"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ca61f85-aae9-4ff6-9375-d17282e7bd4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ca61f85-aae9-4ff6-9375-d17282e7bd4e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ca61f85-aae9-4ff6-9375-d17282e7bd4e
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
correlation: qa-922b22d3-a72c-4310-840a-ec0651fd47cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-922b22d3-a72c-4310-840a-ec0651fd47cc
Content-Type: application/json

--- request body ---
{"handle":"qa-9e26b44f5bf7","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-922b22d3-a72c-4310-840a-ec0651fd47cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-922b22d3-a72c-4310-840a-ec0651fd47cc"}
```
