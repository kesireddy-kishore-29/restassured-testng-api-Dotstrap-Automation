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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-7fba7506-7826-4775-9c61-4dbbc35765a7` |
| 2 | `POST /v1/accounts` | 409 | 15 | `qa-af7208c6-d620-432c-bd96-e1c13e8d603d` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-a4e094a4-9809-4f8d-aa81-d784a9f61c48` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-80a15f6e-6edf-4140-a55c-348f61e57aff` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-95d22107-76a6-43ae-8cb9-74964cd3a335` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7fba7506-7826-4775-9c61-4dbbc35765a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fba7506-7826-4775-9c61-4dbbc35765a7
Content-Type: application/json

--- request body ---
{"handle":"qa-749feec7eb24","displayName":"QA 749feec7eb24","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fba7506-7826-4775-9c61-4dbbc35765a7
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
Location: /v1/accounts/qa-749feec7eb24
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2c7d7888-9eb6-4a3c-a5af-381494070912","handle":"qa-749feec7eb24","displayName":"QA 749feec7eb24","region":"eu","role":"user","createdAt":"2026-12-15T21:50:26.661071366Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-af7208c6-d620-432c-bd96-e1c13e8d603d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af7208c6-d620-432c-bd96-e1c13e8d603d
Content-Type: application/json

--- request body ---
{"handle":"qa-749feec7eb24","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af7208c6-d620-432c-bd96-e1c13e8d603d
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

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-749feec7eb24' is in use.","instance":"/v1/accounts","correlationId":"qa-af7208c6-d620-432c-bd96-e1c13e8d603d"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a4e094a4-9809-4f8d-aa81-d784a9f61c48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4e094a4-9809-4f8d-aa81-d784a9f61c48
Content-Type: application/json

--- request body ---
{"handle":"qa-749feec7eb24","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4e094a4-9809-4f8d-aa81-d784a9f61c48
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2c7d7888-9eb6-4a3c-a5af-381494070912"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80a15f6e-6edf-4140-a55c-348f61e57aff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80a15f6e-6edf-4140-a55c-348f61e57aff
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80a15f6e-6edf-4140-a55c-348f61e57aff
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
correlation: qa-95d22107-76a6-43ae-8cb9-74964cd3a335

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95d22107-76a6-43ae-8cb9-74964cd3a335
Content-Type: application/json

--- request body ---
{"handle":"qa-749feec7eb24","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95d22107-76a6-43ae-8cb9-74964cd3a335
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-95d22107-76a6-43ae-8cb9-74964cd3a335"}
```
