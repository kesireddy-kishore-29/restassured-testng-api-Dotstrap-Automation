# Transcript: Requests are served by the home region, whichever edge they arrive at [EU, us]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[1]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 493 | `qa-47c67162-79b3-434c-9f7e-c6423584a075` |
| 2 | `POST /v1/auth/token` | 200 | 93 | `qa-e36ee6c1-3f11-403b-8bf3-de4e3b0995a3` |
| 3 | `GET /v1/accounts/me` | 200 | 66 | `qa-1c2b59dd-8d69-49c2-bcfc-6339d3811e53` |
| 4 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-145d21b2-3c5e-4c1e-8914-b410af8ec49f` |
| 5 | `POST /v1/auth/token` | 401 | 30 | `qa-0640de68-f83a-4212-b1ef-2a68f6b4f750` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-47c67162-79b3-434c-9f7e-c6423584a075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47c67162-79b3-434c-9f7e-c6423584a075
Content-Type: application/json

--- request body ---
{"handle":"qa-84cfb68dd4d1","displayName":"QA 84cfb68dd4d1","password":"****","region":"eu"}

--- response: 201 in 493 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-47c67162-79b3-434c-9f7e-c6423584a075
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
Location: /v1/accounts/qa-84cfb68dd4d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_acf61e0d-997c-4e91-998d-27716753a8c4","handle":"qa-84cfb68dd4d1","displayName":"QA 84cfb68dd4d1","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.005497720Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e36ee6c1-3f11-403b-8bf3-de4e3b0995a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e36ee6c1-3f11-403b-8bf3-de4e3b0995a3
Content-Type: application/json

--- request body ---
{"handle":"qa-84cfb68dd4d1","password":"****"}

--- response: 200 in 93 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e36ee6c1-3f11-403b-8bf3-de4e3b0995a3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_acf61e0d-997c-4e91-998d-27716753a8c4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1c2b59dd-8d69-49c2-bcfc-6339d3811e53

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-1c2b59dd-8d69-49c2-bcfc-6339d3811e53
Content-Type: application/json

--- response: 200 in 66 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c2b59dd-8d69-49c2-bcfc-6339d3811e53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: us
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_acf61e0d-997c-4e91-998d-27716753a8c4","handle":"qa-84cfb68dd4d1","displayName":"QA 84cfb68dd4d1","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.005497720Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-145d21b2-3c5e-4c1e-8914-b410af8ec49f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-145d21b2-3c5e-4c1e-8914-b410af8ec49f
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-145d21b2-3c5e-4c1e-8914-b410af8ec49f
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
correlation: qa-0640de68-f83a-4212-b1ef-2a68f6b4f750

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0640de68-f83a-4212-b1ef-2a68f6b4f750
Content-Type: application/json

--- request body ---
{"handle":"qa-84cfb68dd4d1","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0640de68-f83a-4212-b1ef-2a68f6b4f750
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0640de68-f83a-4212-b1ef-2a68f6b4f750"}
```
