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
| 1 | `POST /v1/accounts` | 201 | 64 | `qa-cf9f380c-3012-49a6-9fc9-2f122a3086e3` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-29ab62da-29ae-46b2-b904-35ad9985c4dd` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-be8f2ebf-a9f5-4c6c-a802-6fc17b5dc734` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-521d73ba-cc9a-4233-af77-547d911b9f98` |
| 5 | `POST /v1/credits/purchases` | 400 | 27 | `qa-6bf37b90-aa81-4aa4-b6ae-fd3e91ec3afb` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-790ed8e4-8ea6-461e-9363-fa9f9f70b6e5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f7aadf83-bb98-459f-896f-963a37a79cfd` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-bb8b952b-d923-45a3-8e3a-31a68349b5c5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-2e32312b-64d2-4e5f-9837-ad2436608419` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-b8d00fa4-6608-4e53-a92b-05a8768a8300` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cf9f380c-3012-49a6-9fc9-2f122a3086e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf9f380c-3012-49a6-9fc9-2f122a3086e3
Content-Type: application/json

--- request body ---
{"handle":"qa-89d97139270d","displayName":"QA 89d97139270d","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf9f380c-3012-49a6-9fc9-2f122a3086e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Location: /v1/accounts/qa-89d97139270d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7fdffb1f-2958-48c6-893d-874a3dfbb259","handle":"qa-89d97139270d","displayName":"QA 89d97139270d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.855603604Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-29ab62da-29ae-46b2-b904-35ad9985c4dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29ab62da-29ae-46b2-b904-35ad9985c4dd
Content-Type: application/json

--- request body ---
{"handle":"qa-1ca532051401","displayName":"QA 1ca532051401","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-29ab62da-29ae-46b2-b904-35ad9985c4dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Location: /v1/accounts/qa-1ca532051401
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0867b3f2-4973-4e23-adf7-e94a2450a311","handle":"qa-1ca532051401","displayName":"QA 1ca532051401","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.894273103Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-be8f2ebf-a9f5-4c6c-a802-6fc17b5dc734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be8f2ebf-a9f5-4c6c-a802-6fc17b5dc734
Content-Type: application/json

--- request body ---
{"handle":"qa-89d97139270d","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-be8f2ebf-a9f5-4c6c-a802-6fc17b5dc734
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7fdffb1f-2958-48c6-893d-874a3dfbb259"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-521d73ba-cc9a-4233-af77-547d911b9f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-521d73ba-cc9a-4233-af77-547d911b9f98
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1ca532051401","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-521d73ba-cc9a-4233-af77-547d911b9f98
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
Location: /v1/conversations/cnv_516b86b3-2d12-422d-93ba-c64f3c729794
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_516b86b3-2d12-422d-93ba-c64f3c729794","subject":"Error contract","status":"open","region":"eu","participants":["qa-89d97139270d","qa-1ca532051401"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.969769550Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6bf37b90-aa81-4aa4-b6ae-fd3e91ec3afb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7d3a3e00142d4a03a0d03c766c5008a9
X-Correlation-Id: qa-6bf37b90-aa81-4aa4-b6ae-fd3e91ec3afb
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6bf37b90-aa81-4aa4-b6ae-fd3e91ec3afb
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-6bf37b90-aa81-4aa4-b6ae-fd3e91ec3afb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-790ed8e4-8ea6-461e-9363-fa9f9f70b6e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-790ed8e4-8ea6-461e-9363-fa9f9f70b6e5
Content-Type: application/json

--- request body ---
{"handle":"qa-1ca532051401","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-790ed8e4-8ea6-461e-9363-fa9f9f70b6e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0867b3f2-4973-4e23-adf7-e94a2450a311"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7aadf83-bb98-459f-896f-963a37a79cfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7aadf83-bb98-459f-896f-963a37a79cfd
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7aadf83-bb98-459f-896f-963a37a79cfd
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
correlation: qa-bb8b952b-d923-45a3-8e3a-31a68349b5c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb8b952b-d923-45a3-8e3a-31a68349b5c5
Content-Type: application/json

--- request body ---
{"handle":"qa-1ca532051401","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb8b952b-d923-45a3-8e3a-31a68349b5c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bb8b952b-d923-45a3-8e3a-31a68349b5c5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2e32312b-64d2-4e5f-9837-ad2436608419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e32312b-64d2-4e5f-9837-ad2436608419
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2e32312b-64d2-4e5f-9837-ad2436608419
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
correlation: qa-b8d00fa4-6608-4e53-a92b-05a8768a8300

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8d00fa4-6608-4e53-a92b-05a8768a8300
Content-Type: application/json

--- request body ---
{"handle":"qa-89d97139270d","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8d00fa4-6608-4e53-a92b-05a8768a8300
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8d00fa4-6608-4e53-a92b-05a8768a8300"}
```
