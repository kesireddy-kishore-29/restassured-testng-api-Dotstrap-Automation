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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-7b9945ef-20ef-4bd2-bfd3-e81cc353b4e8` |
| 2 | `POST /v1/accounts` | 409 | 22 | `qa-9f468b5f-5d63-4545-8201-70af44b25aa2` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-ab7a5186-3585-4909-bbc6-423a5e587a46` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a554bdec-f245-49dd-853e-01db37847411` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-27af7e8b-441d-49bb-9d58-e67b2ff4c3a0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7b9945ef-20ef-4bd2-bfd3-e81cc353b4e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b9945ef-20ef-4bd2-bfd3-e81cc353b4e8
Content-Type: application/json

--- request body ---
{"handle":"qa-724ba75a21d6","displayName":"QA 724ba75a21d6","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b9945ef-20ef-4bd2-bfd3-e81cc353b4e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Location: /v1/accounts/qa-724ba75a21d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b273a5ae-918d-4667-8a4e-48b24a0eee3d","handle":"qa-724ba75a21d6","displayName":"QA 724ba75a21d6","region":"eu","role":"user","createdAt":"2026-12-03T00:40:53.078029099Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9f468b5f-5d63-4545-8201-70af44b25aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f468b5f-5d63-4545-8201-70af44b25aa2
Content-Type: application/json

--- request body ---
{"handle":"qa-724ba75a21d6","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f468b5f-5d63-4545-8201-70af44b25aa2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-724ba75a21d6' is in use.","instance":"/v1/accounts","correlationId":"qa-9f468b5f-5d63-4545-8201-70af44b25aa2"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ab7a5186-3585-4909-bbc6-423a5e587a46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab7a5186-3585-4909-bbc6-423a5e587a46
Content-Type: application/json

--- request body ---
{"handle":"qa-724ba75a21d6","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab7a5186-3585-4909-bbc6-423a5e587a46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b273a5ae-918d-4667-8a4e-48b24a0eee3d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a554bdec-f245-49dd-853e-01db37847411

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a554bdec-f245-49dd-853e-01db37847411
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a554bdec-f245-49dd-853e-01db37847411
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
correlation: qa-27af7e8b-441d-49bb-9d58-e67b2ff4c3a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27af7e8b-441d-49bb-9d58-e67b2ff4c3a0
Content-Type: application/json

--- request body ---
{"handle":"qa-724ba75a21d6","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27af7e8b-441d-49bb-9d58-e67b2ff4c3a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-27af7e8b-441d-49bb-9d58-e67b2ff4c3a0"}
```
