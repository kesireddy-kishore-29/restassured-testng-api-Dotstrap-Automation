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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-4ccdb183-628a-4521-9c50-b5368f88ec1d` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-9c93a659-333c-4464-b699-1f41817409d2` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-6ef3e9b1-c1e1-42bc-a28f-c23efc9ff7a2` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-199cefa9-efec-42ab-a314-f0129231d04a` |
| 5 | `POST /v1/conversations` | 400 | 12 | `qa-280f19af-60c1-464a-9e0a-c8974f9acfd2` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-40e9799d-3cd1-40d1-9d1a-d924748a266f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-a4a5a23d-c16a-4092-9e2c-8f6a996ef3a3` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-e625fe64-6df0-445f-a5a6-46f1629d75dc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-b128ad1b-0402-412a-accd-c73d642e338c` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-96761341-9c76-4662-80c4-6d151269fcfd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4ccdb183-628a-4521-9c50-b5368f88ec1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ccdb183-628a-4521-9c50-b5368f88ec1d
Content-Type: application/json

--- request body ---
{"handle":"qa-392774b2b0f3","displayName":"QA 392774b2b0f3","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ccdb183-628a-4521-9c50-b5368f88ec1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 8
Location: /v1/accounts/qa-392774b2b0f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2ade18ca-e682-410e-bb13-98275e7c4c3e","handle":"qa-392774b2b0f3","displayName":"QA 392774b2b0f3","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.506550732Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9c93a659-333c-4464-b699-1f41817409d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c93a659-333c-4464-b699-1f41817409d2
Content-Type: application/json

--- request body ---
{"handle":"qa-a977bf4c0e78","displayName":"QA a977bf4c0e78","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c93a659-333c-4464-b699-1f41817409d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Location: /v1/accounts/qa-a977bf4c0e78
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bddb0c60-21a7-46e5-9502-82ed853229d8","handle":"qa-a977bf4c0e78","displayName":"QA a977bf4c0e78","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.543836357Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ef3e9b1-c1e1-42bc-a28f-c23efc9ff7a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ef3e9b1-c1e1-42bc-a28f-c23efc9ff7a2
Content-Type: application/json

--- request body ---
{"handle":"qa-392774b2b0f3","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ef3e9b1-c1e1-42bc-a28f-c23efc9ff7a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2ade18ca-e682-410e-bb13-98275e7c4c3e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-199cefa9-efec-42ab-a314-f0129231d04a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-199cefa9-efec-42ab-a314-f0129231d04a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a977bf4c0e78","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-199cefa9-efec-42ab-a314-f0129231d04a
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
Location: /v1/conversations/cnv_c8332966-248b-4a48-930d-7e2d3d9d4014
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8332966-248b-4a48-930d-7e2d3d9d4014","subject":"Error contract","status":"open","region":"eu","participants":["qa-392774b2b0f3","qa-a977bf4c0e78"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.587360020Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-280f19af-60c1-464a-9e0a-c8974f9acfd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-280f19af-60c1-464a-9e0a-c8974f9acfd2
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-280f19af-60c1-464a-9e0a-c8974f9acfd2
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-280f19af-60c1-464a-9e0a-c8974f9acfd2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-40e9799d-3cd1-40d1-9d1a-d924748a266f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40e9799d-3cd1-40d1-9d1a-d924748a266f
Content-Type: application/json

--- request body ---
{"handle":"qa-a977bf4c0e78","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-40e9799d-3cd1-40d1-9d1a-d924748a266f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bddb0c60-21a7-46e5-9502-82ed853229d8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4a5a23d-c16a-4092-9e2c-8f6a996ef3a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4a5a23d-c16a-4092-9e2c-8f6a996ef3a3
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4a5a23d-c16a-4092-9e2c-8f6a996ef3a3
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
correlation: qa-e625fe64-6df0-445f-a5a6-46f1629d75dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e625fe64-6df0-445f-a5a6-46f1629d75dc
Content-Type: application/json

--- request body ---
{"handle":"qa-a977bf4c0e78","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e625fe64-6df0-445f-a5a6-46f1629d75dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e625fe64-6df0-445f-a5a6-46f1629d75dc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b128ad1b-0402-412a-accd-c73d642e338c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b128ad1b-0402-412a-accd-c73d642e338c
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b128ad1b-0402-412a-accd-c73d642e338c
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
correlation: qa-96761341-9c76-4662-80c4-6d151269fcfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96761341-9c76-4662-80c4-6d151269fcfd
Content-Type: application/json

--- request body ---
{"handle":"qa-392774b2b0f3","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96761341-9c76-4662-80c4-6d151269fcfd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-96761341-9c76-4662-80c4-6d151269fcfd"}
```
