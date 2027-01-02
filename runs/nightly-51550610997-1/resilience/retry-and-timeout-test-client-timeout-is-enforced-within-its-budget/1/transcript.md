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
| 1 | `POST /v1/accounts` | 201 | 372 | `qa-29d4dc52-e598-49c0-8971-032908582ae4` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-6946d248-3ccf-4655-b9cb-c7c59f86c9b7` |
| 3 | `GET /v1/accounts/me` | error | 824 | `qa-df83ea09-8a66-4c92-bb7b-e07e660dc133` |
| 4 | `GET /v1/accounts/me` | error | 808 | `qa-d0ae25a6-f3ea-4587-91ac-f2075a7e3a13` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b94eeca3-7cd7-4e60-aadb-af293ec6392e` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-4d48d215-5236-4d74-84dc-3d32e9415994` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-29d4dc52-e598-49c0-8971-032908582ae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29d4dc52-e598-49c0-8971-032908582ae4
Content-Type: application/json

--- request body ---
{"handle":"qa-a87b142d1385","displayName":"QA a87b142d1385","password":"****","region":"eu"}

--- response: 201 in 372 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-29d4dc52-e598-49c0-8971-032908582ae4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-a87b142d1385
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f7dca037-429d-49c8-9d0c-ef84aef64767","handle":"qa-a87b142d1385","displayName":"QA a87b142d1385","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.989993636Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6946d248-3ccf-4655-b9cb-c7c59f86c9b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6946d248-3ccf-4655-b9cb-c7c59f86c9b7
Content-Type: application/json

--- request body ---
{"handle":"qa-a87b142d1385","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6946d248-3ccf-4655-b9cb-c7c59f86c9b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7dca037-429d-49c8-9d0c-ef84aef64767"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-df83ea09-8a66-4c92-bb7b-e07e660dc133

--- request headers ---
Accept: application/json
X-Fault-Key: 699ab21b-a727-46f4-88eb-352a445424a1
X-Fault: latency=4000
X-Correlation-Id: qa-df83ea09-8a66-4c92-bb7b-e07e660dc133
Content-Type: application/json

--- response: none in 824 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-d0ae25a6-f3ea-4587-91ac-f2075a7e3a13

--- request headers ---
Accept: application/json
X-Fault-Key: 699ab21b-a727-46f4-88eb-352a445424a1
X-Fault: latency=4000
X-Correlation-Id: qa-d0ae25a6-f3ea-4587-91ac-f2075a7e3a13
Content-Type: application/json

--- response: none in 808 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b94eeca3-7cd7-4e60-aadb-af293ec6392e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b94eeca3-7cd7-4e60-aadb-af293ec6392e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b94eeca3-7cd7-4e60-aadb-af293ec6392e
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
correlation: qa-4d48d215-5236-4d74-84dc-3d32e9415994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d48d215-5236-4d74-84dc-3d32e9415994
Content-Type: application/json

--- request body ---
{"handle":"qa-a87b142d1385","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d48d215-5236-4d74-84dc-3d32e9415994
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d48d215-5236-4d74-84dc-3d32e9415994"}
```
