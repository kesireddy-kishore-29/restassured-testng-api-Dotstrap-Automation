# Transcript: Requests are served by the home region, whichever edge they arrive at [US, in]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[2]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 494 | `qa-fae1b773-7b02-4729-bf6a-1d12ab81b0af` |
| 2 | `POST /v1/auth/token` | 200 | 67 | `qa-36b39e1a-71b4-4d1b-a870-bda6b7b1d13b` |
| 3 | `GET /v1/accounts/me` | 200 | 95 | `qa-3e7284a8-775d-4332-a638-e14a038c88b9` |
| 4 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-21a7c392-e487-483b-9910-4743643578a7` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-16fe3c63-ee03-4b2c-afc9-7acd796d48ec` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fae1b773-7b02-4729-bf6a-1d12ab81b0af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fae1b773-7b02-4729-bf6a-1d12ab81b0af
Content-Type: application/json

--- request body ---
{"handle":"qa-b80815a6de2f","displayName":"QA b80815a6de2f","password":"****","region":"us"}

--- response: 201 in 494 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fae1b773-7b02-4729-bf6a-1d12ab81b0af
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
Location: /v1/accounts/qa-b80815a6de2f
X-Served-Region: us
Content-Length: 181

{"id":"acc_1237b7a5-68b8-4468-8dcd-e2b1203888ae","handle":"qa-b80815a6de2f","displayName":"QA b80815a6de2f","region":"us","role":"user","createdAt":"2026-12-11T18:22:15.528142111Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-36b39e1a-71b4-4d1b-a870-bda6b7b1d13b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b39e1a-71b4-4d1b-a870-bda6b7b1d13b
Content-Type: application/json

--- request body ---
{"handle":"qa-b80815a6de2f","password":"****"}

--- response: 200 in 67 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-36b39e1a-71b4-4d1b-a870-bda6b7b1d13b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1237b7a5-68b8-4468-8dcd-e2b1203888ae"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3e7284a8-775d-4332-a638-e14a038c88b9

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-3e7284a8-775d-4332-a638-e14a038c88b9
Content-Type: application/json

--- response: 200 in 95 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e7284a8-775d-4332-a638-e14a038c88b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: in
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 181

{"id":"acc_1237b7a5-68b8-4468-8dcd-e2b1203888ae","handle":"qa-b80815a6de2f","displayName":"QA b80815a6de2f","region":"us","role":"user","createdAt":"2026-12-11T18:22:15.528142111Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21a7c392-e487-483b-9910-4743643578a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21a7c392-e487-483b-9910-4743643578a7
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21a7c392-e487-483b-9910-4743643578a7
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
X-Served-Region: us
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-16fe3c63-ee03-4b2c-afc9-7acd796d48ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16fe3c63-ee03-4b2c-afc9-7acd796d48ec
Content-Type: application/json

--- request body ---
{"handle":"qa-b80815a6de2f","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16fe3c63-ee03-4b2c-afc9-7acd796d48ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16fe3c63-ee03-4b2c-afc9-7acd796d48ec"}
```
