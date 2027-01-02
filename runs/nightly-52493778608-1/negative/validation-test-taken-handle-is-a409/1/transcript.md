# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-1827dfbb-62b9-47e0-a810-1ceefece77db` |
| 2 | `POST /v1/accounts` | 409 | 13 | `qa-4305a4c0-9d72-4453-ab45-fd2ef639087b` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-452bf78c-0b79-4fe0-9f3c-28a0b91ad9cb` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-75e444b0-9bbe-4869-9f66-eb97bfd7a028` |
| 5 | `POST /v1/auth/token` | 401 | 25 | `qa-00ea71f4-847d-43df-b4ff-64a58929e359` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1827dfbb-62b9-47e0-a810-1ceefece77db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1827dfbb-62b9-47e0-a810-1ceefece77db
Content-Type: application/json

--- request body ---
{"handle":"qa-21c9e3d13f6a","displayName":"QA 21c9e3d13f6a","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1827dfbb-62b9-47e0-a810-1ceefece77db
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
Location: /v1/accounts/qa-21c9e3d13f6a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_782d86cd-b738-4a03-bd1a-f1296a265ada","handle":"qa-21c9e3d13f6a","displayName":"QA 21c9e3d13f6a","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.197359215Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4305a4c0-9d72-4453-ab45-fd2ef639087b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4305a4c0-9d72-4453-ab45-fd2ef639087b
Content-Type: application/json

--- request body ---
{"handle":"qa-21c9e3d13f6a","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4305a4c0-9d72-4453-ab45-fd2ef639087b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 8
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-21c9e3d13f6a' is in use.","instance":"/v1/accounts","correlationId":"qa-4305a4c0-9d72-4453-ab45-fd2ef639087b"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-452bf78c-0b79-4fe0-9f3c-28a0b91ad9cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-452bf78c-0b79-4fe0-9f3c-28a0b91ad9cb
Content-Type: application/json

--- request body ---
{"handle":"qa-21c9e3d13f6a","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-452bf78c-0b79-4fe0-9f3c-28a0b91ad9cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_782d86cd-b738-4a03-bd1a-f1296a265ada"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75e444b0-9bbe-4869-9f66-eb97bfd7a028

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75e444b0-9bbe-4869-9f66-eb97bfd7a028
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75e444b0-9bbe-4869-9f66-eb97bfd7a028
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-00ea71f4-847d-43df-b4ff-64a58929e359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00ea71f4-847d-43df-b4ff-64a58929e359
Content-Type: application/json

--- request body ---
{"handle":"qa-21c9e3d13f6a","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00ea71f4-847d-43df-b4ff-64a58929e359
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00ea71f4-847d-43df-b4ff-64a58929e359"}
```
