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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-749efc4a-74ee-4c22-9b75-9a4f5ab3e234` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-ec24d24d-0471-4544-a01a-180e6fa93fe5` |
| 3 | `GET /v1/accounts/me` | error | 820 | `qa-de0b6bad-0fa1-4b42-8531-cbc7ad1436b7` |
| 4 | `GET /v1/accounts/me` | error | 806 | `qa-6564a385-ba46-40c8-b620-a43da04843ff` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-678220cd-1b6a-40cf-9d37-ae8aae234bb2` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-82f865ee-6576-4345-b4c0-27c09a76f71f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-749efc4a-74ee-4c22-9b75-9a4f5ab3e234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-749efc4a-74ee-4c22-9b75-9a4f5ab3e234
Content-Type: application/json

--- request body ---
{"handle":"qa-bb85326ddaa4","displayName":"QA bb85326ddaa4","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-749efc4a-74ee-4c22-9b75-9a4f5ab3e234
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-bb85326ddaa4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc875cdb-eece-42c5-a107-63edc6482b2d","handle":"qa-bb85326ddaa4","displayName":"QA bb85326ddaa4","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.917613419Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ec24d24d-0471-4544-a01a-180e6fa93fe5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec24d24d-0471-4544-a01a-180e6fa93fe5
Content-Type: application/json

--- request body ---
{"handle":"qa-bb85326ddaa4","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec24d24d-0471-4544-a01a-180e6fa93fe5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc875cdb-eece-42c5-a107-63edc6482b2d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-de0b6bad-0fa1-4b42-8531-cbc7ad1436b7

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: e440a0f9-a363-4bce-bc48-4f1a4f36f639
X-Correlation-Id: qa-de0b6bad-0fa1-4b42-8531-cbc7ad1436b7
Content-Type: application/json

--- response: none in 820 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6564a385-ba46-40c8-b620-a43da04843ff

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: e440a0f9-a363-4bce-bc48-4f1a4f36f639
X-Correlation-Id: qa-6564a385-ba46-40c8-b620-a43da04843ff
Content-Type: application/json

--- response: none in 806 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-678220cd-1b6a-40cf-9d37-ae8aae234bb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-678220cd-1b6a-40cf-9d37-ae8aae234bb2
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-678220cd-1b6a-40cf-9d37-ae8aae234bb2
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
correlation: qa-82f865ee-6576-4345-b4c0-27c09a76f71f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82f865ee-6576-4345-b4c0-27c09a76f71f
Content-Type: application/json

--- request body ---
{"handle":"qa-bb85326ddaa4","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82f865ee-6576-4345-b4c0-27c09a76f71f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82f865ee-6576-4345-b4c0-27c09a76f71f"}
```
