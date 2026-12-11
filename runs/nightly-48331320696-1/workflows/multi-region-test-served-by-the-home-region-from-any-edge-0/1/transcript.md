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
| 1 | `POST /v1/accounts` | 201 | 405 | `qa-96a678ea-0371-4bed-b6cb-f5f59b5e2f4e` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-b8463936-9039-4a74-a3dd-1ebc64b10546` |
| 3 | `GET /v1/accounts/me` | 200 | 46 | `qa-ed89850b-4d8e-4e38-a20e-fc18d2cba173` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-33b8c6eb-f43d-4114-b110-ada62e21ef34` |
| 5 | `POST /v1/auth/token` | 401 | 24 | `qa-b93892ba-b416-42cf-9d96-a71dde145fe0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-96a678ea-0371-4bed-b6cb-f5f59b5e2f4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96a678ea-0371-4bed-b6cb-f5f59b5e2f4e
Content-Type: application/json

--- request body ---
{"handle":"qa-e9473b59ffc4","displayName":"QA e9473b59ffc4","password":"****","region":"in"}

--- response: 201 in 405 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-96a678ea-0371-4bed-b6cb-f5f59b5e2f4e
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
Location: /v1/accounts/qa-e9473b59ffc4
X-Served-Region: in
Content-Length: 181

{"id":"acc_5769d702-9cd2-4fd3-ab03-23a9db2016c3","handle":"qa-e9473b59ffc4","displayName":"QA e9473b59ffc4","region":"in","role":"user","createdAt":"2026-12-09T15:03:24.368448751Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b8463936-9039-4a74-a3dd-1ebc64b10546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8463936-9039-4a74-a3dd-1ebc64b10546
Content-Type: application/json

--- request body ---
{"handle":"qa-e9473b59ffc4","password":"****"}

--- response: 200 in 58 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8463936-9039-4a74-a3dd-1ebc64b10546
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5769d702-9cd2-4fd3-ab03-23a9db2016c3"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed89850b-4d8e-4e38-a20e-fc18d2cba173

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-ed89850b-4d8e-4e38-a20e-fc18d2cba173
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed89850b-4d8e-4e38-a20e-fc18d2cba173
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

{"id":"acc_5769d702-9cd2-4fd3-ab03-23a9db2016c3","handle":"qa-e9473b59ffc4","displayName":"QA e9473b59ffc4","region":"in","role":"user","createdAt":"2026-12-09T15:03:24.368448751Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33b8c6eb-f43d-4114-b110-ada62e21ef34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33b8c6eb-f43d-4114-b110-ada62e21ef34
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33b8c6eb-f43d-4114-b110-ada62e21ef34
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
correlation: qa-b93892ba-b416-42cf-9d96-a71dde145fe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b93892ba-b416-42cf-9d96-a71dde145fe0
Content-Type: application/json

--- request body ---
{"handle":"qa-e9473b59ffc4","password":"****"}

--- response: 401 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b93892ba-b416-42cf-9d96-a71dde145fe0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b93892ba-b416-42cf-9d96-a71dde145fe0"}
```
