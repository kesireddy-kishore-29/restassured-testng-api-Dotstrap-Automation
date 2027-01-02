# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-11551164-4024-4360-b851-79322375bed8` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-453373e5-2238-45b7-bd56-c32ce940dcaa` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-ad5d8781-2c71-4c68-b7a4-343cb558c233` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-a6d55293-b505-4a7a-92fe-5aca55c00bf2` |
| 5 | `POST /v1/credits/purchases` | 503 | 15 | `qa-b55b631e-3211-4469-a745-22ca93ec7d4f` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-62ce25a5-12ba-4bd5-a9dc-b2333aa183cc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-9e1926f1-4b2a-4e02-8c3e-06793b152d18` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-57302da4-441c-4376-b611-72666dae7a8a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-be280cca-4f13-4028-9d83-a9903940382f` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-a914bf9b-8d35-43d5-87c0-7d1bf059e69d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-11551164-4024-4360-b851-79322375bed8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11551164-4024-4360-b851-79322375bed8
Content-Type: application/json

--- request body ---
{"handle":"qa-787d7a83c465","displayName":"QA 787d7a83c465","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-11551164-4024-4360-b851-79322375bed8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 8
Location: /v1/accounts/qa-787d7a83c465
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22e73f67-aef1-42c2-8720-88f6b5139fb6","handle":"qa-787d7a83c465","displayName":"QA 787d7a83c465","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.056801852Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-453373e5-2238-45b7-bd56-c32ce940dcaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-453373e5-2238-45b7-bd56-c32ce940dcaa
Content-Type: application/json

--- request body ---
{"handle":"qa-4ae029327f00","displayName":"QA 4ae029327f00","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-453373e5-2238-45b7-bd56-c32ce940dcaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 8
Location: /v1/accounts/qa-4ae029327f00
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3682167-0c0b-4550-87d9-f387e6c7b4e0","handle":"qa-4ae029327f00","displayName":"QA 4ae029327f00","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.097957155Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ad5d8781-2c71-4c68-b7a4-343cb558c233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad5d8781-2c71-4c68-b7a4-343cb558c233
Content-Type: application/json

--- request body ---
{"handle":"qa-787d7a83c465","password":"****"}

--- response: 200 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad5d8781-2c71-4c68-b7a4-343cb558c233
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22e73f67-aef1-42c2-8720-88f6b5139fb6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a6d55293-b505-4a7a-92fe-5aca55c00bf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6d55293-b505-4a7a-92fe-5aca55c00bf2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4ae029327f00","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6d55293-b505-4a7a-92fe-5aca55c00bf2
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
Location: /v1/conversations/cnv_53ce0924-b37b-4eb5-a70b-ca43476dff64
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_53ce0924-b37b-4eb5-a70b-ca43476dff64","subject":"Error contract","status":"open","region":"eu","participants":["qa-787d7a83c465","qa-4ae029327f00"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.157443631Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b55b631e-3211-4469-a745-22ca93ec7d4f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
Idempotency-Key: qa-6487c406833943c08313a1211ad23145
X-Fault-Key: af7cbbc8-98fa-46de-9e19-5223b1044648
X-Correlation-Id: qa-b55b631e-3211-4469-a745-22ca93ec7d4f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b55b631e-3211-4469-a745-22ca93ec7d4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-b55b631e-3211-4469-a745-22ca93ec7d4f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-62ce25a5-12ba-4bd5-a9dc-b2333aa183cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62ce25a5-12ba-4bd5-a9dc-b2333aa183cc
Content-Type: application/json

--- request body ---
{"handle":"qa-4ae029327f00","password":"****"}

--- response: 200 in 46 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-62ce25a5-12ba-4bd5-a9dc-b2333aa183cc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3682167-0c0b-4550-87d9-f387e6c7b4e0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e1926f1-4b2a-4e02-8c3e-06793b152d18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e1926f1-4b2a-4e02-8c3e-06793b152d18
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e1926f1-4b2a-4e02-8c3e-06793b152d18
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
correlation: qa-57302da4-441c-4376-b611-72666dae7a8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57302da4-441c-4376-b611-72666dae7a8a
Content-Type: application/json

--- request body ---
{"handle":"qa-4ae029327f00","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57302da4-441c-4376-b611-72666dae7a8a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-57302da4-441c-4376-b611-72666dae7a8a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be280cca-4f13-4028-9d83-a9903940382f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be280cca-4f13-4028-9d83-a9903940382f
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be280cca-4f13-4028-9d83-a9903940382f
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
correlation: qa-a914bf9b-8d35-43d5-87c0-7d1bf059e69d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a914bf9b-8d35-43d5-87c0-7d1bf059e69d
Content-Type: application/json

--- request body ---
{"handle":"qa-787d7a83c465","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a914bf9b-8d35-43d5-87c0-7d1bf059e69d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a914bf9b-8d35-43d5-87c0-7d1bf059e69d"}
```
