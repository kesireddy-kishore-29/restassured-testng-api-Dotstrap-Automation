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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-b8311e3e-ca3b-45b8-a527-fa6f6e2a400f` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-b76b5133-6857-456d-b08b-f8b21e9e517f` |
| 3 | `GET /v1/accounts/me` | error | 816 | `qa-35c2502f-de91-4823-9a41-7bbc4de02f72` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-58ddd82b-d79d-4596-b6b9-ea494ae708a6` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-dd5064b5-6a69-46de-ab7b-eb0fb1c52025` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-94855a4a-7792-4bb0-bd94-2220f36caacc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b8311e3e-ca3b-45b8-a527-fa6f6e2a400f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8311e3e-ca3b-45b8-a527-fa6f6e2a400f
Content-Type: application/json

--- request body ---
{"handle":"qa-ac1429f023b9","displayName":"QA ac1429f023b9","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8311e3e-ca3b-45b8-a527-fa6f6e2a400f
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
Location: /v1/accounts/qa-ac1429f023b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bf5635a9-058a-4ee0-97dd-e8dff6be725e","handle":"qa-ac1429f023b9","displayName":"QA ac1429f023b9","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.913853132Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b76b5133-6857-456d-b08b-f8b21e9e517f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b76b5133-6857-456d-b08b-f8b21e9e517f
Content-Type: application/json

--- request body ---
{"handle":"qa-ac1429f023b9","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-b76b5133-6857-456d-b08b-f8b21e9e517f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bf5635a9-058a-4ee0-97dd-e8dff6be725e"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-35c2502f-de91-4823-9a41-7bbc4de02f72

--- request headers ---
Accept: application/json
X-Fault-Key: 4efe60e0-b183-4a27-9d2e-0d680b8cd91a
X-Fault: latency=4000
X-Correlation-Id: qa-35c2502f-de91-4823-9a41-7bbc4de02f72
Content-Type: application/json

--- response: none in 816 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-58ddd82b-d79d-4596-b6b9-ea494ae708a6

--- request headers ---
Accept: application/json
X-Fault-Key: 4efe60e0-b183-4a27-9d2e-0d680b8cd91a
X-Fault: latency=4000
X-Correlation-Id: qa-58ddd82b-d79d-4596-b6b9-ea494ae708a6
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd5064b5-6a69-46de-ab7b-eb0fb1c52025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd5064b5-6a69-46de-ab7b-eb0fb1c52025
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd5064b5-6a69-46de-ab7b-eb0fb1c52025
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
correlation: qa-94855a4a-7792-4bb0-bd94-2220f36caacc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94855a4a-7792-4bb0-bd94-2220f36caacc
Content-Type: application/json

--- request body ---
{"handle":"qa-ac1429f023b9","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94855a4a-7792-4bb0-bd94-2220f36caacc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94855a4a-7792-4bb0-bd94-2220f36caacc"}
```
