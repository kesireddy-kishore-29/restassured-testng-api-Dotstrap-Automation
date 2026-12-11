# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-8f2a1064-7dc8-4429-8dbb-99ea070929ef` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-3f863cc7-9b97-4548-9874-e899c0546790` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-efbefeba-bbe9-4ed3-ac42-be8734a762f6` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-29f7f38f-e961-4a3a-bffb-e6e23ab30c3f` |
| 5 | `GET /v1/conversations/{id}` | 503 | 16 | `qa-772b1bd6-21cc-4514-979f-7b26a2475d95` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-ba0ecdea-b05a-47e2-8bf0-ab42cead42d5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-e8fc7617-067e-4ed9-aed4-fcd09f37f2f9` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-64f55b8c-01ef-4758-ad5e-727770273766` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-89d5255c-6a08-4287-9506-cf371f489045` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-7bd0007d-7cbd-4a3b-a2c6-dc5469f3905f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8f2a1064-7dc8-4429-8dbb-99ea070929ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f2a1064-7dc8-4429-8dbb-99ea070929ef
Content-Type: application/json

--- request body ---
{"handle":"qa-98f43aaef99b","displayName":"QA 98f43aaef99b","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f2a1064-7dc8-4429-8dbb-99ea070929ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-98f43aaef99b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62f5ccb9-01b3-427b-a6ee-dfd5a862c0ba","handle":"qa-98f43aaef99b","displayName":"QA 98f43aaef99b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.619805493Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3f863cc7-9b97-4548-9874-e899c0546790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f863cc7-9b97-4548-9874-e899c0546790
Content-Type: application/json

--- request body ---
{"handle":"qa-cd290431cc46","displayName":"QA cd290431cc46","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f863cc7-9b97-4548-9874-e899c0546790
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Location: /v1/accounts/qa-cd290431cc46
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a57d05dc-4a2f-4542-9bc7-40a425ea9eb7","handle":"qa-cd290431cc46","displayName":"QA cd290431cc46","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.689111868Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-efbefeba-bbe9-4ed3-ac42-be8734a762f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efbefeba-bbe9-4ed3-ac42-be8734a762f6
Content-Type: application/json

--- request body ---
{"handle":"qa-98f43aaef99b","password":"****"}

--- response: 200 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-efbefeba-bbe9-4ed3-ac42-be8734a762f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62f5ccb9-01b3-427b-a6ee-dfd5a862c0ba"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-29f7f38f-e961-4a3a-bffb-e6e23ab30c3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29f7f38f-e961-4a3a-bffb-e6e23ab30c3f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd290431cc46","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-29f7f38f-e961-4a3a-bffb-e6e23ab30c3f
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
Location: /v1/conversations/cnv_661e2f32-fabd-4d0f-a580-e7806a98ee7c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_661e2f32-fabd-4d0f-a580-e7806a98ee7c","subject":"Error contract","status":"open","region":"eu","participants":["qa-98f43aaef99b","qa-cd290431cc46"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.765529006Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_661e2f32-fabd-4d0f-a580-e7806a98ee7c
correlation: qa-772b1bd6-21cc-4514-979f-7b26a2475d95

--- request headers ---
Accept: application/json
X-Fault-Key: a34ea9d2-b039-47ee-abd6-0918199bb2a2
X-Fault: unavailable-once
X-Correlation-Id: qa-772b1bd6-21cc-4514-979f-7b26a2475d95
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-772b1bd6-21cc-4514-979f-7b26a2475d95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_661e2f32-fabd-4d0f-a580-e7806a98ee7c","correlationId":"qa-772b1bd6-21cc-4514-979f-7b26a2475d95"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ba0ecdea-b05a-47e2-8bf0-ab42cead42d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba0ecdea-b05a-47e2-8bf0-ab42cead42d5
Content-Type: application/json

--- request body ---
{"handle":"qa-cd290431cc46","password":"****"}

--- response: 200 in 43 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba0ecdea-b05a-47e2-8bf0-ab42cead42d5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a57d05dc-4a2f-4542-9bc7-40a425ea9eb7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e8fc7617-067e-4ed9-aed4-fcd09f37f2f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8fc7617-067e-4ed9-aed4-fcd09f37f2f9
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e8fc7617-067e-4ed9-aed4-fcd09f37f2f9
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
correlation: qa-64f55b8c-01ef-4758-ad5e-727770273766

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64f55b8c-01ef-4758-ad5e-727770273766
Content-Type: application/json

--- request body ---
{"handle":"qa-cd290431cc46","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64f55b8c-01ef-4758-ad5e-727770273766
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64f55b8c-01ef-4758-ad5e-727770273766"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-89d5255c-6a08-4287-9506-cf371f489045

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89d5255c-6a08-4287-9506-cf371f489045
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-89d5255c-6a08-4287-9506-cf371f489045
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
correlation: qa-7bd0007d-7cbd-4a3b-a2c6-dc5469f3905f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bd0007d-7cbd-4a3b-a2c6-dc5469f3905f
Content-Type: application/json

--- request body ---
{"handle":"qa-98f43aaef99b","password":"****"}

--- response: 401 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7bd0007d-7cbd-4a3b-a2c6-dc5469f3905f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7bd0007d-7cbd-4a3b-a2c6-dc5469f3905f"}
```
