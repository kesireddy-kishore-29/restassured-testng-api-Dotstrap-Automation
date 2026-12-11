# Transcript: An unknown credit pack is a 422 on packId

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#unknownPackIsA422` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-2db55d11-371e-4afb-a01e-229f49f2dbc7` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-81ac7df3-b54e-4521-916a-3c3101fa3c57` |
| 3 | `POST /v1/credits/purchases` | 422 | 8 | `qa-58c46b2b-4565-4fea-adff-6b72f1d1231f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-12f2e2ac-c0fc-4c11-93c6-130ea9fe43b6` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-b3d4fe20-6aa5-4f05-837c-a7ab716963e9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2db55d11-371e-4afb-a01e-229f49f2dbc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2db55d11-371e-4afb-a01e-229f49f2dbc7
Content-Type: application/json

--- request body ---
{"handle":"qa-6d98e5c5b78e","displayName":"QA 6d98e5c5b78e","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-2db55d11-371e-4afb-a01e-229f49f2dbc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-6d98e5c5b78e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e52c5cb5-bf8f-48c7-ab05-1771833b70dc","handle":"qa-6d98e5c5b78e","displayName":"QA 6d98e5c5b78e","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.257516295Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-81ac7df3-b54e-4521-916a-3c3101fa3c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81ac7df3-b54e-4521-916a-3c3101fa3c57
Content-Type: application/json

--- request body ---
{"handle":"qa-6d98e5c5b78e","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-81ac7df3-b54e-4521-916a-3c3101fa3c57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e52c5cb5-bf8f-48c7-ab05-1771833b70dc"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-58c46b2b-4565-4fea-adff-6b72f1d1231f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ff7e8ff84f4648a28fbbc00014fec6c3
X-Correlation-Id: qa-58c46b2b-4565-4fea-adff-6b72f1d1231f
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58c46b2b-4565-4fea-adff-6b72f1d1231f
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-58c46b2b-4565-4fea-adff-6b72f1d1231f","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12f2e2ac-c0fc-4c11-93c6-130ea9fe43b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12f2e2ac-c0fc-4c11-93c6-130ea9fe43b6
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12f2e2ac-c0fc-4c11-93c6-130ea9fe43b6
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
correlation: qa-b3d4fe20-6aa5-4f05-837c-a7ab716963e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3d4fe20-6aa5-4f05-837c-a7ab716963e9
Content-Type: application/json

--- request body ---
{"handle":"qa-6d98e5c5b78e","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3d4fe20-6aa5-4f05-837c-a7ab716963e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3d4fe20-6aa5-4f05-837c-a7ab716963e9"}
```
