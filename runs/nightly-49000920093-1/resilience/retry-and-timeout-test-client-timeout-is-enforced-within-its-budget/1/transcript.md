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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-335b76f5-261f-40e4-86f2-2a904e58a4e1` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-1817862f-99ed-45c6-ad88-1ad247a1a35a` |
| 3 | `GET /v1/accounts/me` | error | 808 | `qa-dd0d59f0-fac8-4500-9f60-b5c84796dc39` |
| 4 | `GET /v1/accounts/me` | error | 804 | `qa-6be1b293-61ab-47dd-9748-396a6c40f924` |
| 5 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-ed10dd42-0523-4b0f-ba28-a2a00a9c4a87` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-e7f343cd-85bc-4641-a0ba-e1f1f6016a65` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-335b76f5-261f-40e4-86f2-2a904e58a4e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-335b76f5-261f-40e4-86f2-2a904e58a4e1
Content-Type: application/json

--- request body ---
{"handle":"qa-fcd7b0f3cdc5","displayName":"QA fcd7b0f3cdc5","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-335b76f5-261f-40e4-86f2-2a904e58a4e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-fcd7b0f3cdc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d1832a4b-3a25-4dac-a977-4f65cfd5980e","handle":"qa-fcd7b0f3cdc5","displayName":"QA fcd7b0f3cdc5","region":"eu","role":"user","createdAt":"2026-12-12T17:00:00.626108341Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1817862f-99ed-45c6-ad88-1ad247a1a35a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1817862f-99ed-45c6-ad88-1ad247a1a35a
Content-Type: application/json

--- request body ---
{"handle":"qa-fcd7b0f3cdc5","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1817862f-99ed-45c6-ad88-1ad247a1a35a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1832a4b-3a25-4dac-a977-4f65cfd5980e"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd0d59f0-fac8-4500-9f60-b5c84796dc39

--- request headers ---
Accept: application/json
X-Fault-Key: 1c6f3178-c923-49cb-8ffa-4bd5e087d961
X-Fault: latency=4000
X-Correlation-Id: qa-dd0d59f0-fac8-4500-9f60-b5c84796dc39
Content-Type: application/json

--- response: none in 808 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6be1b293-61ab-47dd-9748-396a6c40f924

--- request headers ---
Accept: application/json
X-Fault-Key: 1c6f3178-c923-49cb-8ffa-4bd5e087d961
X-Fault: latency=4000
X-Correlation-Id: qa-6be1b293-61ab-47dd-9748-396a6c40f924
Content-Type: application/json

--- response: none in 804 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed10dd42-0523-4b0f-ba28-a2a00a9c4a87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed10dd42-0523-4b0f-ba28-a2a00a9c4a87
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 12 Dec 2026 17:00:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed10dd42-0523-4b0f-ba28-a2a00a9c4a87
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
correlation: qa-e7f343cd-85bc-4641-a0ba-e1f1f6016a65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7f343cd-85bc-4641-a0ba-e1f1f6016a65
Content-Type: application/json

--- request body ---
{"handle":"qa-fcd7b0f3cdc5","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7f343cd-85bc-4641-a0ba-e1f1f6016a65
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7f343cd-85bc-4641-a0ba-e1f1f6016a65"}
```
