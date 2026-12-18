# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 79 | `qa-711f96a8-4f97-4c0e-8fcc-2e339c2a5ea2` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-5185ebc5-c7ba-473e-ab06-2e478e5e975e` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-69912a1a-9cf8-4fda-82d9-4c8534c351eb` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-119f00d8-672f-4ffa-a3e2-c147c69ee820` |
| 5 | `GET /v1/conversations/{id}` | 503 | 16 | `qa-5e8b3afb-7e67-4ead-a45f-1b05e46f495f` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-33667a79-0df9-4a28-8b0a-5f6af10e2284` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-eb04499f-ee9d-4973-ba11-014723c6d1d4` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-695bf2a1-a426-4a2b-ad4b-83a84bb79fe8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-6cf59701-f89d-41c5-8a3d-77e10c4dd398` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-8d9e1447-8b36-4337-aa4d-9cefca6303ca` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-711f96a8-4f97-4c0e-8fcc-2e339c2a5ea2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-711f96a8-4f97-4c0e-8fcc-2e339c2a5ea2
Content-Type: application/json

--- request body ---
{"handle":"qa-1cdc28508806","displayName":"QA 1cdc28508806","password":"****","region":"eu"}

--- response: 201 in 79 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-711f96a8-4f97-4c0e-8fcc-2e339c2a5ea2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Location: /v1/accounts/qa-1cdc28508806
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c09a11f-414b-4d03-b920-ffeae9085355","handle":"qa-1cdc28508806","displayName":"QA 1cdc28508806","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.095898613Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5185ebc5-c7ba-473e-ab06-2e478e5e975e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5185ebc5-c7ba-473e-ab06-2e478e5e975e
Content-Type: application/json

--- request body ---
{"handle":"qa-ef89295e0b48","displayName":"QA ef89295e0b48","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-5185ebc5-c7ba-473e-ab06-2e478e5e975e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Location: /v1/accounts/qa-ef89295e0b48
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0c503cc-6aef-4c43-91dd-b69e933cdd3d","handle":"qa-ef89295e0b48","displayName":"QA ef89295e0b48","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.150198048Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-69912a1a-9cf8-4fda-82d9-4c8534c351eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69912a1a-9cf8-4fda-82d9-4c8534c351eb
Content-Type: application/json

--- request body ---
{"handle":"qa-1cdc28508806","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-69912a1a-9cf8-4fda-82d9-4c8534c351eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c09a11f-414b-4d03-b920-ffeae9085355"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-119f00d8-672f-4ffa-a3e2-c147c69ee820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-119f00d8-672f-4ffa-a3e2-c147c69ee820
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ef89295e0b48","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-119f00d8-672f-4ffa-a3e2-c147c69ee820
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
Location: /v1/conversations/cnv_d7b3be52-fa46-491f-8a03-bfc4ee77d25c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d7b3be52-fa46-491f-8a03-bfc4ee77d25c","subject":"Error contract","status":"open","region":"eu","participants":["qa-1cdc28508806","qa-ef89295e0b48"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.228767978Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_d7b3be52-fa46-491f-8a03-bfc4ee77d25c
correlation: qa-5e8b3afb-7e67-4ead-a45f-1b05e46f495f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b980104a-6700-4373-906b-fcf50a6cd8b5
X-Correlation-Id: qa-5e8b3afb-7e67-4ead-a45f-1b05e46f495f
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e8b3afb-7e67-4ead-a45f-1b05e46f495f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_d7b3be52-fa46-491f-8a03-bfc4ee77d25c","correlationId":"qa-5e8b3afb-7e67-4ead-a45f-1b05e46f495f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-33667a79-0df9-4a28-8b0a-5f6af10e2284

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33667a79-0df9-4a28-8b0a-5f6af10e2284
Content-Type: application/json

--- request body ---
{"handle":"qa-ef89295e0b48","password":"****"}

--- response: 200 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-33667a79-0df9-4a28-8b0a-5f6af10e2284
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0c503cc-6aef-4c43-91dd-b69e933cdd3d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb04499f-ee9d-4973-ba11-014723c6d1d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb04499f-ee9d-4973-ba11-014723c6d1d4
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb04499f-ee9d-4973-ba11-014723c6d1d4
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
correlation: qa-695bf2a1-a426-4a2b-ad4b-83a84bb79fe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-695bf2a1-a426-4a2b-ad4b-83a84bb79fe8
Content-Type: application/json

--- request body ---
{"handle":"qa-ef89295e0b48","password":"****"}

--- response: 401 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-695bf2a1-a426-4a2b-ad4b-83a84bb79fe8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-695bf2a1-a426-4a2b-ad4b-83a84bb79fe8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6cf59701-f89d-41c5-8a3d-77e10c4dd398

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cf59701-f89d-41c5-8a3d-77e10c4dd398
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6cf59701-f89d-41c5-8a3d-77e10c4dd398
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
correlation: qa-8d9e1447-8b36-4337-aa4d-9cefca6303ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d9e1447-8b36-4337-aa4d-9cefca6303ca
Content-Type: application/json

--- request body ---
{"handle":"qa-1cdc28508806","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d9e1447-8b36-4337-aa4d-9cefca6303ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d9e1447-8b36-4337-aa4d-9cefca6303ca"}
```
