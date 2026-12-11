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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-f96533c0-0b21-41a5-9166-b13ad6315f30` |
| 2 | `POST /v1/accounts` | 409 | 19 | `qa-61d76d44-5245-499c-a61c-08efb6955883` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-04681b24-e84e-4a26-830f-68fd29c82152` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f7fc89b3-e835-4fb1-becc-b7ba02ee5b11` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-02d3f473-7719-493f-87fa-6f80d080c051` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f96533c0-0b21-41a5-9166-b13ad6315f30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f96533c0-0b21-41a5-9166-b13ad6315f30
Content-Type: application/json

--- request body ---
{"handle":"qa-7acd6d2191b0","displayName":"QA 7acd6d2191b0","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f96533c0-0b21-41a5-9166-b13ad6315f30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-7acd6d2191b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_acf7e8af-f4c7-4566-b01e-bf5af62cb6d5","handle":"qa-7acd6d2191b0","displayName":"QA 7acd6d2191b0","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.084855376Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-61d76d44-5245-499c-a61c-08efb6955883

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61d76d44-5245-499c-a61c-08efb6955883
Content-Type: application/json

--- request body ---
{"handle":"qa-7acd6d2191b0","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61d76d44-5245-499c-a61c-08efb6955883
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-7acd6d2191b0' is in use.","instance":"/v1/accounts","correlationId":"qa-61d76d44-5245-499c-a61c-08efb6955883"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-04681b24-e84e-4a26-830f-68fd29c82152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04681b24-e84e-4a26-830f-68fd29c82152
Content-Type: application/json

--- request body ---
{"handle":"qa-7acd6d2191b0","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-04681b24-e84e-4a26-830f-68fd29c82152
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_acf7e8af-f4c7-4566-b01e-bf5af62cb6d5"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7fc89b3-e835-4fb1-becc-b7ba02ee5b11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7fc89b3-e835-4fb1-becc-b7ba02ee5b11
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7fc89b3-e835-4fb1-becc-b7ba02ee5b11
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
correlation: qa-02d3f473-7719-493f-87fa-6f80d080c051

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02d3f473-7719-493f-87fa-6f80d080c051
Content-Type: application/json

--- request body ---
{"handle":"qa-7acd6d2191b0","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02d3f473-7719-493f-87fa-6f80d080c051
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02d3f473-7719-493f-87fa-6f80d080c051"}
```
