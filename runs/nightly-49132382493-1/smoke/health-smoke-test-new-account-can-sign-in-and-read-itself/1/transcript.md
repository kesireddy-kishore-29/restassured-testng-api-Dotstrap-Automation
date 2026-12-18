# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 396 | `qa-ee189aef-a5f1-4066-b9b4-3d2643d60cdb` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-c424ba54-6893-43fc-88bd-e98d4b477dd1` |
| 3 | `GET /v1/accounts/me` | 200 | 48 | `qa-345850e9-80f5-4dbc-b879-053696fef416` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-515bbc78-d0a3-452c-8401-ed8f1bb552c0` |
| 5 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-deff1107-a600-4c45-a104-1139fcf167cc` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-b8790f59-acf7-4057-8940-1b97ca9544fd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ee189aef-a5f1-4066-b9b4-3d2643d60cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee189aef-a5f1-4066-b9b4-3d2643d60cdb
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2d7ef05e50","displayName":"QA 3a2d7ef05e50","password":"****","region":"eu"}

--- response: 201 in 396 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee189aef-a5f1-4066-b9b4-3d2643d60cdb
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
Location: /v1/accounts/qa-3a2d7ef05e50
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6dd01f8-3b33-4a91-b4f3-effc2c6f72cb","handle":"qa-3a2d7ef05e50","displayName":"QA 3a2d7ef05e50","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.907144095Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c424ba54-6893-43fc-88bd-e98d4b477dd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c424ba54-6893-43fc-88bd-e98d4b477dd1
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2d7ef05e50","password":"****"}

--- response: 200 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c424ba54-6893-43fc-88bd-e98d4b477dd1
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6dd01f8-3b33-4a91-b4f3-effc2c6f72cb"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-345850e9-80f5-4dbc-b879-053696fef416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-345850e9-80f5-4dbc-b879-053696fef416
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-345850e9-80f5-4dbc-b879-053696fef416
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

{"id":"acc_e6dd01f8-3b33-4a91-b4f3-effc2c6f72cb","handle":"qa-3a2d7ef05e50","displayName":"QA 3a2d7ef05e50","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.907144095Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-515bbc78-d0a3-452c-8401-ed8f1bb552c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-515bbc78-d0a3-452c-8401-ed8f1bb552c0
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-515bbc78-d0a3-452c-8401-ed8f1bb552c0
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

{"id":"acc_e6dd01f8-3b33-4a91-b4f3-effc2c6f72cb","handle":"qa-3a2d7ef05e50","displayName":"QA 3a2d7ef05e50","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.907144095Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-deff1107-a600-4c45-a104-1139fcf167cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deff1107-a600-4c45-a104-1139fcf167cc
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-deff1107-a600-4c45-a104-1139fcf167cc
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b8790f59-acf7-4057-8940-1b97ca9544fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8790f59-acf7-4057-8940-1b97ca9544fd
Content-Type: application/json

--- request body ---
{"handle":"qa-3a2d7ef05e50","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8790f59-acf7-4057-8940-1b97ca9544fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8790f59-acf7-4057-8940-1b97ca9544fd"}
```
