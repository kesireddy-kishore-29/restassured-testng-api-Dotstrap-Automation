# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-f02cf653-c1fc-45ea-b89b-9aae7bd386a6` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-ad000896-6fab-47cc-8739-988e769ef834` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-024262e1-f714-433e-94ca-731349b9ed30` |
| 4 | `POST /v1/conversations` | 201 | 35 | `qa-5bafa783-8353-4b18-8b9a-4aabf4fb013b` |
| 5 | `GET /v1/credits/balance` | 503 | 14 | `qa-7595a92b-383b-4528-b0cb-5ad9179e0e38` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-3cc01d77-ffe3-40f8-9669-de486cae18a5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-90d83b72-0f8a-413c-82b1-0690871c6bca` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-10d52c8b-5a7a-44ef-8737-7365e7f3064e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-17195baf-3655-4c4b-9799-8b3cd52d0d5e` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-3b5896e8-9b18-4773-ae03-98bec4509ef0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f02cf653-c1fc-45ea-b89b-9aae7bd386a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f02cf653-c1fc-45ea-b89b-9aae7bd386a6
Content-Type: application/json

--- request body ---
{"handle":"qa-044655e654c9","displayName":"QA 044655e654c9","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f02cf653-c1fc-45ea-b89b-9aae7bd386a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 8
Location: /v1/accounts/qa-044655e654c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e5db8e3b-efeb-48cc-90f3-d1841fa5e38c","handle":"qa-044655e654c9","displayName":"QA 044655e654c9","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.571517148Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ad000896-6fab-47cc-8739-988e769ef834

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad000896-6fab-47cc-8739-988e769ef834
Content-Type: application/json

--- request body ---
{"handle":"qa-323cf22e4246","displayName":"QA 323cf22e4246","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad000896-6fab-47cc-8739-988e769ef834
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Location: /v1/accounts/qa-323cf22e4246
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ecccd83-91c7-4581-9f9c-ae7add61c09f","handle":"qa-323cf22e4246","displayName":"QA 323cf22e4246","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.629871578Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-024262e1-f714-433e-94ca-731349b9ed30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-024262e1-f714-433e-94ca-731349b9ed30
Content-Type: application/json

--- request body ---
{"handle":"qa-044655e654c9","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-024262e1-f714-433e-94ca-731349b9ed30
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e5db8e3b-efeb-48cc-90f3-d1841fa5e38c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5bafa783-8353-4b18-8b9a-4aabf4fb013b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bafa783-8353-4b18-8b9a-4aabf4fb013b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-323cf22e4246","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bafa783-8353-4b18-8b9a-4aabf4fb013b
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
Location: /v1/conversations/cnv_50c30247-d939-46f0-b2a5-7cd00fe0dcb5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_50c30247-d939-46f0-b2a5-7cd00fe0dcb5","subject":"Error contract","status":"open","region":"eu","participants":["qa-044655e654c9","qa-323cf22e4246"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.704844636Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-7595a92b-383b-4528-b0cb-5ad9179e0e38

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 63ffa1a6-6ea6-4273-ba08-90935800b9a2
X-Correlation-Id: qa-7595a92b-383b-4528-b0cb-5ad9179e0e38
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7595a92b-383b-4528-b0cb-5ad9179e0e38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-7595a92b-383b-4528-b0cb-5ad9179e0e38"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3cc01d77-ffe3-40f8-9669-de486cae18a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cc01d77-ffe3-40f8-9669-de486cae18a5
Content-Type: application/json

--- request body ---
{"handle":"qa-323cf22e4246","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cc01d77-ffe3-40f8-9669-de486cae18a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5ecccd83-91c7-4581-9f9c-ae7add61c09f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90d83b72-0f8a-413c-82b1-0690871c6bca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90d83b72-0f8a-413c-82b1-0690871c6bca
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90d83b72-0f8a-413c-82b1-0690871c6bca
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
correlation: qa-10d52c8b-5a7a-44ef-8737-7365e7f3064e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10d52c8b-5a7a-44ef-8737-7365e7f3064e
Content-Type: application/json

--- request body ---
{"handle":"qa-323cf22e4246","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10d52c8b-5a7a-44ef-8737-7365e7f3064e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-10d52c8b-5a7a-44ef-8737-7365e7f3064e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-17195baf-3655-4c4b-9799-8b3cd52d0d5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17195baf-3655-4c4b-9799-8b3cd52d0d5e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-17195baf-3655-4c4b-9799-8b3cd52d0d5e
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
correlation: qa-3b5896e8-9b18-4773-ae03-98bec4509ef0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b5896e8-9b18-4773-ae03-98bec4509ef0
Content-Type: application/json

--- request body ---
{"handle":"qa-044655e654c9","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b5896e8-9b18-4773-ae03-98bec4509ef0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b5896e8-9b18-4773-ae03-98bec4509ef0"}
```
