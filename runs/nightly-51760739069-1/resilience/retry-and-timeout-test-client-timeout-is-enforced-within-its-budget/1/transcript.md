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
| 1 | `POST /v1/accounts` | 201 | 371 | `qa-631d3552-a7b7-4b34-8eac-a4ea27997baa` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-da42958c-db34-42c9-b526-45906c729ff5` |
| 3 | `GET /v1/accounts/me` | error | 840 | `qa-d7b7f461-99c9-4f22-b27c-cf2f73c9d1bb` |
| 4 | `GET /v1/accounts/me` | error | 812 | `qa-50c8b0bc-08f6-41fe-9a96-ea39d884d9ce` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d8fa554b-9d6e-45c2-80a4-659e9f072e90` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-162d17a0-40ce-405d-908a-a43980f5ebb9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-631d3552-a7b7-4b34-8eac-a4ea27997baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-631d3552-a7b7-4b34-8eac-a4ea27997baa
Content-Type: application/json

--- request body ---
{"handle":"qa-7a5ee06bdc13","displayName":"QA 7a5ee06bdc13","password":"****","region":"eu"}

--- response: 201 in 371 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-631d3552-a7b7-4b34-8eac-a4ea27997baa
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
Location: /v1/accounts/qa-7a5ee06bdc13
X-Served-Region: eu
Content-Length: 181

{"id":"acc_abfad567-910c-41ae-9cf3-395d7edd576d","handle":"qa-7a5ee06bdc13","displayName":"QA 7a5ee06bdc13","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.951008584Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-da42958c-db34-42c9-b526-45906c729ff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da42958c-db34-42c9-b526-45906c729ff5
Content-Type: application/json

--- request body ---
{"handle":"qa-7a5ee06bdc13","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-da42958c-db34-42c9-b526-45906c729ff5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abfad567-910c-41ae-9cf3-395d7edd576d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d7b7f461-99c9-4f22-b27c-cf2f73c9d1bb

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 6cae21df-e152-47e5-8f56-6386a9f6fbf2
X-Correlation-Id: qa-d7b7f461-99c9-4f22-b27c-cf2f73c9d1bb
Content-Type: application/json

--- response: none in 840 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-50c8b0bc-08f6-41fe-9a96-ea39d884d9ce

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 6cae21df-e152-47e5-8f56-6386a9f6fbf2
X-Correlation-Id: qa-50c8b0bc-08f6-41fe-9a96-ea39d884d9ce
Content-Type: application/json

--- response: none in 812 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d8fa554b-9d6e-45c2-80a4-659e9f072e90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8fa554b-9d6e-45c2-80a4-659e9f072e90
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d8fa554b-9d6e-45c2-80a4-659e9f072e90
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
correlation: qa-162d17a0-40ce-405d-908a-a43980f5ebb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-162d17a0-40ce-405d-908a-a43980f5ebb9
Content-Type: application/json

--- request body ---
{"handle":"qa-7a5ee06bdc13","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-162d17a0-40ce-405d-908a-a43980f5ebb9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-162d17a0-40ce-405d-908a-a43980f5ebb9"}
```
