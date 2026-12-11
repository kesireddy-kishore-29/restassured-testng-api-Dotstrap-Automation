# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-62feaffc-b152-4c7d-ba15-6450d447a5e3` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-073fdc11-b579-4137-9a12-2c4298820cd6` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-28d8f1ba-bb4f-46dd-afab-be8614fb97ad` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-bf00fc3a-d8b2-45f4-8840-7d62e87482bf` |
| 5 | `POST /v1/auth/token` | 400 | 13 | `qa-f20f3aec-bd94-4b04-9080-b0fd68d7ea02` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-2ca3dee0-dc3a-4943-9126-ae294fc7ed7f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-88746340-eced-4698-bb57-4e136a5c2240` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-96d1c5bb-1645-4794-ac4f-daa5feec5321` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-66d1f617-42f5-4893-917e-18b8c9a294c6` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-f0dc7841-9f0a-4599-925c-e0d0a0e09c9e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-62feaffc-b152-4c7d-ba15-6450d447a5e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62feaffc-b152-4c7d-ba15-6450d447a5e3
Content-Type: application/json

--- request body ---
{"handle":"qa-f2871caef18d","displayName":"QA f2871caef18d","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-62feaffc-b152-4c7d-ba15-6450d447a5e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-f2871caef18d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06d7082b-eb58-490e-ad93-b74403df36ee","handle":"qa-f2871caef18d","displayName":"QA f2871caef18d","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.955535987Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-073fdc11-b579-4137-9a12-2c4298820cd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-073fdc11-b579-4137-9a12-2c4298820cd6
Content-Type: application/json

--- request body ---
{"handle":"qa-c1d4bd5449f2","displayName":"QA c1d4bd5449f2","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-073fdc11-b579-4137-9a12-2c4298820cd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Location: /v1/accounts/qa-c1d4bd5449f2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_56e4fc69-3844-4a71-8a27-83212f1cd0f2","handle":"qa-c1d4bd5449f2","displayName":"QA c1d4bd5449f2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.019612785Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-28d8f1ba-bb4f-46dd-afab-be8614fb97ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28d8f1ba-bb4f-46dd-afab-be8614fb97ad
Content-Type: application/json

--- request body ---
{"handle":"qa-f2871caef18d","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-28d8f1ba-bb4f-46dd-afab-be8614fb97ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06d7082b-eb58-490e-ad93-b74403df36ee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bf00fc3a-d8b2-45f4-8840-7d62e87482bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf00fc3a-d8b2-45f4-8840-7d62e87482bf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c1d4bd5449f2","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf00fc3a-d8b2-45f4-8840-7d62e87482bf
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
Location: /v1/conversations/cnv_1a73e018-7edb-4f1f-ae6e-d1c32ffc94f7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1a73e018-7edb-4f1f-ae6e-d1c32ffc94f7","subject":"Error contract","status":"open","region":"eu","participants":["qa-f2871caef18d","qa-c1d4bd5449f2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.087035877Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f20f3aec-bd94-4b04-9080-b0fd68d7ea02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f20f3aec-bd94-4b04-9080-b0fd68d7ea02
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f20f3aec-bd94-4b04-9080-b0fd68d7ea02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-f20f3aec-bd94-4b04-9080-b0fd68d7ea02"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2ca3dee0-dc3a-4943-9126-ae294fc7ed7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ca3dee0-dc3a-4943-9126-ae294fc7ed7f
Content-Type: application/json

--- request body ---
{"handle":"qa-c1d4bd5449f2","password":"****"}

--- response: 200 in 54 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ca3dee0-dc3a-4943-9126-ae294fc7ed7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56e4fc69-3844-4a71-8a27-83212f1cd0f2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-88746340-eced-4698-bb57-4e136a5c2240

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88746340-eced-4698-bb57-4e136a5c2240
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-88746340-eced-4698-bb57-4e136a5c2240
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
correlation: qa-96d1c5bb-1645-4794-ac4f-daa5feec5321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96d1c5bb-1645-4794-ac4f-daa5feec5321
Content-Type: application/json

--- request body ---
{"handle":"qa-c1d4bd5449f2","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96d1c5bb-1645-4794-ac4f-daa5feec5321
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96d1c5bb-1645-4794-ac4f-daa5feec5321"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-66d1f617-42f5-4893-917e-18b8c9a294c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66d1f617-42f5-4893-917e-18b8c9a294c6
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-66d1f617-42f5-4893-917e-18b8c9a294c6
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
correlation: qa-f0dc7841-9f0a-4599-925c-e0d0a0e09c9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0dc7841-9f0a-4599-925c-e0d0a0e09c9e
Content-Type: application/json

--- request body ---
{"handle":"qa-f2871caef18d","password":"****"}

--- response: 401 in 39 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0dc7841-9f0a-4599-925c-e0d0a0e09c9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0dc7841-9f0a-4599-925c-e0d0a0e09c9e"}
```
