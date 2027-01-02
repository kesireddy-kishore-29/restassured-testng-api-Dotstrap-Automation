# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-8410f0da-ea06-4752-918b-3e8360f58236` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-52c0883e-262f-4026-8bd1-a93121698112` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-c5acdcea-1fe9-4008-9586-fec02369d08d` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-7ef9c6a9-1338-4703-811d-a80f570b94be` |
| 5 | `GET /v1/credits/ledger` | 503 | 13 | `qa-6a27f9f6-8a84-43c3-baed-a0e8f11ce918` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-822a5e00-34c7-43c4-a2a2-6267e17b4737` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-4a0b7411-eb1d-4895-bd84-0ed93d6161c8` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-69c7b7eb-718c-4606-a295-b3542920cdb8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-fa398fdc-5596-4f0e-90a7-7a88d6260e31` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-2ea4861b-4f33-4d48-bae9-0cb89ce6de35` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8410f0da-ea06-4752-918b-3e8360f58236

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8410f0da-ea06-4752-918b-3e8360f58236
Content-Type: application/json

--- request body ---
{"handle":"qa-386393f66b9f","displayName":"QA 386393f66b9f","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8410f0da-ea06-4752-918b-3e8360f58236
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Location: /v1/accounts/qa-386393f66b9f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8aa57652-21ef-4182-811c-7dc30c50dca9","handle":"qa-386393f66b9f","displayName":"QA 386393f66b9f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.955651719Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-52c0883e-262f-4026-8bd1-a93121698112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52c0883e-262f-4026-8bd1-a93121698112
Content-Type: application/json

--- request body ---
{"handle":"qa-65a1b992c539","displayName":"QA 65a1b992c539","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-52c0883e-262f-4026-8bd1-a93121698112
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Location: /v1/accounts/qa-65a1b992c539
X-Served-Region: eu
Content-Length: 181

{"id":"acc_189b8551-7703-44eb-86b7-edc62a4ac546","handle":"qa-65a1b992c539","displayName":"QA 65a1b992c539","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.990851952Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c5acdcea-1fe9-4008-9586-fec02369d08d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5acdcea-1fe9-4008-9586-fec02369d08d
Content-Type: application/json

--- request body ---
{"handle":"qa-386393f66b9f","password":"****"}

--- response: 200 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5acdcea-1fe9-4008-9586-fec02369d08d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8aa57652-21ef-4182-811c-7dc30c50dca9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7ef9c6a9-1338-4703-811d-a80f570b94be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ef9c6a9-1338-4703-811d-a80f570b94be
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-65a1b992c539","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ef9c6a9-1338-4703-811d-a80f570b94be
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
Location: /v1/conversations/cnv_f43672b0-0f75-4b1b-b09b-d11b2b2877bd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f43672b0-0f75-4b1b-b09b-d11b2b2877bd","subject":"Error contract","status":"open","region":"eu","participants":["qa-386393f66b9f","qa-65a1b992c539"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.049054223Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-6a27f9f6-8a84-43c3-baed-a0e8f11ce918

--- request headers ---
Accept: application/json
X-Fault-Key: dcba6500-2493-4884-93d3-d708343fd878
X-Fault: unavailable-once
X-Correlation-Id: qa-6a27f9f6-8a84-43c3-baed-a0e8f11ce918
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a27f9f6-8a84-43c3-baed-a0e8f11ce918
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-6a27f9f6-8a84-43c3-baed-a0e8f11ce918"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-822a5e00-34c7-43c4-a2a2-6267e17b4737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-822a5e00-34c7-43c4-a2a2-6267e17b4737
Content-Type: application/json

--- request body ---
{"handle":"qa-65a1b992c539","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-822a5e00-34c7-43c4-a2a2-6267e17b4737
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_189b8551-7703-44eb-86b7-edc62a4ac546"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4a0b7411-eb1d-4895-bd84-0ed93d6161c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a0b7411-eb1d-4895-bd84-0ed93d6161c8
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4a0b7411-eb1d-4895-bd84-0ed93d6161c8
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
correlation: qa-69c7b7eb-718c-4606-a295-b3542920cdb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c7b7eb-718c-4606-a295-b3542920cdb8
Content-Type: application/json

--- request body ---
{"handle":"qa-65a1b992c539","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69c7b7eb-718c-4606-a295-b3542920cdb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69c7b7eb-718c-4606-a295-b3542920cdb8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa398fdc-5596-4f0e-90a7-7a88d6260e31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa398fdc-5596-4f0e-90a7-7a88d6260e31
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa398fdc-5596-4f0e-90a7-7a88d6260e31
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
correlation: qa-2ea4861b-4f33-4d48-bae9-0cb89ce6de35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ea4861b-4f33-4d48-bae9-0cb89ce6de35
Content-Type: application/json

--- request body ---
{"handle":"qa-386393f66b9f","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ea4861b-4f33-4d48-bae9-0cb89ce6de35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2ea4861b-4f33-4d48-bae9-0cb89ce6de35"}
```
