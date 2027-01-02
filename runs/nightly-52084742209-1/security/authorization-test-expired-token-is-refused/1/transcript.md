# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 405 | `qa-36234e0b-9515-40a1-901b-a727571a52f0` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-dc014d29-fa8e-415e-8e0b-78c36ad572a3` |
| 3 | `GET /v1/accounts/me` | 200 | 9 | `qa-c9a36fd7-5c7a-46a1-b279-e0e4020b38c5` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-d29c2672-cfde-416e-9266-ed72d9ccb671` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-3a9b28a8-a957-4510-b43e-b77b134f8eb7` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-8a2e1510-e5bf-4057-8b27-c321b65872b2` |
| 7 | `GET /v1/accounts/me` | 401 | 5 | `qa-c2945b0d-c4af-4325-9018-3d41685daa0b` |
| 8 | `POST /v1/auth/token` | 200 | 10 | `qa-aebab764-9884-481f-bee4-d1bdbc67ec24` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b98eb8c9-c698-4ef5-b687-f5a7d12d5149` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-b8af9492-e93d-41fd-beb3-9498ad7b4153` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-36234e0b-9515-40a1-901b-a727571a52f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36234e0b-9515-40a1-901b-a727571a52f0
Content-Type: application/json

--- request body ---
{"handle":"qa-115ce81790b0","displayName":"QA 115ce81790b0","password":"****","region":"eu"}

--- response: 201 in 405 ms ---
Date: Sun, 27 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-36234e0b-9515-40a1-901b-a727571a52f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-115ce81790b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57509c89-7998-48aa-a3c1-ce35b3ec6588","handle":"qa-115ce81790b0","displayName":"QA 115ce81790b0","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.637255268Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dc014d29-fa8e-415e-8e0b-78c36ad572a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc014d29-fa8e-415e-8e0b-78c36ad572a3
Content-Type: application/json

--- request body ---
{"handle":"qa-115ce81790b0","password":"****","ttlSeconds":1}

--- response: 200 in 39 ms ---
Date: Sun, 27 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc014d29-fa8e-415e-8e0b-78c36ad572a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_57509c89-7998-48aa-a3c1-ce35b3ec6588"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9a36fd7-5c7a-46a1-b279-e0e4020b38c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9a36fd7-5c7a-46a1-b279-e0e4020b38c5
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9a36fd7-5c7a-46a1-b279-e0e4020b38c5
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
Content-Length: 181

{"id":"acc_57509c89-7998-48aa-a3c1-ce35b3ec6588","handle":"qa-115ce81790b0","displayName":"QA 115ce81790b0","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.637255268Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-d29c2672-cfde-416e-9266-ed72d9ccb671

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d29c2672-cfde-416e-9266-ed72d9ccb671
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d29c2672-cfde-416e-9266-ed72d9ccb671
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
Content-Length: 181

{"id":"acc_57509c89-7998-48aa-a3c1-ce35b3ec6588","handle":"qa-115ce81790b0","displayName":"QA 115ce81790b0","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.637255268Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-3a9b28a8-a957-4510-b43e-b77b134f8eb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a9b28a8-a957-4510-b43e-b77b134f8eb7
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a9b28a8-a957-4510-b43e-b77b134f8eb7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57509c89-7998-48aa-a3c1-ce35b3ec6588","handle":"qa-115ce81790b0","displayName":"QA 115ce81790b0","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.637255268Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-8a2e1510-e5bf-4057-8b27-c321b65872b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a2e1510-e5bf-4057-8b27-c321b65872b2
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a2e1510-e5bf-4057-8b27-c321b65872b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-8a2e1510-e5bf-4057-8b27-c321b65872b2"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-c2945b0d-c4af-4325-9018-3d41685daa0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2945b0d-c4af-4325-9018-3d41685daa0b
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2945b0d-c4af-4325-9018-3d41685daa0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-c2945b0d-c4af-4325-9018-3d41685daa0b"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-aebab764-9884-481f-bee4-d1bdbc67ec24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aebab764-9884-481f-bee4-d1bdbc67ec24
Content-Type: application/json

--- request body ---
{"handle":"qa-115ce81790b0","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-aebab764-9884-481f-bee4-d1bdbc67ec24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57509c89-7998-48aa-a3c1-ce35b3ec6588"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b98eb8c9-c698-4ef5-b687-f5a7d12d5149

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b98eb8c9-c698-4ef5-b687-f5a7d12d5149
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b98eb8c9-c698-4ef5-b687-f5a7d12d5149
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b8af9492-e93d-41fd-beb3-9498ad7b4153

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8af9492-e93d-41fd-beb3-9498ad7b4153
Content-Type: application/json

--- request body ---
{"handle":"qa-115ce81790b0","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8af9492-e93d-41fd-beb3-9498ad7b4153
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8af9492-e93d-41fd-beb3-9498ad7b4153"}
```
