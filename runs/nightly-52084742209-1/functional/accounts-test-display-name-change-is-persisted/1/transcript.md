# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 437 | `qa-d1d5f3af-ec50-4ffb-8efc-03bc8ea626d8` |
| 2 | `POST /v1/auth/token` | 200 | 66 | `qa-78e0794f-6bb1-48a0-a779-2e15dab89587` |
| 3 | `PATCH /v1/accounts/me` | 200 | 68 | `qa-41c70700-3a58-4cca-8322-b53e2344d69e` |
| 4 | `GET /v1/accounts/me` | 200 | 16 | `qa-7c01fb02-df09-460c-b01b-587a94086b59` |
| 5 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-290d89db-63f1-498f-ac39-80e39c898371` |
| 6 | `POST /v1/auth/token` | 401 | 33 | `qa-9f723af3-6a74-4af5-96d4-0c77ad3180d9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d1d5f3af-ec50-4ffb-8efc-03bc8ea626d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1d5f3af-ec50-4ffb-8efc-03bc8ea626d8
Content-Type: application/json

--- request body ---
{"handle":"qa-666ea3f3f252","displayName":"QA 666ea3f3f252","password":"****","region":"eu"}

--- response: 201 in 437 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1d5f3af-ec50-4ffb-8efc-03bc8ea626d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-666ea3f3f252
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4dabab5a-8a43-4dad-b66c-86f630db1145","handle":"qa-666ea3f3f252","displayName":"QA 666ea3f3f252","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.464343102Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-78e0794f-6bb1-48a0-a779-2e15dab89587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78e0794f-6bb1-48a0-a779-2e15dab89587
Content-Type: application/json

--- request body ---
{"handle":"qa-666ea3f3f252","password":"****"}

--- response: 200 in 66 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-78e0794f-6bb1-48a0-a779-2e15dab89587
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4dabab5a-8a43-4dad-b66c-86f630db1145"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-41c70700-3a58-4cca-8322-b53e2344d69e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41c70700-3a58-4cca-8322-b53e2344d69e
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 68 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-41c70700-3a58-4cca-8322-b53e2344d69e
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
Content-Length: 179

{"id":"acc_4dabab5a-8a43-4dad-b66c-86f630db1145","handle":"qa-666ea3f3f252","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.464343102Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c01fb02-df09-460c-b01b-587a94086b59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c01fb02-df09-460c-b01b-587a94086b59
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c01fb02-df09-460c-b01b-587a94086b59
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
Content-Length: 179

{"id":"acc_4dabab5a-8a43-4dad-b66c-86f630db1145","handle":"qa-666ea3f3f252","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.464343102Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-290d89db-63f1-498f-ac39-80e39c898371

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-290d89db-63f1-498f-ac39-80e39c898371
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-290d89db-63f1-498f-ac39-80e39c898371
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9f723af3-6a74-4af5-96d4-0c77ad3180d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f723af3-6a74-4af5-96d4-0c77ad3180d9
Content-Type: application/json

--- request body ---
{"handle":"qa-666ea3f3f252","password":"****"}

--- response: 401 in 33 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f723af3-6a74-4af5-96d4-0c77ad3180d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f723af3-6a74-4af5-96d4-0c77ad3180d9"}
```
