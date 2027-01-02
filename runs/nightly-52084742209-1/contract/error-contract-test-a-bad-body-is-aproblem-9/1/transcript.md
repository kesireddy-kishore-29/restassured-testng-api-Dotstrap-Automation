# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-5752627d-2844-44a7-9508-3c2c66f6deae` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-bf22496e-c8c2-4d58-beaa-d8b7522b18c3` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-beff85ea-0828-494b-a196-acccf50089df` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-d43a01d5-0c3d-4d63-92fa-fcaf6323f664` |
| 5 | `POST /v1/conversations` | 400 | 26 | `qa-3a1620df-2724-440c-8333-ee9c0b453391` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-7f27c19c-7b58-488d-859d-77e3cc00d2d4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-8785c4a8-cdf2-4aca-bb27-e5f322ef6164` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-69ab3795-59f3-4cd2-8893-608d13889b8b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9fccb4a7-980b-448a-8c79-b3c308cf92dd` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-005692bf-f6d3-4f67-a838-0f384e5a2916` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5752627d-2844-44a7-9508-3c2c66f6deae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5752627d-2844-44a7-9508-3c2c66f6deae
Content-Type: application/json

--- request body ---
{"handle":"qa-dc5bf911d8e0","displayName":"QA dc5bf911d8e0","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-5752627d-2844-44a7-9508-3c2c66f6deae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 9
Location: /v1/accounts/qa-dc5bf911d8e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3447c71-f6f1-4aa1-bf24-7434ee17a196","handle":"qa-dc5bf911d8e0","displayName":"QA dc5bf911d8e0","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.939364721Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bf22496e-c8c2-4d58-beaa-d8b7522b18c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf22496e-c8c2-4d58-beaa-d8b7522b18c3
Content-Type: application/json

--- request body ---
{"handle":"qa-ab69a1070d60","displayName":"QA ab69a1070d60","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf22496e-c8c2-4d58-beaa-d8b7522b18c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Location: /v1/accounts/qa-ab69a1070d60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ce0e2a4-13f5-4486-8357-8a507524aad4","handle":"qa-ab69a1070d60","displayName":"QA ab69a1070d60","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.987414019Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-beff85ea-0828-494b-a196-acccf50089df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beff85ea-0828-494b-a196-acccf50089df
Content-Type: application/json

--- request body ---
{"handle":"qa-dc5bf911d8e0","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-beff85ea-0828-494b-a196-acccf50089df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3447c71-f6f1-4aa1-bf24-7434ee17a196"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d43a01d5-0c3d-4d63-92fa-fcaf6323f664

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d43a01d5-0c3d-4d63-92fa-fcaf6323f664
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ab69a1070d60","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d43a01d5-0c3d-4d63-92fa-fcaf6323f664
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
Location: /v1/conversations/cnv_442c821d-0e64-4062-ba63-bb1a75f02fe3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_442c821d-0e64-4062-ba63-bb1a75f02fe3","subject":"Error contract","status":"open","region":"eu","participants":["qa-dc5bf911d8e0","qa-ab69a1070d60"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.023933652Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3a1620df-2724-440c-8333-ee9c0b453391

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a1620df-2724-440c-8333-ee9c0b453391
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a1620df-2724-440c-8333-ee9c0b453391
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-3a1620df-2724-440c-8333-ee9c0b453391"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7f27c19c-7b58-488d-859d-77e3cc00d2d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f27c19c-7b58-488d-859d-77e3cc00d2d4
Content-Type: application/json

--- request body ---
{"handle":"qa-ab69a1070d60","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f27c19c-7b58-488d-859d-77e3cc00d2d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ce0e2a4-13f5-4486-8357-8a507524aad4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8785c4a8-cdf2-4aca-bb27-e5f322ef6164

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8785c4a8-cdf2-4aca-bb27-e5f322ef6164
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8785c4a8-cdf2-4aca-bb27-e5f322ef6164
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
correlation: qa-69ab3795-59f3-4cd2-8893-608d13889b8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69ab3795-59f3-4cd2-8893-608d13889b8b
Content-Type: application/json

--- request body ---
{"handle":"qa-ab69a1070d60","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69ab3795-59f3-4cd2-8893-608d13889b8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69ab3795-59f3-4cd2-8893-608d13889b8b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9fccb4a7-980b-448a-8c79-b3c308cf92dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fccb4a7-980b-448a-8c79-b3c308cf92dd
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9fccb4a7-980b-448a-8c79-b3c308cf92dd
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
correlation: qa-005692bf-f6d3-4f67-a838-0f384e5a2916

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-005692bf-f6d3-4f67-a838-0f384e5a2916
Content-Type: application/json

--- request body ---
{"handle":"qa-dc5bf911d8e0","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-005692bf-f6d3-4f67-a838-0f384e5a2916
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-005692bf-f6d3-4f67-a838-0f384e5a2916"}
```
