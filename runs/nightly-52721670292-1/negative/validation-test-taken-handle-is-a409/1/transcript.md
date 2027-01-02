# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-72a0d704-20de-4c87-8f24-0017e6014c7c` |
| 2 | `POST /v1/accounts` | 409 | 10 | `qa-4910b1cd-d480-411a-a07f-4937c7e1243d` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-c63cbf59-2efe-4ed7-beb7-1a5845c7f8c8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5bc3b44c-3d3f-4ecd-8fb4-790c1a5227d3` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-2937b599-1812-4f7e-9a3d-f9c813a7840c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-72a0d704-20de-4c87-8f24-0017e6014c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72a0d704-20de-4c87-8f24-0017e6014c7c
Content-Type: application/json

--- request body ---
{"handle":"qa-c83cde881246","displayName":"QA c83cde881246","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-72a0d704-20de-4c87-8f24-0017e6014c7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-c83cde881246
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01c243a3-e4f9-4070-bb49-e6ced300264e","handle":"qa-c83cde881246","displayName":"QA c83cde881246","region":"eu","role":"user","createdAt":"2026-12-30T09:31:24.859028685Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4910b1cd-d480-411a-a07f-4937c7e1243d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4910b1cd-d480-411a-a07f-4937c7e1243d
Content-Type: application/json

--- request body ---
{"handle":"qa-c83cde881246","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4910b1cd-d480-411a-a07f-4937c7e1243d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-c83cde881246' is in use.","instance":"/v1/accounts","correlationId":"qa-4910b1cd-d480-411a-a07f-4937c7e1243d"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c63cbf59-2efe-4ed7-beb7-1a5845c7f8c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c63cbf59-2efe-4ed7-beb7-1a5845c7f8c8
Content-Type: application/json

--- request body ---
{"handle":"qa-c83cde881246","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c63cbf59-2efe-4ed7-beb7-1a5845c7f8c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01c243a3-e4f9-4070-bb49-e6ced300264e"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5bc3b44c-3d3f-4ecd-8fb4-790c1a5227d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bc3b44c-3d3f-4ecd-8fb4-790c1a5227d3
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5bc3b44c-3d3f-4ecd-8fb4-790c1a5227d3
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2937b599-1812-4f7e-9a3d-f9c813a7840c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2937b599-1812-4f7e-9a3d-f9c813a7840c
Content-Type: application/json

--- request body ---
{"handle":"qa-c83cde881246","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2937b599-1812-4f7e-9a3d-f9c813a7840c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2937b599-1812-4f7e-9a3d-f9c813a7840c"}
```
