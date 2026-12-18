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
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-b9a43185-5b09-4efc-b692-7bda1a50f3a5` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-8b20fa4e-3731-4350-b5f3-26cf8d0a073b` |
| 3 | `GET /v1/conversations/{id}` | 404 | 22 | `qa-6f847371-73fc-4850-b58a-637fa1ca60e8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f0a6d18e-94fb-44ff-8072-b9296e05ab55` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-0ef18797-852a-4a37-8e8c-01afc299a180` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b9a43185-5b09-4efc-b692-7bda1a50f3a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9a43185-5b09-4efc-b692-7bda1a50f3a5
Content-Type: application/json

--- request body ---
{"handle":"qa-95eb13109e84","displayName":"QA 95eb13109e84","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9a43185-5b09-4efc-b692-7bda1a50f3a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 5
Location: /v1/accounts/qa-95eb13109e84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_603c6296-0039-46a5-bd6b-aaf758fa721e","handle":"qa-95eb13109e84","displayName":"QA 95eb13109e84","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.315359981Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8b20fa4e-3731-4350-b5f3-26cf8d0a073b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b20fa4e-3731-4350-b5f3-26cf8d0a073b
Content-Type: application/json

--- request body ---
{"handle":"qa-95eb13109e84","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b20fa4e-3731-4350-b5f3-26cf8d0a073b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_603c6296-0039-46a5-bd6b-aaf758fa721e"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-6f847371-73fc-4850-b58a-637fa1ca60e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f847371-73fc-4850-b58a-637fa1ca60e8
Content-Type: application/json

--- response: 404 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6f847371-73fc-4850-b58a-637fa1ca60e8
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-6f847371-73fc-4850-b58a-637fa1ca60e8"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f0a6d18e-94fb-44ff-8072-b9296e05ab55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0a6d18e-94fb-44ff-8072-b9296e05ab55
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f0a6d18e-94fb-44ff-8072-b9296e05ab55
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
correlation: qa-0ef18797-852a-4a37-8e8c-01afc299a180

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ef18797-852a-4a37-8e8c-01afc299a180
Content-Type: application/json

--- request body ---
{"handle":"qa-95eb13109e84","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ef18797-852a-4a37-8e8c-01afc299a180
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ef18797-852a-4a37-8e8c-01afc299a180"}
```
