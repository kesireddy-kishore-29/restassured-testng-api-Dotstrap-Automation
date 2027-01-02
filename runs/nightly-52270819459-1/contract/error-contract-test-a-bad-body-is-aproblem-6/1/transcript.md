# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-c8aedd9d-e924-4090-8ff3-0e04a7c92557` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-4b9d284b-76f2-4629-8ce1-c2f3e8807534` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-0ebaf233-4a71-4f0e-b58d-da2864ae7624` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-1b343944-9906-424c-9f14-b2e123843790` |
| 5 | `PATCH /v1/accounts/me` | 400 | 30 | `qa-83b7a5e0-7571-4b09-b523-a6ebc16acb5c` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-969e26a0-3c8c-4685-a029-c0f62978ef50` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1a28401f-e44f-4d5b-8425-abc2f2971730` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-be55e89c-97d2-42bc-ac6f-f53e2e5d9838` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-6dab5cea-dd27-4f8d-90fc-a84f3611fab0` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-206b2f35-5751-4caf-b8a2-3b2d2ce1f112` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c8aedd9d-e924-4090-8ff3-0e04a7c92557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8aedd9d-e924-4090-8ff3-0e04a7c92557
Content-Type: application/json

--- request body ---
{"handle":"qa-68e9cf1a9948","displayName":"QA 68e9cf1a9948","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8aedd9d-e924-4090-8ff3-0e04a7c92557
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 9
Location: /v1/accounts/qa-68e9cf1a9948
X-Served-Region: eu
Content-Length: 181

{"id":"acc_239ec4ed-04b5-4c5f-8fbc-60662f2aea0b","handle":"qa-68e9cf1a9948","displayName":"QA 68e9cf1a9948","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.754242498Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4b9d284b-76f2-4629-8ce1-c2f3e8807534

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b9d284b-76f2-4629-8ce1-c2f3e8807534
Content-Type: application/json

--- request body ---
{"handle":"qa-673318a35156","displayName":"QA 673318a35156","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b9d284b-76f2-4629-8ce1-c2f3e8807534
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 9
Location: /v1/accounts/qa-673318a35156
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c0107c90-6be2-4293-b9e8-eab1fbed061c","handle":"qa-673318a35156","displayName":"QA 673318a35156","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.820400835Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0ebaf233-4a71-4f0e-b58d-da2864ae7624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ebaf233-4a71-4f0e-b58d-da2864ae7624
Content-Type: application/json

--- request body ---
{"handle":"qa-68e9cf1a9948","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ebaf233-4a71-4f0e-b58d-da2864ae7624
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_239ec4ed-04b5-4c5f-8fbc-60662f2aea0b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1b343944-9906-424c-9f14-b2e123843790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b343944-9906-424c-9f14-b2e123843790
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-673318a35156","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b343944-9906-424c-9f14-b2e123843790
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
Location: /v1/conversations/cnv_497f9a15-6351-43b6-80fa-c43a690329dc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_497f9a15-6351-43b6-80fa-c43a690329dc","subject":"Error contract","status":"open","region":"eu","participants":["qa-68e9cf1a9948","qa-673318a35156"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:24.903255097Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-83b7a5e0-7571-4b09-b523-a6ebc16acb5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83b7a5e0-7571-4b09-b523-a6ebc16acb5c
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83b7a5e0-7571-4b09-b523-a6ebc16acb5c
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-83b7a5e0-7571-4b09-b523-a6ebc16acb5c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-969e26a0-3c8c-4685-a029-c0f62978ef50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-969e26a0-3c8c-4685-a029-c0f62978ef50
Content-Type: application/json

--- request body ---
{"handle":"qa-673318a35156","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-969e26a0-3c8c-4685-a029-c0f62978ef50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c0107c90-6be2-4293-b9e8-eab1fbed061c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a28401f-e44f-4d5b-8425-abc2f2971730

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a28401f-e44f-4d5b-8425-abc2f2971730
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a28401f-e44f-4d5b-8425-abc2f2971730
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
correlation: qa-be55e89c-97d2-42bc-ac6f-f53e2e5d9838

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be55e89c-97d2-42bc-ac6f-f53e2e5d9838
Content-Type: application/json

--- request body ---
{"handle":"qa-673318a35156","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be55e89c-97d2-42bc-ac6f-f53e2e5d9838
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be55e89c-97d2-42bc-ac6f-f53e2e5d9838"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6dab5cea-dd27-4f8d-90fc-a84f3611fab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dab5cea-dd27-4f8d-90fc-a84f3611fab0
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6dab5cea-dd27-4f8d-90fc-a84f3611fab0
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
correlation: qa-206b2f35-5751-4caf-b8a2-3b2d2ce1f112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-206b2f35-5751-4caf-b8a2-3b2d2ce1f112
Content-Type: application/json

--- request body ---
{"handle":"qa-68e9cf1a9948","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-206b2f35-5751-4caf-b8a2-3b2d2ce1f112
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-206b2f35-5751-4caf-b8a2-3b2d2ce1f112"}
```
