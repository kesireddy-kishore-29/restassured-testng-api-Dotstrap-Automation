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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-1d4f7421-7a6c-458a-ac2f-371819520e66` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-b54fe8b1-1b5b-4961-94aa-4e1ec3e40dce` |
| 3 | `POST /v1/auth/token` | 200 | 64 | `qa-fa7640b6-0c31-483a-a4be-bccb745e4633` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-5cde5c8a-67ab-431f-a9a4-8383b7aa8b40` |
| 5 | `POST /v1/auth/token` | 400 | 32 | `qa-137e3996-4dfc-4453-95b0-56c195b8951b` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-a5b146e6-cbb9-4568-a70a-f43f7f77e0f7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-8bc2d5a0-9816-4242-8f5d-c491d53b3bfb` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-e666d4e8-b825-4394-a30f-ecca15277b33` |
| 9 | `DELETE /v1/accounts/me` | 204 | 55 | `qa-578fe57b-b780-4274-befc-080db336bac6` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-9c8fb454-a3a3-441d-abac-868dbf5b328e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d4f7421-7a6c-458a-ac2f-371819520e66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d4f7421-7a6c-458a-ac2f-371819520e66
Content-Type: application/json

--- request body ---
{"handle":"qa-4270a4ebf033","displayName":"QA 4270a4ebf033","password":"****","region":"eu"}

--- response: 201 in 484 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d4f7421-7a6c-458a-ac2f-371819520e66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-4270a4ebf033
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5eaf41cb-a0c0-4af9-a909-91fc55d4a9fc","handle":"qa-4270a4ebf033","displayName":"QA 4270a4ebf033","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.020822116Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b54fe8b1-1b5b-4961-94aa-4e1ec3e40dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b54fe8b1-1b5b-4961-94aa-4e1ec3e40dce
Content-Type: application/json

--- request body ---
{"handle":"qa-613f42153995","displayName":"QA 613f42153995","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-b54fe8b1-1b5b-4961-94aa-4e1ec3e40dce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-613f42153995
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40c5a219-2124-488c-8e11-c4e200da2553","handle":"qa-613f42153995","displayName":"QA 613f42153995","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.321921671Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa7640b6-0c31-483a-a4be-bccb745e4633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa7640b6-0c31-483a-a4be-bccb745e4633
Content-Type: application/json

--- request body ---
{"handle":"qa-4270a4ebf033","password":"****"}

--- response: 200 in 64 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa7640b6-0c31-483a-a4be-bccb745e4633
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5eaf41cb-a0c0-4af9-a909-91fc55d4a9fc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5cde5c8a-67ab-431f-a9a4-8383b7aa8b40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cde5c8a-67ab-431f-a9a4-8383b7aa8b40
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-613f42153995","subject":"Error contract","message":"Hi"}

--- response: 201 in 63 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cde5c8a-67ab-431f-a9a4-8383b7aa8b40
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
Location: /v1/conversations/cnv_a7a19b1e-7272-40ec-aec7-62a47e8936a7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a7a19b1e-7272-40ec-aec7-62a47e8936a7","subject":"Error contract","status":"open","region":"eu","participants":["qa-4270a4ebf033","qa-613f42153995"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.547621193Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-137e3996-4dfc-4453-95b0-56c195b8951b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-137e3996-4dfc-4453-95b0-56c195b8951b
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-137e3996-4dfc-4453-95b0-56c195b8951b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-137e3996-4dfc-4453-95b0-56c195b8951b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a5b146e6-cbb9-4568-a70a-f43f7f77e0f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5b146e6-cbb9-4568-a70a-f43f7f77e0f7
Content-Type: application/json

--- request body ---
{"handle":"qa-613f42153995","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5b146e6-cbb9-4568-a70a-f43f7f77e0f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40c5a219-2124-488c-8e11-c4e200da2553"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8bc2d5a0-9816-4242-8f5d-c491d53b3bfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bc2d5a0-9816-4242-8f5d-c491d53b3bfb
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8bc2d5a0-9816-4242-8f5d-c491d53b3bfb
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
correlation: qa-e666d4e8-b825-4394-a30f-ecca15277b33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e666d4e8-b825-4394-a30f-ecca15277b33
Content-Type: application/json

--- request body ---
{"handle":"qa-613f42153995","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e666d4e8-b825-4394-a30f-ecca15277b33
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e666d4e8-b825-4394-a30f-ecca15277b33"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-578fe57b-b780-4274-befc-080db336bac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-578fe57b-b780-4274-befc-080db336bac6
Content-Type: application/json

--- response: 204 in 55 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-578fe57b-b780-4274-befc-080db336bac6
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
correlation: qa-9c8fb454-a3a3-441d-abac-868dbf5b328e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c8fb454-a3a3-441d-abac-868dbf5b328e
Content-Type: application/json

--- request body ---
{"handle":"qa-4270a4ebf033","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c8fb454-a3a3-441d-abac-868dbf5b328e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c8fb454-a3a3-441d-abac-868dbf5b328e"}
```
