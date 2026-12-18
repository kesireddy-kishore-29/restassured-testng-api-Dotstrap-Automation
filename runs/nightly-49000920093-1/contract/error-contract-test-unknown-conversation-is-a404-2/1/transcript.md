# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-7310affa-55d2-44d5-a6b9-ebfea1901851` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-5ad7861c-326a-41e2-807c-63f8f5835ece` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 6 | `qa-95dddc6a-8b4d-4548-8d1a-6261dcf006c0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-24ebd418-baf1-4acd-96a3-6a7d3ea03f28` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-da02dc01-a705-42d3-b833-2515c16d0d4d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7310affa-55d2-44d5-a6b9-ebfea1901851

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7310affa-55d2-44d5-a6b9-ebfea1901851
Content-Type: application/json

--- request body ---
{"handle":"qa-7fa94b335a52","displayName":"QA 7fa94b335a52","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-7310affa-55d2-44d5-a6b9-ebfea1901851
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Location: /v1/accounts/qa-7fa94b335a52
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4b61b007-464b-4fc1-9bc3-6c2b71069ccf","handle":"qa-7fa94b335a52","displayName":"QA 7fa94b335a52","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.422240348Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5ad7861c-326a-41e2-807c-63f8f5835ece

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad7861c-326a-41e2-807c-63f8f5835ece
Content-Type: application/json

--- request body ---
{"handle":"qa-7fa94b335a52","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ad7861c-326a-41e2-807c-63f8f5835ece
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b61b007-464b-4fc1-9bc3-6c2b71069ccf"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-95dddc6a-8b4d-4548-8d1a-6261dcf006c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95dddc6a-8b4d-4548-8d1a-6261dcf006c0
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95dddc6a-8b4d-4548-8d1a-6261dcf006c0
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-95dddc6a-8b4d-4548-8d1a-6261dcf006c0"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24ebd418-baf1-4acd-96a3-6a7d3ea03f28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24ebd418-baf1-4acd-96a3-6a7d3ea03f28
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24ebd418-baf1-4acd-96a3-6a7d3ea03f28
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-da02dc01-a705-42d3-b833-2515c16d0d4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da02dc01-a705-42d3-b833-2515c16d0d4d
Content-Type: application/json

--- request body ---
{"handle":"qa-7fa94b335a52","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da02dc01-a705-42d3-b833-2515c16d0d4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-da02dc01-a705-42d3-b833-2515c16d0d4d"}
```
