# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-3c6b609c-3058-40ea-a6a3-1802a3bbd634` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-ca189a98-b0eb-46b3-bd40-ee18d7f5218c` |
| 3 | `GET /v1/conversations/{id}` | 404 | 16 | `qa-38232be6-a087-4a51-9cc0-caeb834a44c4` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-ea5328a7-54fc-4b82-a719-004e4b590d5e` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-b8dd0eff-9ff8-4a31-9ee3-5bfbe8a8801a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3c6b609c-3058-40ea-a6a3-1802a3bbd634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c6b609c-3058-40ea-a6a3-1802a3bbd634
Content-Type: application/json

--- request body ---
{"handle":"qa-3d0c40bde166","displayName":"QA 3d0c40bde166","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c6b609c-3058-40ea-a6a3-1802a3bbd634
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Location: /v1/accounts/qa-3d0c40bde166
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0e70b374-fc19-4b82-8b07-8e511863fbac","handle":"qa-3d0c40bde166","displayName":"QA 3d0c40bde166","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.126716855Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ca189a98-b0eb-46b3-bd40-ee18d7f5218c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca189a98-b0eb-46b3-bd40-ee18d7f5218c
Content-Type: application/json

--- request body ---
{"handle":"qa-3d0c40bde166","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca189a98-b0eb-46b3-bd40-ee18d7f5218c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0e70b374-fc19-4b82-8b07-8e511863fbac"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-38232be6-a087-4a51-9cc0-caeb834a44c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38232be6-a087-4a51-9cc0-caeb834a44c4
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38232be6-a087-4a51-9cc0-caeb834a44c4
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-38232be6-a087-4a51-9cc0-caeb834a44c4"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ea5328a7-54fc-4b82-a719-004e4b590d5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea5328a7-54fc-4b82-a719-004e4b590d5e
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ea5328a7-54fc-4b82-a719-004e4b590d5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b8dd0eff-9ff8-4a31-9ee3-5bfbe8a8801a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8dd0eff-9ff8-4a31-9ee3-5bfbe8a8801a
Content-Type: application/json

--- request body ---
{"handle":"qa-3d0c40bde166","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8dd0eff-9ff8-4a31-9ee3-5bfbe8a8801a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8dd0eff-9ff8-4a31-9ee3-5bfbe8a8801a"}
```
