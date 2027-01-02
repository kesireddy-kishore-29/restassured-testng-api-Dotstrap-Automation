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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-927e0097-b417-400f-b3e0-3c939c8a42a1` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-042f09c0-5b11-4d56-b783-6f66c367a188` |
| 3 | `GET /v1/conversations/{id}` | 404 | 4 | `qa-b4cf9be4-8018-4059-b14e-6a1896c1bd1b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c1a4fa2e-7d7e-4b0b-9217-d1a26c6b9392` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-fbc0d321-20b6-467e-b6d6-bae7aab934a5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-927e0097-b417-400f-b3e0-3c939c8a42a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-927e0097-b417-400f-b3e0-3c939c8a42a1
Content-Type: application/json

--- request body ---
{"handle":"qa-cc5663e5de9a","displayName":"QA cc5663e5de9a","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-927e0097-b417-400f-b3e0-3c939c8a42a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Location: /v1/accounts/qa-cc5663e5de9a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71228ae9-98b7-464f-b4ce-2e26df11a274","handle":"qa-cc5663e5de9a","displayName":"QA cc5663e5de9a","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.565865640Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-042f09c0-5b11-4d56-b783-6f66c367a188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-042f09c0-5b11-4d56-b783-6f66c367a188
Content-Type: application/json

--- request body ---
{"handle":"qa-cc5663e5de9a","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-042f09c0-5b11-4d56-b783-6f66c367a188
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71228ae9-98b7-464f-b4ce-2e26df11a274"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-b4cf9be4-8018-4059-b14e-6a1896c1bd1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4cf9be4-8018-4059-b14e-6a1896c1bd1b
Content-Type: application/json

--- response: 404 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4cf9be4-8018-4059-b14e-6a1896c1bd1b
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-b4cf9be4-8018-4059-b14e-6a1896c1bd1b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1a4fa2e-7d7e-4b0b-9217-d1a26c6b9392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1a4fa2e-7d7e-4b0b-9217-d1a26c6b9392
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1a4fa2e-7d7e-4b0b-9217-d1a26c6b9392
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
correlation: qa-fbc0d321-20b6-467e-b6d6-bae7aab934a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbc0d321-20b6-467e-b6d6-bae7aab934a5
Content-Type: application/json

--- request body ---
{"handle":"qa-cc5663e5de9a","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbc0d321-20b6-467e-b6d6-bae7aab934a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbc0d321-20b6-467e-b6d6-bae7aab934a5"}
```
