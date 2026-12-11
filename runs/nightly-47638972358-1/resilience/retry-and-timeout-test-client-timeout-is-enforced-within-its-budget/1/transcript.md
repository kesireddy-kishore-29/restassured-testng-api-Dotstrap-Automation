# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-e3c3a6bd-af73-4bdf-b43e-c0548cd02487` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-15bcad08-3acc-4ecf-8858-636184146ea4` |
| 3 | `GET /v1/accounts/me` | error | 814 | `qa-4e2ee141-4c53-4f35-bc27-ee66bf3615fb` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-4023b34f-92de-4221-b1a5-3d5e9b1b3213` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-2b636aa0-968b-4f9e-bb2d-0065cce2203f` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-0b8272e9-562e-498c-8d62-36a862789797` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e3c3a6bd-af73-4bdf-b43e-c0548cd02487

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3c3a6bd-af73-4bdf-b43e-c0548cd02487
Content-Type: application/json

--- request body ---
{"handle":"qa-cb12a8a70a4e","displayName":"QA cb12a8a70a4e","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3c3a6bd-af73-4bdf-b43e-c0548cd02487
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-cb12a8a70a4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_154da566-bb58-49c3-a931-5733fe14b4f1","handle":"qa-cb12a8a70a4e","displayName":"QA cb12a8a70a4e","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.651894485Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-15bcad08-3acc-4ecf-8858-636184146ea4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15bcad08-3acc-4ecf-8858-636184146ea4
Content-Type: application/json

--- request body ---
{"handle":"qa-cb12a8a70a4e","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-15bcad08-3acc-4ecf-8858-636184146ea4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_154da566-bb58-49c3-a931-5733fe14b4f1"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-4e2ee141-4c53-4f35-bc27-ee66bf3615fb

--- request headers ---
Accept: application/json
X-Fault-Key: 2ce19aa9-e8b1-4034-b130-e3c1fd84f2c6
X-Fault: latency=4000
X-Correlation-Id: qa-4e2ee141-4c53-4f35-bc27-ee66bf3615fb
Content-Type: application/json

--- response: none in 814 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-4023b34f-92de-4221-b1a5-3d5e9b1b3213

--- request headers ---
Accept: application/json
X-Fault-Key: 2ce19aa9-e8b1-4034-b130-e3c1fd84f2c6
X-Fault: latency=4000
X-Correlation-Id: qa-4023b34f-92de-4221-b1a5-3d5e9b1b3213
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b636aa0-968b-4f9e-bb2d-0065cce2203f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b636aa0-968b-4f9e-bb2d-0065cce2203f
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b636aa0-968b-4f9e-bb2d-0065cce2203f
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0b8272e9-562e-498c-8d62-36a862789797

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b8272e9-562e-498c-8d62-36a862789797
Content-Type: application/json

--- request body ---
{"handle":"qa-cb12a8a70a4e","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b8272e9-562e-498c-8d62-36a862789797
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0b8272e9-562e-498c-8d62-36a862789797"}
```
