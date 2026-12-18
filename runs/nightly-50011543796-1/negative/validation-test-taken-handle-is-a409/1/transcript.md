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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-40bbeef1-cda6-42ae-96a8-d878b8252f9a` |
| 2 | `POST /v1/accounts` | 409 | 6 | `qa-0b1f8476-62e4-43ad-a7d8-fd01a8e4fd81` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-1cef5f2d-9bf9-423f-ac50-03d8d1b5ef23` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b0246c8f-9a41-4095-8eec-96c847a99226` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-a1345c4e-451b-4026-8fe5-4172f39e6044` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-40bbeef1-cda6-42ae-96a8-d878b8252f9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40bbeef1-cda6-42ae-96a8-d878b8252f9a
Content-Type: application/json

--- request body ---
{"handle":"qa-b5f8be8a3304","displayName":"QA b5f8be8a3304","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-40bbeef1-cda6-42ae-96a8-d878b8252f9a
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
Location: /v1/accounts/qa-b5f8be8a3304
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77e1ce18-074f-458e-baf4-46fe53e46646","handle":"qa-b5f8be8a3304","displayName":"QA b5f8be8a3304","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.319747555Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0b1f8476-62e4-43ad-a7d8-fd01a8e4fd81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b1f8476-62e4-43ad-a7d8-fd01a8e4fd81
Content-Type: application/json

--- request body ---
{"handle":"qa-b5f8be8a3304","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b1f8476-62e4-43ad-a7d8-fd01a8e4fd81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-b5f8be8a3304' is in use.","instance":"/v1/accounts","correlationId":"qa-0b1f8476-62e4-43ad-a7d8-fd01a8e4fd81"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1cef5f2d-9bf9-423f-ac50-03d8d1b5ef23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cef5f2d-9bf9-423f-ac50-03d8d1b5ef23
Content-Type: application/json

--- request body ---
{"handle":"qa-b5f8be8a3304","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cef5f2d-9bf9-423f-ac50-03d8d1b5ef23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77e1ce18-074f-458e-baf4-46fe53e46646"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0246c8f-9a41-4095-8eec-96c847a99226

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0246c8f-9a41-4095-8eec-96c847a99226
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0246c8f-9a41-4095-8eec-96c847a99226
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
correlation: qa-a1345c4e-451b-4026-8fe5-4172f39e6044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1345c4e-451b-4026-8fe5-4172f39e6044
Content-Type: application/json

--- request body ---
{"handle":"qa-b5f8be8a3304","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1345c4e-451b-4026-8fe5-4172f39e6044
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1345c4e-451b-4026-8fe5-4172f39e6044"}
```
