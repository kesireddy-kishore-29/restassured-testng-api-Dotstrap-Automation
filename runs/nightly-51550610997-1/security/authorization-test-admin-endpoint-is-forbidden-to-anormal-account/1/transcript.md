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
| 1 | `POST /v1/accounts` | 201 | 309 | `qa-435c7b55-fd9a-423b-b089-0b61d46af4d6` |
| 2 | `POST /v1/auth/token` | 200 | 43 | `qa-e10a2b50-d907-4fe1-991e-68511072b9f2` |
| 3 | `GET /v1/admin/stats` | 403 | 50 | `qa-2e374aa7-1136-451e-ab9c-9c3a6aa9fff0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-2c3a0781-4058-40e0-96a7-8bdd674484c8` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-612918d7-2d69-45d0-8695-d2191b180a37` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-435c7b55-fd9a-423b-b089-0b61d46af4d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-435c7b55-fd9a-423b-b089-0b61d46af4d6
Content-Type: application/json

--- request body ---
{"handle":"qa-594871ce99fd","displayName":"QA 594871ce99fd","password":"****","region":"eu"}

--- response: 201 in 309 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-435c7b55-fd9a-423b-b089-0b61d46af4d6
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
Location: /v1/accounts/qa-594871ce99fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40cd1e42-680b-470d-a9f5-b05ec1c87644","handle":"qa-594871ce99fd","displayName":"QA 594871ce99fd","region":"eu","role":"user","createdAt":"2026-12-24T08:59:18.225861074Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e10a2b50-d907-4fe1-991e-68511072b9f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e10a2b50-d907-4fe1-991e-68511072b9f2
Content-Type: application/json

--- request body ---
{"handle":"qa-594871ce99fd","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e10a2b50-d907-4fe1-991e-68511072b9f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40cd1e42-680b-470d-a9f5-b05ec1c87644"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-2e374aa7-1136-451e-ab9c-9c3a6aa9fff0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e374aa7-1136-451e-ab9c-9c3a6aa9fff0
Content-Type: application/json

--- response: 403 in 50 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e374aa7-1136-451e-ab9c-9c3a6aa9fff0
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-2e374aa7-1136-451e-ab9c-9c3a6aa9fff0"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c3a0781-4058-40e0-96a7-8bdd674484c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c3a0781-4058-40e0-96a7-8bdd674484c8
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c3a0781-4058-40e0-96a7-8bdd674484c8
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
correlation: qa-612918d7-2d69-45d0-8695-d2191b180a37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-612918d7-2d69-45d0-8695-d2191b180a37
Content-Type: application/json

--- request body ---
{"handle":"qa-594871ce99fd","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-612918d7-2d69-45d0-8695-d2191b180a37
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-612918d7-2d69-45d0-8695-d2191b180a37"}
```
