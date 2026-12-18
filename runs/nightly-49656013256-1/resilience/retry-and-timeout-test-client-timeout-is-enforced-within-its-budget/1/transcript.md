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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-0c81f1ca-2181-4da8-a72c-86b80f22a1f0` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-f40073f2-9350-4e02-b746-71a40d846419` |
| 3 | `GET /v1/accounts/me` | error | 814 | `qa-17f59241-4d69-4fbc-9ed3-91f270054b8a` |
| 4 | `GET /v1/accounts/me` | error | 806 | `qa-705945ea-8515-4555-891b-0879d5b81212` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-0d5aad8a-d6fe-4c9a-bf9f-f53b182ee4f5` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-be554c57-d27e-4694-ace5-b7b5e26b8669` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c81f1ca-2181-4da8-a72c-86b80f22a1f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c81f1ca-2181-4da8-a72c-86b80f22a1f0
Content-Type: application/json

--- request body ---
{"handle":"qa-d00d724f604a","displayName":"QA d00d724f604a","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c81f1ca-2181-4da8-a72c-86b80f22a1f0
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
Location: /v1/accounts/qa-d00d724f604a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8574b816-58a2-4440-8a0a-5ed26289a31e","handle":"qa-d00d724f604a","displayName":"QA d00d724f604a","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.971595398Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f40073f2-9350-4e02-b746-71a40d846419

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f40073f2-9350-4e02-b746-71a40d846419
Content-Type: application/json

--- request body ---
{"handle":"qa-d00d724f604a","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-f40073f2-9350-4e02-b746-71a40d846419
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8574b816-58a2-4440-8a0a-5ed26289a31e"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-17f59241-4d69-4fbc-9ed3-91f270054b8a

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: b9a37d83-cffd-4fbf-b2bb-fb20cbca88f7
X-Correlation-Id: qa-17f59241-4d69-4fbc-9ed3-91f270054b8a
Content-Type: application/json

--- response: none in 814 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-705945ea-8515-4555-891b-0879d5b81212

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: b9a37d83-cffd-4fbf-b2bb-fb20cbca88f7
X-Correlation-Id: qa-705945ea-8515-4555-891b-0879d5b81212
Content-Type: application/json

--- response: none in 806 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d5aad8a-d6fe-4c9a-bf9f-f53b182ee4f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d5aad8a-d6fe-4c9a-bf9f-f53b182ee4f5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d5aad8a-d6fe-4c9a-bf9f-f53b182ee4f5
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
correlation: qa-be554c57-d27e-4694-ace5-b7b5e26b8669

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be554c57-d27e-4694-ace5-b7b5e26b8669
Content-Type: application/json

--- request body ---
{"handle":"qa-d00d724f604a","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be554c57-d27e-4694-ace5-b7b5e26b8669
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be554c57-d27e-4694-ace5-b7b5e26b8669"}
```
