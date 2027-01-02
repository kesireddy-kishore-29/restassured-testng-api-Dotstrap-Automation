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
| 1 | `POST /v1/accounts` | 201 | 402 | `qa-fee613d7-67d9-45fc-ac99-3431ea539df2` |
| 2 | `POST /v1/auth/token` | 200 | 32 | `qa-3fb5dac3-64ad-47d5-9dfe-0b2de3ed6392` |
| 3 | `GET /v1/accounts/me` | 200 | 46 | `qa-2714e35b-54f0-4f4e-ad65-e7913fb5882e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-904306c5-b0d9-4619-99d8-09e8a433f3ca` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-611e25c4-bded-467e-a902-f4e4fb24be86` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fee613d7-67d9-45fc-ac99-3431ea539df2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fee613d7-67d9-45fc-ac99-3431ea539df2
Content-Type: application/json

--- request body ---
{"handle":"qa-8607f9cc813c","displayName":"QA 8607f9cc813c","password":"****","region":"in"}

--- response: 201 in 402 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-fee613d7-67d9-45fc-ac99-3431ea539df2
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
Location: /v1/accounts/qa-8607f9cc813c
X-Served-Region: in
Content-Length: 181

{"id":"acc_c10f643d-6e4a-48de-9205-5516568fea18","handle":"qa-8607f9cc813c","displayName":"QA 8607f9cc813c","region":"in","role":"user","createdAt":"2026-12-30T09:31:14.967084212Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3fb5dac3-64ad-47d5-9dfe-0b2de3ed6392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fb5dac3-64ad-47d5-9dfe-0b2de3ed6392
Content-Type: application/json

--- request body ---
{"handle":"qa-8607f9cc813c","password":"****"}

--- response: 200 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fb5dac3-64ad-47d5-9dfe-0b2de3ed6392
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c10f643d-6e4a-48de-9205-5516568fea18"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-2714e35b-54f0-4f4e-ad65-e7913fb5882e

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-2714e35b-54f0-4f4e-ad65-e7913fb5882e
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2714e35b-54f0-4f4e-ad65-e7913fb5882e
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

{"id":"acc_c10f643d-6e4a-48de-9205-5516568fea18","handle":"qa-8607f9cc813c","displayName":"QA 8607f9cc813c","region":"in","role":"user","createdAt":"2026-12-30T09:31:14.967084212Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-904306c5-b0d9-4619-99d8-09e8a433f3ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-904306c5-b0d9-4619-99d8-09e8a433f3ca
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-904306c5-b0d9-4619-99d8-09e8a433f3ca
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
correlation: qa-611e25c4-bded-467e-a902-f4e4fb24be86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-611e25c4-bded-467e-a902-f4e4fb24be86
Content-Type: application/json

--- request body ---
{"handle":"qa-8607f9cc813c","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-611e25c4-bded-467e-a902-f4e4fb24be86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-611e25c4-bded-467e-a902-f4e4fb24be86"}
```
