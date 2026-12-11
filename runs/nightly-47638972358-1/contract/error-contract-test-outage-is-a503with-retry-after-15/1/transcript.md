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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-33b80d6a-525d-4769-9079-6cabeb40dfff` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-030376e3-818b-401e-8e8a-a031b10316d2` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-4bf0b314-31e6-4151-a1fe-3d3918b87ecc` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-773654e8-7b2b-4d70-baad-a39239585bf9` |
| 5 | `POST /v1/credits/purchases` | 503 | 20 | `qa-0f1bc745-b473-4f16-9f5c-ec2a4f01b9bd` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-ac92e2e0-0f2d-42bc-ae44-6599a43897dc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-448d3f5f-017b-4a9b-a62c-8f21491068cb` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-b2bea8e5-abb7-430a-b38b-c2f339689e40` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-09e1d8c0-8039-485a-ba4b-62fc176b294d` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-51c11ef8-b743-45ce-86e9-37d5f2392a5f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-33b80d6a-525d-4769-9079-6cabeb40dfff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33b80d6a-525d-4769-9079-6cabeb40dfff
Content-Type: application/json

--- request body ---
{"handle":"qa-9611c5e03b88","displayName":"QA 9611c5e03b88","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-33b80d6a-525d-4769-9079-6cabeb40dfff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Location: /v1/accounts/qa-9611c5e03b88
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d9a6c1b-c60a-411b-a5aa-e4e4fb6f98ec","handle":"qa-9611c5e03b88","displayName":"QA 9611c5e03b88","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.208769293Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-030376e3-818b-401e-8e8a-a031b10316d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-030376e3-818b-401e-8e8a-a031b10316d2
Content-Type: application/json

--- request body ---
{"handle":"qa-2aa7d48c6304","displayName":"QA 2aa7d48c6304","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-030376e3-818b-401e-8e8a-a031b10316d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Location: /v1/accounts/qa-2aa7d48c6304
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48bcbd1a-f29f-4c05-a291-69f1b088dbae","handle":"qa-2aa7d48c6304","displayName":"QA 2aa7d48c6304","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.251506738Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4bf0b314-31e6-4151-a1fe-3d3918b87ecc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf0b314-31e6-4151-a1fe-3d3918b87ecc
Content-Type: application/json

--- request body ---
{"handle":"qa-9611c5e03b88","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bf0b314-31e6-4151-a1fe-3d3918b87ecc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d9a6c1b-c60a-411b-a5aa-e4e4fb6f98ec"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-773654e8-7b2b-4d70-baad-a39239585bf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-773654e8-7b2b-4d70-baad-a39239585bf9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2aa7d48c6304","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-773654e8-7b2b-4d70-baad-a39239585bf9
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
Location: /v1/conversations/cnv_adf97dc0-9e56-471f-89bd-6c3867ff5660
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_adf97dc0-9e56-471f-89bd-6c3867ff5660","subject":"Error contract","status":"open","region":"eu","participants":["qa-9611c5e03b88","qa-2aa7d48c6304"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.329541101Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0f1bc745-b473-4f16-9f5c-ec2a4f01b9bd

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
Idempotency-Key: qa-f25fe71b811d4ece9ef4845b0b081992
X-Fault-Key: c847d1c9-e030-4e1b-9ddf-c2b78e86bab8
X-Correlation-Id: qa-0f1bc745-b473-4f16-9f5c-ec2a4f01b9bd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f1bc745-b473-4f16-9f5c-ec2a4f01b9bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-0f1bc745-b473-4f16-9f5c-ec2a4f01b9bd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ac92e2e0-0f2d-42bc-ae44-6599a43897dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac92e2e0-0f2d-42bc-ae44-6599a43897dc
Content-Type: application/json

--- request body ---
{"handle":"qa-2aa7d48c6304","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac92e2e0-0f2d-42bc-ae44-6599a43897dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48bcbd1a-f29f-4c05-a291-69f1b088dbae"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-448d3f5f-017b-4a9b-a62c-8f21491068cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-448d3f5f-017b-4a9b-a62c-8f21491068cb
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-448d3f5f-017b-4a9b-a62c-8f21491068cb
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
correlation: qa-b2bea8e5-abb7-430a-b38b-c2f339689e40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2bea8e5-abb7-430a-b38b-c2f339689e40
Content-Type: application/json

--- request body ---
{"handle":"qa-2aa7d48c6304","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2bea8e5-abb7-430a-b38b-c2f339689e40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2bea8e5-abb7-430a-b38b-c2f339689e40"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-09e1d8c0-8039-485a-ba4b-62fc176b294d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09e1d8c0-8039-485a-ba4b-62fc176b294d
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-09e1d8c0-8039-485a-ba4b-62fc176b294d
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
correlation: qa-51c11ef8-b743-45ce-86e9-37d5f2392a5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51c11ef8-b743-45ce-86e9-37d5f2392a5f
Content-Type: application/json

--- request body ---
{"handle":"qa-9611c5e03b88","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51c11ef8-b743-45ce-86e9-37d5f2392a5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51c11ef8-b743-45ce-86e9-37d5f2392a5f"}
```
