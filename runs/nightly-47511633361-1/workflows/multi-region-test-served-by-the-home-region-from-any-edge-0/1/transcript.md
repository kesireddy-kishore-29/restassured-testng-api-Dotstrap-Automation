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
| 1 | `POST /v1/accounts` | 201 | 386 | `qa-03854db9-eaba-4174-8c57-0fab6644bb78` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-de56aa86-08bf-4140-b1bf-635738dd2111` |
| 3 | `GET /v1/accounts/me` | 200 | 38 | `qa-dcfac960-3404-4b74-8bef-5900d5157c00` |
| 4 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-3290695c-b2e4-4058-b53f-ea1f6a093b6b` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-1c6226c6-2fd1-44eb-abe9-f748ce491195` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-03854db9-eaba-4174-8c57-0fab6644bb78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03854db9-eaba-4174-8c57-0fab6644bb78
Content-Type: application/json

--- request body ---
{"handle":"qa-11d08b9393d3","displayName":"QA 11d08b9393d3","password":"****","region":"in"}

--- response: 201 in 386 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-03854db9-eaba-4174-8c57-0fab6644bb78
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
Location: /v1/accounts/qa-11d08b9393d3
X-Served-Region: in
Content-Length: 181

{"id":"acc_1510df96-a70c-49da-912e-40e0bb4dfa80","handle":"qa-11d08b9393d3","displayName":"QA 11d08b9393d3","region":"in","role":"user","createdAt":"2026-12-05T10:53:37.331940707Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-de56aa86-08bf-4140-b1bf-635738dd2111

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de56aa86-08bf-4140-b1bf-635738dd2111
Content-Type: application/json

--- request body ---
{"handle":"qa-11d08b9393d3","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-de56aa86-08bf-4140-b1bf-635738dd2111
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1510df96-a70c-49da-912e-40e0bb4dfa80"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-dcfac960-3404-4b74-8bef-5900d5157c00

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-dcfac960-3404-4b74-8bef-5900d5157c00
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcfac960-3404-4b74-8bef-5900d5157c00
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

{"id":"acc_1510df96-a70c-49da-912e-40e0bb4dfa80","handle":"qa-11d08b9393d3","displayName":"QA 11d08b9393d3","region":"in","role":"user","createdAt":"2026-12-05T10:53:37.331940707Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3290695c-b2e4-4058-b53f-ea1f6a093b6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3290695c-b2e4-4058-b53f-ea1f6a093b6b
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3290695c-b2e4-4058-b53f-ea1f6a093b6b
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
correlation: qa-1c6226c6-2fd1-44eb-abe9-f748ce491195

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c6226c6-2fd1-44eb-abe9-f748ce491195
Content-Type: application/json

--- request body ---
{"handle":"qa-11d08b9393d3","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c6226c6-2fd1-44eb-abe9-f748ce491195
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c6226c6-2fd1-44eb-abe9-f748ce491195"}
```
