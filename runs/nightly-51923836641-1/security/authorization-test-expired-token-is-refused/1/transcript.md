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
| 1 | `POST /v1/accounts` | 201 | 380 | `qa-df7a767f-cc9c-4b76-a0bb-65dcaae24940` |
| 2 | `POST /v1/auth/token` | 200 | 101 | `qa-ac4cef04-4688-4bfb-b6e7-1e0473db3d86` |
| 3 | `GET /v1/accounts/me` | 200 | 23 | `qa-12d4babf-593a-408b-bde4-7c1fe2c3141f` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-fe935142-d2a3-49c0-b4a6-d4f66fcd3b3b` |
| 5 | `GET /v1/accounts/me` | 200 | 26 | `qa-68b1fa30-be4b-4f29-b1bc-5fc4b4e5e256` |
| 6 | `GET /v1/accounts/me` | 401 | 11 | `qa-871ea239-b2b6-4a3c-9936-9c53fd808e2e` |
| 7 | `GET /v1/accounts/me` | 401 | 7 | `qa-a3fcf464-e0a2-4052-9002-4e533be1555c` |
| 8 | `POST /v1/auth/token` | 200 | 13 | `qa-017d9e0a-68ad-4453-85d7-6f348b31884b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-15d533be-27b2-4bcd-b8a4-ed430c0d555f` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-e2c80eb3-fa9e-4b16-9b3b-ded4d6478cc9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df7a767f-cc9c-4b76-a0bb-65dcaae24940

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df7a767f-cc9c-4b76-a0bb-65dcaae24940
Content-Type: application/json

--- request body ---
{"handle":"qa-204825b75c8f","displayName":"QA 204825b75c8f","password":"****","region":"eu"}

--- response: 201 in 380 ms ---
Date: Sat, 26 Dec 2026 08:47:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-df7a767f-cc9c-4b76-a0bb-65dcaae24940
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
Location: /v1/accounts/qa-204825b75c8f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dba9072e-0828-492e-836d-860a9690632b","handle":"qa-204825b75c8f","displayName":"QA 204825b75c8f","region":"eu","role":"user","createdAt":"2026-12-26T08:47:50.814425384Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ac4cef04-4688-4bfb-b6e7-1e0473db3d86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac4cef04-4688-4bfb-b6e7-1e0473db3d86
Content-Type: application/json

--- request body ---
{"handle":"qa-204825b75c8f","password":"****","ttlSeconds":1}

--- response: 200 in 101 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac4cef04-4688-4bfb-b6e7-1e0473db3d86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_dba9072e-0828-492e-836d-860a9690632b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-12d4babf-593a-408b-bde4-7c1fe2c3141f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12d4babf-593a-408b-bde4-7c1fe2c3141f
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-12d4babf-593a-408b-bde4-7c1fe2c3141f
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

{"id":"acc_dba9072e-0828-492e-836d-860a9690632b","handle":"qa-204825b75c8f","displayName":"QA 204825b75c8f","region":"eu","role":"user","createdAt":"2026-12-26T08:47:50.814425384Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe935142-d2a3-49c0-b4a6-d4f66fcd3b3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe935142-d2a3-49c0-b4a6-d4f66fcd3b3b
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe935142-d2a3-49c0-b4a6-d4f66fcd3b3b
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

{"id":"acc_dba9072e-0828-492e-836d-860a9690632b","handle":"qa-204825b75c8f","displayName":"QA 204825b75c8f","region":"eu","role":"user","createdAt":"2026-12-26T08:47:50.814425384Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-68b1fa30-be4b-4f29-b1bc-5fc4b4e5e256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68b1fa30-be4b-4f29-b1bc-5fc4b4e5e256
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-68b1fa30-be4b-4f29-b1bc-5fc4b4e5e256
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

{"id":"acc_dba9072e-0828-492e-836d-860a9690632b","handle":"qa-204825b75c8f","displayName":"QA 204825b75c8f","region":"eu","role":"user","createdAt":"2026-12-26T08:47:50.814425384Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-871ea239-b2b6-4a3c-9936-9c53fd808e2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-871ea239-b2b6-4a3c-9936-9c53fd808e2e
Content-Type: application/json

--- response: 401 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-871ea239-b2b6-4a3c-9936-9c53fd808e2e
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-871ea239-b2b6-4a3c-9936-9c53fd808e2e"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-a3fcf464-e0a2-4052-9002-4e533be1555c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3fcf464-e0a2-4052-9002-4e533be1555c
Content-Type: application/json

--- response: 401 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3fcf464-e0a2-4052-9002-4e533be1555c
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-a3fcf464-e0a2-4052-9002-4e533be1555c"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-017d9e0a-68ad-4453-85d7-6f348b31884b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-017d9e0a-68ad-4453-85d7-6f348b31884b
Content-Type: application/json

--- request body ---
{"handle":"qa-204825b75c8f","password":"****"}

--- response: 200 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-017d9e0a-68ad-4453-85d7-6f348b31884b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dba9072e-0828-492e-836d-860a9690632b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15d533be-27b2-4bcd-b8a4-ed430c0d555f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15d533be-27b2-4bcd-b8a4-ed430c0d555f
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15d533be-27b2-4bcd-b8a4-ed430c0d555f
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
correlation: qa-e2c80eb3-fa9e-4b16-9b3b-ded4d6478cc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2c80eb3-fa9e-4b16-9b3b-ded4d6478cc9
Content-Type: application/json

--- request body ---
{"handle":"qa-204825b75c8f","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2c80eb3-fa9e-4b16-9b3b-ded4d6478cc9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e2c80eb3-fa9e-4b16-9b3b-ded4d6478cc9"}
```
