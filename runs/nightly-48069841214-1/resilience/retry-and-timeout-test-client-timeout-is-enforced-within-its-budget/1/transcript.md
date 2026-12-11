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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-04585f1d-cc98-49f0-8a0a-836b26d1e193` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-1c13d37a-917d-4d39-89c2-458a6bce02ec` |
| 3 | `GET /v1/accounts/me` | error | 823 | `qa-bc73059e-b17d-41b2-be62-e53808530c80` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-27e0114b-6677-4eba-835b-36a3c8d173bd` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-d7e18dee-02ef-4c60-8469-1f5b6d797d68` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-26b25895-d122-4861-a3dc-d60a2694a3dc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-04585f1d-cc98-49f0-8a0a-836b26d1e193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04585f1d-cc98-49f0-8a0a-836b26d1e193
Content-Type: application/json

--- request body ---
{"handle":"qa-9b33ab848822","displayName":"QA 9b33ab848822","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-04585f1d-cc98-49f0-8a0a-836b26d1e193
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-9b33ab848822
X-Served-Region: eu
Content-Length: 181

{"id":"acc_307391bd-51e7-4e5b-bc30-e1811f443c98","handle":"qa-9b33ab848822","displayName":"QA 9b33ab848822","region":"eu","role":"user","createdAt":"2026-12-08T13:25:18.643116171Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1c13d37a-917d-4d39-89c2-458a6bce02ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c13d37a-917d-4d39-89c2-458a6bce02ec
Content-Type: application/json

--- request body ---
{"handle":"qa-9b33ab848822","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c13d37a-917d-4d39-89c2-458a6bce02ec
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_307391bd-51e7-4e5b-bc30-e1811f443c98"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc73059e-b17d-41b2-be62-e53808530c80

--- request headers ---
Accept: application/json
X-Fault-Key: 3ad11d6a-017e-4ae3-a4f6-b5212e88471a
X-Fault: latency=4000
X-Correlation-Id: qa-bc73059e-b17d-41b2-be62-e53808530c80
Content-Type: application/json

--- response: none in 823 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-27e0114b-6677-4eba-835b-36a3c8d173bd

--- request headers ---
Accept: application/json
X-Fault-Key: 3ad11d6a-017e-4ae3-a4f6-b5212e88471a
X-Fault: latency=4000
X-Correlation-Id: qa-27e0114b-6677-4eba-835b-36a3c8d173bd
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7e18dee-02ef-4c60-8469-1f5b6d797d68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7e18dee-02ef-4c60-8469-1f5b6d797d68
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7e18dee-02ef-4c60-8469-1f5b6d797d68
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
correlation: qa-26b25895-d122-4861-a3dc-d60a2694a3dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b25895-d122-4861-a3dc-d60a2694a3dc
Content-Type: application/json

--- request body ---
{"handle":"qa-9b33ab848822","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26b25895-d122-4861-a3dc-d60a2694a3dc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-26b25895-d122-4861-a3dc-d60a2694a3dc"}
```
