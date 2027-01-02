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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-3849d5b7-830e-4301-b83e-91ec36870460` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-1ef95bfd-8b4e-448b-abdc-5c5978dc170f` |
| 3 | `GET /v1/conversations/{id}` | 404 | 16 | `qa-1ba765af-15b2-4ec0-ab14-8b634f4fb6b4` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c515e612-6e56-46c6-9485-23e944ec945b` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-ca9196d3-6d98-43b4-928a-5e360f5598b3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3849d5b7-830e-4301-b83e-91ec36870460

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3849d5b7-830e-4301-b83e-91ec36870460
Content-Type: application/json

--- request body ---
{"handle":"qa-19f3bc5c5da4","displayName":"QA 19f3bc5c5da4","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-3849d5b7-830e-4301-b83e-91ec36870460
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Location: /v1/accounts/qa-19f3bc5c5da4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe7691c0-8343-4f3b-a994-74bdf4bf3f2a","handle":"qa-19f3bc5c5da4","displayName":"QA 19f3bc5c5da4","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.576861086Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1ef95bfd-8b4e-448b-abdc-5c5978dc170f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ef95bfd-8b4e-448b-abdc-5c5978dc170f
Content-Type: application/json

--- request body ---
{"handle":"qa-19f3bc5c5da4","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ef95bfd-8b4e-448b-abdc-5c5978dc170f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe7691c0-8343-4f3b-a994-74bdf4bf3f2a"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-1ba765af-15b2-4ec0-ab14-8b634f4fb6b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ba765af-15b2-4ec0-ab14-8b634f4fb6b4
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ba765af-15b2-4ec0-ab14-8b634f4fb6b4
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-1ba765af-15b2-4ec0-ab14-8b634f4fb6b4"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c515e612-6e56-46c6-9485-23e944ec945b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c515e612-6e56-46c6-9485-23e944ec945b
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c515e612-6e56-46c6-9485-23e944ec945b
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
correlation: qa-ca9196d3-6d98-43b4-928a-5e360f5598b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca9196d3-6d98-43b4-928a-5e360f5598b3
Content-Type: application/json

--- request body ---
{"handle":"qa-19f3bc5c5da4","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ca9196d3-6d98-43b4-928a-5e360f5598b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ca9196d3-6d98-43b4-928a-5e360f5598b3"}
```
