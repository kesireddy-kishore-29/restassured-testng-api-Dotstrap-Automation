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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-2ece7a7a-a13d-4df4-9d63-bcd9ed9f1d97` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-b0985a77-0f4f-4c28-b712-e066b540d538` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-9e9d00ad-5581-497b-b870-8d22b4e15a10` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-e78cc156-349c-4265-8c22-c43490577114` |
| 5 | `POST /v1/credits/purchases` | 503 | 15 | `qa-06d7c9a6-7cde-4edc-bb5c-347de15e03f9` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-9aeb9d93-fd48-4fcc-a605-2bd95ba19235` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-7dbeef64-10ba-40a8-8770-106c5308ca54` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-524039b4-bc3e-48e9-ba20-2fdad9df48dd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-1ba4e5ed-e513-461b-934a-8fc6bcee0e03` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-1e311c20-8391-4b4a-a779-6b0fe9f97189` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2ece7a7a-a13d-4df4-9d63-bcd9ed9f1d97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ece7a7a-a13d-4df4-9d63-bcd9ed9f1d97
Content-Type: application/json

--- request body ---
{"handle":"qa-fb317d50b00c","displayName":"QA fb317d50b00c","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ece7a7a-a13d-4df4-9d63-bcd9ed9f1d97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Location: /v1/accounts/qa-fb317d50b00c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_648e2b7a-3ee1-450d-9d15-9adda5c47301","handle":"qa-fb317d50b00c","displayName":"QA fb317d50b00c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.677344028Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b0985a77-0f4f-4c28-b712-e066b540d538

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0985a77-0f4f-4c28-b712-e066b540d538
Content-Type: application/json

--- request body ---
{"handle":"qa-05231cffd0d3","displayName":"QA 05231cffd0d3","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0985a77-0f4f-4c28-b712-e066b540d538
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Location: /v1/accounts/qa-05231cffd0d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_15fd9648-3cb5-4825-ba39-64e825d070e7","handle":"qa-05231cffd0d3","displayName":"QA 05231cffd0d3","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.733811419Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9e9d00ad-5581-497b-b870-8d22b4e15a10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e9d00ad-5581-497b-b870-8d22b4e15a10
Content-Type: application/json

--- request body ---
{"handle":"qa-fb317d50b00c","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e9d00ad-5581-497b-b870-8d22b4e15a10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_648e2b7a-3ee1-450d-9d15-9adda5c47301"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e78cc156-349c-4265-8c22-c43490577114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e78cc156-349c-4265-8c22-c43490577114
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-05231cffd0d3","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e78cc156-349c-4265-8c22-c43490577114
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
Location: /v1/conversations/cnv_a67f7656-72ed-4c65-adc0-c411d249e89f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a67f7656-72ed-4c65-adc0-c411d249e89f","subject":"Error contract","status":"open","region":"eu","participants":["qa-fb317d50b00c","qa-05231cffd0d3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.811846930Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06d7c9a6-7cde-4edc-bb5c-347de15e03f9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ce74d2d833bf4cafbf699025f1b2bf4a
X-Fault: unavailable-once
X-Fault-Key: a1220886-76cf-4c97-88a9-d3ac5350b235
X-Correlation-Id: qa-06d7c9a6-7cde-4edc-bb5c-347de15e03f9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06d7c9a6-7cde-4edc-bb5c-347de15e03f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-06d7c9a6-7cde-4edc-bb5c-347de15e03f9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9aeb9d93-fd48-4fcc-a605-2bd95ba19235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9aeb9d93-fd48-4fcc-a605-2bd95ba19235
Content-Type: application/json

--- request body ---
{"handle":"qa-05231cffd0d3","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-9aeb9d93-fd48-4fcc-a605-2bd95ba19235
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15fd9648-3cb5-4825-ba39-64e825d070e7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7dbeef64-10ba-40a8-8770-106c5308ca54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dbeef64-10ba-40a8-8770-106c5308ca54
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7dbeef64-10ba-40a8-8770-106c5308ca54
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
correlation: qa-524039b4-bc3e-48e9-ba20-2fdad9df48dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-524039b4-bc3e-48e9-ba20-2fdad9df48dd
Content-Type: application/json

--- request body ---
{"handle":"qa-05231cffd0d3","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-524039b4-bc3e-48e9-ba20-2fdad9df48dd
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-524039b4-bc3e-48e9-ba20-2fdad9df48dd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ba4e5ed-e513-461b-934a-8fc6bcee0e03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ba4e5ed-e513-461b-934a-8fc6bcee0e03
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ba4e5ed-e513-461b-934a-8fc6bcee0e03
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
correlation: qa-1e311c20-8391-4b4a-a779-6b0fe9f97189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e311c20-8391-4b4a-a779-6b0fe9f97189
Content-Type: application/json

--- request body ---
{"handle":"qa-fb317d50b00c","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1e311c20-8391-4b4a-a779-6b0fe9f97189
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1e311c20-8391-4b4a-a779-6b0fe9f97189"}
```
