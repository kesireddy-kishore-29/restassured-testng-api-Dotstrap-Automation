# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-a15c746c-7f25-498f-8199-4750894f56c8` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-3e58db43-32ac-4c01-bc5c-5fe04d4cb251` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-88becada-2e64-48d9-ae87-2a098813cc10` |
| 4 | `POST /v1/auth/token` | 200 | 11 | `qa-21519507-2012-421d-af74-902053088958` |
| 5 | `GET /v1/accounts/me` | 200 | 4 | `qa-f501267c-1e79-47cc-ae17-0441b745146a` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 15 | `qa-c9619573-fcdd-4c6d-ba95-14a123848ac1` |
| 7 | `POST /v1/auth/token` | 200 | 11 | `qa-ffb65f62-5248-4ca8-8b44-7f8d0d88fc02` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9ebe73bc-0f8d-4605-b409-1a802bd0a081` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-8841a796-c299-4a4a-9b75-3d2bbc0745d5` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-19ae04cc-cca7-48ea-9507-54b19cc06460` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-1c3b61ee-da89-4aac-867a-8ea07cf381fd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a15c746c-7f25-498f-8199-4750894f56c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a15c746c-7f25-498f-8199-4750894f56c8
Content-Type: application/json

--- request body ---
{"handle":"qa-2894be519daf","displayName":"QA 2894be519daf","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-a15c746c-7f25-498f-8199-4750894f56c8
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
Location: /v1/accounts/qa-2894be519daf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e42e587-9fb1-40d1-bc85-63e0f31d645d","handle":"qa-2894be519daf","displayName":"QA 2894be519daf","region":"eu","role":"user","createdAt":"2026-12-03T00:40:33.776198379Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3e58db43-32ac-4c01-bc5c-5fe04d4cb251

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e58db43-32ac-4c01-bc5c-5fe04d4cb251
Content-Type: application/json

--- request body ---
{"handle":"qa-12076bdd4340","displayName":"QA 12076bdd4340","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e58db43-32ac-4c01-bc5c-5fe04d4cb251
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-12076bdd4340
X-Served-Region: us
Content-Length: 181

{"id":"acc_187132a4-a808-42d3-b7cb-4f9c68b9c084","handle":"qa-12076bdd4340","displayName":"QA 12076bdd4340","region":"us","role":"user","createdAt":"2026-12-03T00:40:33.793791604Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-88becada-2e64-48d9-ae87-2a098813cc10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88becada-2e64-48d9-ae87-2a098813cc10
Content-Type: application/json

--- request body ---
{"handle":"qa-2894be519daf","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-88becada-2e64-48d9-ae87-2a098813cc10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e42e587-9fb1-40d1-bc85-63e0f31d645d"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-21519507-2012-421d-af74-902053088958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21519507-2012-421d-af74-902053088958
Content-Type: application/json

--- request body ---
{"handle":"qa-2894be519daf","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-21519507-2012-421d-af74-902053088958
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e42e587-9fb1-40d1-bc85-63e0f31d645d"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f501267c-1e79-47cc-ae17-0441b745146a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f501267c-1e79-47cc-ae17-0441b745146a
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f501267c-1e79-47cc-ae17-0441b745146a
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
Content-Length: 181

{"id":"acc_5e42e587-9fb1-40d1-bc85-63e0f31d645d","handle":"qa-2894be519daf","displayName":"QA 2894be519daf","region":"eu","role":"user","createdAt":"2026-12-03T00:40:33.776198379Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-12076bdd4340
correlation: qa-c9619573-fcdd-4c6d-ba95-14a123848ac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9619573-fcdd-4c6d-ba95-14a123848ac1
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9619573-fcdd-4c6d-ba95-14a123848ac1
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
Content-Length: 74

{"handle":"qa-12076bdd4340","displayName":"QA 12076bdd4340","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-ffb65f62-5248-4ca8-8b44-7f8d0d88fc02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffb65f62-5248-4ca8-8b44-7f8d0d88fc02
Content-Type: application/json

--- request body ---
{"handle":"qa-12076bdd4340","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffb65f62-5248-4ca8-8b44-7f8d0d88fc02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_187132a4-a808-42d3-b7cb-4f9c68b9c084"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ebe73bc-0f8d-4605-b409-1a802bd0a081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ebe73bc-0f8d-4605-b409-1a802bd0a081
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ebe73bc-0f8d-4605-b409-1a802bd0a081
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8841a796-c299-4a4a-9b75-3d2bbc0745d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8841a796-c299-4a4a-9b75-3d2bbc0745d5
Content-Type: application/json

--- request body ---
{"handle":"qa-12076bdd4340","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8841a796-c299-4a4a-9b75-3d2bbc0745d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8841a796-c299-4a4a-9b75-3d2bbc0745d5"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-19ae04cc-cca7-48ea-9507-54b19cc06460

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19ae04cc-cca7-48ea-9507-54b19cc06460
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-19ae04cc-cca7-48ea-9507-54b19cc06460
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-1c3b61ee-da89-4aac-867a-8ea07cf381fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c3b61ee-da89-4aac-867a-8ea07cf381fd
Content-Type: application/json

--- request body ---
{"handle":"qa-2894be519daf","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c3b61ee-da89-4aac-867a-8ea07cf381fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c3b61ee-da89-4aac-867a-8ea07cf381fd"}
```
