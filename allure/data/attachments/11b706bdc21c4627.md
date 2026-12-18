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
| 1 | `POST /v1/accounts` | 201 | 291 | `qa-c1da9646-e89e-4b04-8516-df84785158c4` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-96bc9477-fb5f-4467-b115-5f4a32ffb8b2` |
| 3 | `GET /v1/accounts/me` | error | 835 | `qa-bce0cfd8-b53c-4b1e-a980-3cb4158e9795` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-284f2107-aec3-4a89-94cd-40e351595ba8` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-eade9be3-9c92-4426-a20c-84864231fb3f` |
| 6 | `POST /v1/auth/token` | 401 | 3 | `qa-de20968f-868d-4056-bbda-7a0df1685eff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c1da9646-e89e-4b04-8516-df84785158c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1da9646-e89e-4b04-8516-df84785158c4
Content-Type: application/json

--- request body ---
{"handle":"qa-c440c7b5a04b","displayName":"QA c440c7b5a04b","password":"****","region":"eu"}

--- response: 201 in 291 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1da9646-e89e-4b04-8516-df84785158c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-c440c7b5a04b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_514a4bbe-2b2a-40d1-b803-1c5b260591c2","handle":"qa-c440c7b5a04b","displayName":"QA c440c7b5a04b","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.168937577Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-96bc9477-fb5f-4467-b115-5f4a32ffb8b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96bc9477-fb5f-4467-b115-5f4a32ffb8b2
Content-Type: application/json

--- request body ---
{"handle":"qa-c440c7b5a04b","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-96bc9477-fb5f-4467-b115-5f4a32ffb8b2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_514a4bbe-2b2a-40d1-b803-1c5b260591c2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-bce0cfd8-b53c-4b1e-a980-3cb4158e9795

--- request headers ---
Accept: application/json
X-Fault-Key: bfaf3a44-a41c-44c3-a9ce-2f127cc0d35e
X-Fault: latency=4000
X-Correlation-Id: qa-bce0cfd8-b53c-4b1e-a980-3cb4158e9795
Content-Type: application/json

--- response: none in 835 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-284f2107-aec3-4a89-94cd-40e351595ba8

--- request headers ---
Accept: application/json
X-Fault-Key: bfaf3a44-a41c-44c3-a9ce-2f127cc0d35e
X-Fault: latency=4000
X-Correlation-Id: qa-284f2107-aec3-4a89-94cd-40e351595ba8
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eade9be3-9c92-4426-a20c-84864231fb3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eade9be3-9c92-4426-a20c-84864231fb3f
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eade9be3-9c92-4426-a20c-84864231fb3f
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
correlation: qa-de20968f-868d-4056-bbda-7a0df1685eff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de20968f-868d-4056-bbda-7a0df1685eff
Content-Type: application/json

--- request body ---
{"handle":"qa-c440c7b5a04b","password":"****"}

--- response: 401 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de20968f-868d-4056-bbda-7a0df1685eff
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-de20968f-868d-4056-bbda-7a0df1685eff"}
```
