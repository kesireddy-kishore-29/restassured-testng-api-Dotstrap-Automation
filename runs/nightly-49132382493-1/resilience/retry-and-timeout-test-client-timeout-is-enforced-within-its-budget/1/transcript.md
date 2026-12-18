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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-32707c61-7f6a-4eab-847f-1415b2bac04b` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-6e78dbfd-6a52-4ca0-993c-c928e7ad8627` |
| 3 | `GET /v1/accounts/me` | error | 813 | `qa-5691ff88-f2b9-4689-9144-97c33cac91d1` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-7c0da3b1-8bea-4639-b41c-5181b6871024` |
| 5 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-06429b88-18c8-476b-bad5-c536f80fd663` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-91f081f1-cdf0-4927-9f78-3581856ed8c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-32707c61-7f6a-4eab-847f-1415b2bac04b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32707c61-7f6a-4eab-847f-1415b2bac04b
Content-Type: application/json

--- request body ---
{"handle":"qa-49e4cd13ef50","displayName":"QA 49e4cd13ef50","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-32707c61-7f6a-4eab-847f-1415b2bac04b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-49e4cd13ef50
X-Served-Region: eu
Content-Length: 181

{"id":"acc_89a9bde9-778e-4299-a283-fc763522fb9f","handle":"qa-49e4cd13ef50","displayName":"QA 49e4cd13ef50","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.946086199Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6e78dbfd-6a52-4ca0-993c-c928e7ad8627

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e78dbfd-6a52-4ca0-993c-c928e7ad8627
Content-Type: application/json

--- request body ---
{"handle":"qa-49e4cd13ef50","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e78dbfd-6a52-4ca0-993c-c928e7ad8627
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_89a9bde9-778e-4299-a283-fc763522fb9f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-5691ff88-f2b9-4689-9144-97c33cac91d1

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: e9c06fb4-aa86-452e-aadb-b8af103840c1
X-Correlation-Id: qa-5691ff88-f2b9-4689-9144-97c33cac91d1
Content-Type: application/json

--- response: none in 813 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c0da3b1-8bea-4639-b41c-5181b6871024

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: e9c06fb4-aa86-452e-aadb-b8af103840c1
X-Correlation-Id: qa-7c0da3b1-8bea-4639-b41c-5181b6871024
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-06429b88-18c8-476b-bad5-c536f80fd663

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06429b88-18c8-476b-bad5-c536f80fd663
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-06429b88-18c8-476b-bad5-c536f80fd663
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
correlation: qa-91f081f1-cdf0-4927-9f78-3581856ed8c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91f081f1-cdf0-4927-9f78-3581856ed8c0
Content-Type: application/json

--- request body ---
{"handle":"qa-49e4cd13ef50","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91f081f1-cdf0-4927-9f78-3581856ed8c0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91f081f1-cdf0-4927-9f78-3581856ed8c0"}
```
