# Transcript: Requests are served by the home region, whichever edge they arrive at [IN, eu]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[0]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 560 | `qa-4c3a4591-7c40-4d8e-a30c-38854f5f9278` |
| 2 | `POST /v1/auth/token` | 200 | 110 | `qa-76f23ae4-e45c-4861-b599-d55bb70421b5` |
| 3 | `GET /v1/accounts/me` | 200 | 79 | `qa-86a3e844-3776-41ba-afe1-74fd0e57e021` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-865963d5-9f38-41ff-a7f0-7118d1194193` |
| 5 | `POST /v1/auth/token` | 401 | 44 | `qa-fae9f0a2-b3f9-4c36-a48e-c339d6d241c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4c3a4591-7c40-4d8e-a30c-38854f5f9278

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c3a4591-7c40-4d8e-a30c-38854f5f9278
Content-Type: application/json

--- request body ---
{"handle":"qa-fe603f37e120","displayName":"QA fe603f37e120","password":"****","region":"in"}

--- response: 201 in 560 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c3a4591-7c40-4d8e-a30c-38854f5f9278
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
Location: /v1/accounts/qa-fe603f37e120
X-Served-Region: in
Content-Length: 181

{"id":"acc_8aba8292-9bf4-4280-9f45-275ae9d15e4c","handle":"qa-fe603f37e120","displayName":"QA fe603f37e120","region":"in","role":"user","createdAt":"2026-12-29T09:44:18.561770963Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-76f23ae4-e45c-4861-b599-d55bb70421b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76f23ae4-e45c-4861-b599-d55bb70421b5
Content-Type: application/json

--- request body ---
{"handle":"qa-fe603f37e120","password":"****"}

--- response: 200 in 110 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-76f23ae4-e45c-4861-b599-d55bb70421b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8aba8292-9bf4-4280-9f45-275ae9d15e4c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-86a3e844-3776-41ba-afe1-74fd0e57e021

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-86a3e844-3776-41ba-afe1-74fd0e57e021
Content-Type: application/json

--- response: 200 in 79 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-86a3e844-3776-41ba-afe1-74fd0e57e021
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: eu
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_8aba8292-9bf4-4280-9f45-275ae9d15e4c","handle":"qa-fe603f37e120","displayName":"QA fe603f37e120","region":"in","role":"user","createdAt":"2026-12-29T09:44:18.561770963Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-865963d5-9f38-41ff-a7f0-7118d1194193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-865963d5-9f38-41ff-a7f0-7118d1194193
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-865963d5-9f38-41ff-a7f0-7118d1194193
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
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-fae9f0a2-b3f9-4c36-a48e-c339d6d241c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fae9f0a2-b3f9-4c36-a48e-c339d6d241c4
Content-Type: application/json

--- request body ---
{"handle":"qa-fe603f37e120","password":"****"}

--- response: 401 in 44 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fae9f0a2-b3f9-4c36-a48e-c339d6d241c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fae9f0a2-b3f9-4c36-a48e-c339d6d241c4"}
```
