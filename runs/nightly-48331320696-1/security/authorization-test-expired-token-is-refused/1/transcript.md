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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-b5692081-6736-4e77-a8c8-49a1c8f4f311` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-acf2c4dd-8256-4d2b-b862-eb761472dfe6` |
| 3 | `GET /v1/accounts/me` | 200 | 16 | `qa-f0dfb410-219c-4d8e-b458-8b840d4c2886` |
| 4 | `GET /v1/accounts/me` | 200 | 20 | `qa-a13a4d4e-aace-4b16-a9ba-2b536be714ea` |
| 5 | `GET /v1/accounts/me` | 200 | 6 | `qa-a8fa47e1-606c-4a50-8983-4f08487f2581` |
| 6 | `GET /v1/accounts/me` | 401 | 9 | `qa-9ab01788-ee72-4b79-bf58-fa89b8fcc05f` |
| 7 | `GET /v1/accounts/me` | 401 | 7 | `qa-1f7d30e0-cfa8-4309-afb2-a9b4a21a3658` |
| 8 | `POST /v1/auth/token` | 200 | 8 | `qa-9fea7fd6-c04e-4f9d-98f1-d32afa0e3a58` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ccc4dd45-e749-4c08-8312-a669b52024be` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-705ea994-8967-4440-8d48-360392fc4f02` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5692081-6736-4e77-a8c8-49a1c8f4f311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5692081-6736-4e77-a8c8-49a1c8f4f311
Content-Type: application/json

--- request body ---
{"handle":"qa-9195183a58fc","displayName":"QA 9195183a58fc","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5692081-6736-4e77-a8c8-49a1c8f4f311
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-9195183a58fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffac609a-8aec-412b-a64d-6dbcf3440662","handle":"qa-9195183a58fc","displayName":"QA 9195183a58fc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.856650141Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-acf2c4dd-8256-4d2b-b862-eb761472dfe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acf2c4dd-8256-4d2b-b862-eb761472dfe6
Content-Type: application/json

--- request body ---
{"handle":"qa-9195183a58fc","password":"****","ttlSeconds":1}

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-acf2c4dd-8256-4d2b-b862-eb761472dfe6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_ffac609a-8aec-412b-a64d-6dbcf3440662"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f0dfb410-219c-4d8e-b458-8b840d4c2886

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0dfb410-219c-4d8e-b458-8b840d4c2886
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0dfb410-219c-4d8e-b458-8b840d4c2886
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

{"id":"acc_ffac609a-8aec-412b-a64d-6dbcf3440662","handle":"qa-9195183a58fc","displayName":"QA 9195183a58fc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.856650141Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-a13a4d4e-aace-4b16-a9ba-2b536be714ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a13a4d4e-aace-4b16-a9ba-2b536be714ea
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a13a4d4e-aace-4b16-a9ba-2b536be714ea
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

{"id":"acc_ffac609a-8aec-412b-a64d-6dbcf3440662","handle":"qa-9195183a58fc","displayName":"QA 9195183a58fc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.856650141Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-a8fa47e1-606c-4a50-8983-4f08487f2581

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8fa47e1-606c-4a50-8983-4f08487f2581
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8fa47e1-606c-4a50-8983-4f08487f2581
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

{"id":"acc_ffac609a-8aec-412b-a64d-6dbcf3440662","handle":"qa-9195183a58fc","displayName":"QA 9195183a58fc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.856650141Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-9ab01788-ee72-4b79-bf58-fa89b8fcc05f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ab01788-ee72-4b79-bf58-fa89b8fcc05f
Content-Type: application/json

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ab01788-ee72-4b79-bf58-fa89b8fcc05f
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-9ab01788-ee72-4b79-bf58-fa89b8fcc05f"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f7d30e0-cfa8-4309-afb2-a9b4a21a3658

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f7d30e0-cfa8-4309-afb2-a9b4a21a3658
Content-Type: application/json

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f7d30e0-cfa8-4309-afb2-a9b4a21a3658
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-1f7d30e0-cfa8-4309-afb2-a9b4a21a3658"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-9fea7fd6-c04e-4f9d-98f1-d32afa0e3a58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fea7fd6-c04e-4f9d-98f1-d32afa0e3a58
Content-Type: application/json

--- request body ---
{"handle":"qa-9195183a58fc","password":"****"}

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fea7fd6-c04e-4f9d-98f1-d32afa0e3a58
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffac609a-8aec-412b-a64d-6dbcf3440662"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ccc4dd45-e749-4c08-8312-a669b52024be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccc4dd45-e749-4c08-8312-a669b52024be
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ccc4dd45-e749-4c08-8312-a669b52024be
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
correlation: qa-705ea994-8967-4440-8d48-360392fc4f02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-705ea994-8967-4440-8d48-360392fc4f02
Content-Type: application/json

--- request body ---
{"handle":"qa-9195183a58fc","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-705ea994-8967-4440-8d48-360392fc4f02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-705ea994-8967-4440-8d48-360392fc4f02"}
```
