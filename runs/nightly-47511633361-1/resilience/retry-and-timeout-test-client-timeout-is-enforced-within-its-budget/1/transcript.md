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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-524d4ca5-6002-4a7d-8808-1683d3ad64fd` |
| 2 | `POST /v1/auth/token` | 200 | 30 | `qa-a35df778-0b5e-4c24-8da2-19e3cf7b7153` |
| 3 | `GET /v1/accounts/me` | error | 807 | `qa-ec77203d-fd27-4328-b17a-fac791542f1a` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-271b00bf-c0f7-44bf-9366-8acb4cb697db` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-fafc006a-78f6-4227-890d-952e048889df` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-365b8082-55ea-417d-b098-b77d3b30c0d5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-524d4ca5-6002-4a7d-8808-1683d3ad64fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-524d4ca5-6002-4a7d-8808-1683d3ad64fd
Content-Type: application/json

--- request body ---
{"handle":"qa-1e46e702ac39","displayName":"QA 1e46e702ac39","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-524d4ca5-6002-4a7d-8808-1683d3ad64fd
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
Location: /v1/accounts/qa-1e46e702ac39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_728c6d16-c4c0-45bc-9974-1ad6fa446d29","handle":"qa-1e46e702ac39","displayName":"QA 1e46e702ac39","region":"eu","role":"user","createdAt":"2026-12-05T10:53:42.665307559Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a35df778-0b5e-4c24-8da2-19e3cf7b7153

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a35df778-0b5e-4c24-8da2-19e3cf7b7153
Content-Type: application/json

--- request body ---
{"handle":"qa-1e46e702ac39","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a35df778-0b5e-4c24-8da2-19e3cf7b7153
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_728c6d16-c4c0-45bc-9974-1ad6fa446d29"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ec77203d-fd27-4328-b17a-fac791542f1a

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: ccffe757-448f-4eba-afc2-7cda0874f4f8
X-Correlation-Id: qa-ec77203d-fd27-4328-b17a-fac791542f1a
Content-Type: application/json

--- response: none in 807 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-271b00bf-c0f7-44bf-9366-8acb4cb697db

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: ccffe757-448f-4eba-afc2-7cda0874f4f8
X-Correlation-Id: qa-271b00bf-c0f7-44bf-9366-8acb4cb697db
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fafc006a-78f6-4227-890d-952e048889df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fafc006a-78f6-4227-890d-952e048889df
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fafc006a-78f6-4227-890d-952e048889df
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
correlation: qa-365b8082-55ea-417d-b098-b77d3b30c0d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-365b8082-55ea-417d-b098-b77d3b30c0d5
Content-Type: application/json

--- request body ---
{"handle":"qa-1e46e702ac39","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-365b8082-55ea-417d-b098-b77d3b30c0d5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-365b8082-55ea-417d-b098-b77d3b30c0d5"}
```
