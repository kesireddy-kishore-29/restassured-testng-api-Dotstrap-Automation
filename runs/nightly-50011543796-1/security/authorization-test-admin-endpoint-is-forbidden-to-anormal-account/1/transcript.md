# Transcript: A normal account cannot use the admin endpoint

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#adminEndpointIsForbiddenToANormalAccount` |
| Features | FEAT-SEC-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-fdd97a2a-c18e-46f3-a6a0-f1fc37953f7e` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-8274037d-ffa0-44af-90e4-33343643d0ca` |
| 3 | `GET /v1/admin/stats` | 403 | 20 | `qa-5ff6fae7-4aa3-4a49-9dd3-e35f09f02883` |
| 4 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-c0467f90-1280-4c8a-ae45-f0251f918b27` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-f4f0a1a6-4f3f-4202-8ffb-3e240fa9512b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fdd97a2a-c18e-46f3-a6a0-f1fc37953f7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdd97a2a-c18e-46f3-a6a0-f1fc37953f7e
Content-Type: application/json

--- request body ---
{"handle":"qa-9f24c30920de","displayName":"QA 9f24c30920de","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdd97a2a-c18e-46f3-a6a0-f1fc37953f7e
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
Location: /v1/accounts/qa-9f24c30920de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_10c25a36-a2ba-471c-a04d-3e7aed1388b6","handle":"qa-9f24c30920de","displayName":"QA 9f24c30920de","region":"eu","role":"user","createdAt":"2026-12-17T08:35:47.464754335Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8274037d-ffa0-44af-90e4-33343643d0ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8274037d-ffa0-44af-90e4-33343643d0ca
Content-Type: application/json

--- request body ---
{"handle":"qa-9f24c30920de","password":"****"}

--- response: 200 in 41 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8274037d-ffa0-44af-90e4-33343643d0ca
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_10c25a36-a2ba-471c-a04d-3e7aed1388b6"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-5ff6fae7-4aa3-4a49-9dd3-e35f09f02883

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ff6fae7-4aa3-4a49-9dd3-e35f09f02883
Content-Type: application/json

--- response: 403 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ff6fae7-4aa3-4a49-9dd3-e35f09f02883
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
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-5ff6fae7-4aa3-4a49-9dd3-e35f09f02883"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c0467f90-1280-4c8a-ae45-f0251f918b27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0467f90-1280-4c8a-ae45-f0251f918b27
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c0467f90-1280-4c8a-ae45-f0251f918b27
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
correlation: qa-f4f0a1a6-4f3f-4202-8ffb-3e240fa9512b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4f0a1a6-4f3f-4202-8ffb-3e240fa9512b
Content-Type: application/json

--- request body ---
{"handle":"qa-9f24c30920de","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4f0a1a6-4f3f-4202-8ffb-3e240fa9512b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4f0a1a6-4f3f-4202-8ffb-3e240fa9512b"}
```
