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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-aef5ab6c-2049-48ee-993c-2ce9ddafc5ab` |
| 2 | `POST /v1/accounts` | 409 | 11 | `qa-cf547703-5fd1-4fda-a006-2eafe9f90e20` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-3f2a2aaa-9a0c-4aae-ab31-e3c3c8da2fbd` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0d27b2ef-82b6-48a1-a151-11515d45ad54` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-660776ee-309d-4193-a69a-1fdbf13de6a2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aef5ab6c-2049-48ee-993c-2ce9ddafc5ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aef5ab6c-2049-48ee-993c-2ce9ddafc5ab
Content-Type: application/json

--- request body ---
{"handle":"qa-7dfa951d01f8","displayName":"QA 7dfa951d01f8","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-aef5ab6c-2049-48ee-993c-2ce9ddafc5ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-7dfa951d01f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81d7ebb8-02f3-4c50-ae4e-07bc8abb89e9","handle":"qa-7dfa951d01f8","displayName":"QA 7dfa951d01f8","region":"eu","role":"user","createdAt":"2026-12-26T08:47:59.925560092Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cf547703-5fd1-4fda-a006-2eafe9f90e20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf547703-5fd1-4fda-a006-2eafe9f90e20
Content-Type: application/json

--- request body ---
{"handle":"qa-7dfa951d01f8","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf547703-5fd1-4fda-a006-2eafe9f90e20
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
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-7dfa951d01f8' is in use.","instance":"/v1/accounts","correlationId":"qa-cf547703-5fd1-4fda-a006-2eafe9f90e20"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3f2a2aaa-9a0c-4aae-ab31-e3c3c8da2fbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f2a2aaa-9a0c-4aae-ab31-e3c3c8da2fbd
Content-Type: application/json

--- request body ---
{"handle":"qa-7dfa951d01f8","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f2a2aaa-9a0c-4aae-ab31-e3c3c8da2fbd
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81d7ebb8-02f3-4c50-ae4e-07bc8abb89e9"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d27b2ef-82b6-48a1-a151-11515d45ad54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d27b2ef-82b6-48a1-a151-11515d45ad54
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d27b2ef-82b6-48a1-a151-11515d45ad54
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
correlation: qa-660776ee-309d-4193-a69a-1fdbf13de6a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-660776ee-309d-4193-a69a-1fdbf13de6a2
Content-Type: application/json

--- request body ---
{"handle":"qa-7dfa951d01f8","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-660776ee-309d-4193-a69a-1fdbf13de6a2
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-660776ee-309d-4193-a69a-1fdbf13de6a2"}
```
