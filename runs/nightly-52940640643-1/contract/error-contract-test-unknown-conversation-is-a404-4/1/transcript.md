# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-643b4947-6967-4186-b1e5-72de57c480f2` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-62de732c-f5f9-4ca2-bfd5-6f935c72d2b4` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 11 | `qa-7aebc3ed-130f-4a2d-8fad-f87a7ab22fe7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b989f53f-d045-4504-a308-9ce72ce5ce63` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-89407857-afa1-4936-be87-7f65ab9b8c4c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-643b4947-6967-4186-b1e5-72de57c480f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-643b4947-6967-4186-b1e5-72de57c480f2
Content-Type: application/json

--- request body ---
{"handle":"qa-bd6ab6e42d63","displayName":"QA bd6ab6e42d63","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-643b4947-6967-4186-b1e5-72de57c480f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Location: /v1/accounts/qa-bd6ab6e42d63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1976867-34a1-4142-ba48-6095334269d0","handle":"qa-bd6ab6e42d63","displayName":"QA bd6ab6e42d63","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.421720958Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-62de732c-f5f9-4ca2-bfd5-6f935c72d2b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62de732c-f5f9-4ca2-bfd5-6f935c72d2b4
Content-Type: application/json

--- request body ---
{"handle":"qa-bd6ab6e42d63","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-62de732c-f5f9-4ca2-bfd5-6f935c72d2b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b1976867-34a1-4142-ba48-6095334269d0"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-7aebc3ed-130f-4a2d-8fad-f87a7ab22fe7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aebc3ed-130f-4a2d-8fad-f87a7ab22fe7
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7aebc3ed-130f-4a2d-8fad-f87a7ab22fe7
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-7aebc3ed-130f-4a2d-8fad-f87a7ab22fe7"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b989f53f-d045-4504-a308-9ce72ce5ce63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b989f53f-d045-4504-a308-9ce72ce5ce63
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b989f53f-d045-4504-a308-9ce72ce5ce63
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
correlation: qa-89407857-afa1-4936-be87-7f65ab9b8c4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89407857-afa1-4936-be87-7f65ab9b8c4c
Content-Type: application/json

--- request body ---
{"handle":"qa-bd6ab6e42d63","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89407857-afa1-4936-be87-7f65ab9b8c4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89407857-afa1-4936-be87-7f65ab9b8c4c"}
```
