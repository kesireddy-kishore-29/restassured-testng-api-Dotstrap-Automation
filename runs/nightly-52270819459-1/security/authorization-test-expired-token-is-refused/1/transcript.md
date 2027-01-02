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
| 1 | `POST /v1/accounts` | 201 | 340 | `qa-9114fbc1-b38a-4c71-bfc7-177c6aa28132` |
| 2 | `POST /v1/auth/token` | 200 | 56 | `qa-a3b24dce-1320-4266-8085-7be4ef134bd6` |
| 3 | `GET /v1/accounts/me` | 200 | 32 | `qa-716c9e36-69d1-4f27-b7a8-3e4b6e34ab3f` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-ce862ea2-7c2f-43d9-b081-f0b0a3224860` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-11eefe42-da03-439e-856a-30530946f308` |
| 6 | `GET /v1/accounts/me` | 401 | 10 | `qa-8720eef6-65ef-4cbd-b028-9895b631044b` |
| 7 | `GET /v1/accounts/me` | 401 | 16 | `qa-393b2f81-d562-4d1e-a481-9125f8734b7a` |
| 8 | `POST /v1/auth/token` | 200 | 11 | `qa-df270f76-32ea-4b78-84d2-dffcaca9e856` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-5ebc2c07-9cf5-4cb6-89d2-a334727248ba` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-193f0a44-31d1-491b-858a-ad67702e6a0b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9114fbc1-b38a-4c71-bfc7-177c6aa28132

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9114fbc1-b38a-4c71-bfc7-177c6aa28132
Content-Type: application/json

--- request body ---
{"handle":"qa-4b98e3d61b2e","displayName":"QA 4b98e3d61b2e","password":"****","region":"eu"}

--- response: 201 in 340 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9114fbc1-b38a-4c71-bfc7-177c6aa28132
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-4b98e3d61b2e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a9166b0-83c4-4098-9336-4261da409a58","handle":"qa-4b98e3d61b2e","displayName":"QA 4b98e3d61b2e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.434199596Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a3b24dce-1320-4266-8085-7be4ef134bd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3b24dce-1320-4266-8085-7be4ef134bd6
Content-Type: application/json

--- request body ---
{"handle":"qa-4b98e3d61b2e","password":"****","ttlSeconds":1}

--- response: 200 in 56 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3b24dce-1320-4266-8085-7be4ef134bd6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_8a9166b0-83c4-4098-9336-4261da409a58"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-716c9e36-69d1-4f27-b7a8-3e4b6e34ab3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-716c9e36-69d1-4f27-b7a8-3e4b6e34ab3f
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-716c9e36-69d1-4f27-b7a8-3e4b6e34ab3f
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

{"id":"acc_8a9166b0-83c4-4098-9336-4261da409a58","handle":"qa-4b98e3d61b2e","displayName":"QA 4b98e3d61b2e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.434199596Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-ce862ea2-7c2f-43d9-b081-f0b0a3224860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce862ea2-7c2f-43d9-b081-f0b0a3224860
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce862ea2-7c2f-43d9-b081-f0b0a3224860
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

{"id":"acc_8a9166b0-83c4-4098-9336-4261da409a58","handle":"qa-4b98e3d61b2e","displayName":"QA 4b98e3d61b2e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.434199596Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-11eefe42-da03-439e-856a-30530946f308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11eefe42-da03-439e-856a-30530946f308
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-11eefe42-da03-439e-856a-30530946f308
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

{"id":"acc_8a9166b0-83c4-4098-9336-4261da409a58","handle":"qa-4b98e3d61b2e","displayName":"QA 4b98e3d61b2e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.434199596Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-8720eef6-65ef-4cbd-b028-9895b631044b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8720eef6-65ef-4cbd-b028-9895b631044b
Content-Type: application/json

--- response: 401 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8720eef6-65ef-4cbd-b028-9895b631044b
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-8720eef6-65ef-4cbd-b028-9895b631044b"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-393b2f81-d562-4d1e-a481-9125f8734b7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-393b2f81-d562-4d1e-a481-9125f8734b7a
Content-Type: application/json

--- response: 401 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-393b2f81-d562-4d1e-a481-9125f8734b7a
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-393b2f81-d562-4d1e-a481-9125f8734b7a"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-df270f76-32ea-4b78-84d2-dffcaca9e856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df270f76-32ea-4b78-84d2-dffcaca9e856
Content-Type: application/json

--- request body ---
{"handle":"qa-4b98e3d61b2e","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-df270f76-32ea-4b78-84d2-dffcaca9e856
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a9166b0-83c4-4098-9336-4261da409a58"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5ebc2c07-9cf5-4cb6-89d2-a334727248ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ebc2c07-9cf5-4cb6-89d2-a334727248ba
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5ebc2c07-9cf5-4cb6-89d2-a334727248ba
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
correlation: qa-193f0a44-31d1-491b-858a-ad67702e6a0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-193f0a44-31d1-491b-858a-ad67702e6a0b
Content-Type: application/json

--- request body ---
{"handle":"qa-4b98e3d61b2e","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-193f0a44-31d1-491b-858a-ad67702e6a0b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-193f0a44-31d1-491b-858a-ad67702e6a0b"}
```
