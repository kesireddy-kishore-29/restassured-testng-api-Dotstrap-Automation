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
| 1 | `POST /v1/accounts` | 201 | 342 | `qa-9b514cda-875a-4c80-bae8-740bd86ce660` |
| 2 | `POST /v1/auth/token` | 200 | 37 | `qa-cfe20c6c-c88b-498a-b0a5-1b7d3db6a65d` |
| 3 | `GET /v1/accounts/me` | 200 | 50 | `qa-63055eb0-c935-4377-97a2-84edd2cb6877` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-fb99ad5a-1f27-4b56-9d9c-e9b30af91154` |
| 5 | `POST /v1/auth/token` | 401 | 22 | `qa-1d6a546c-1f0a-4a53-a6b0-87d027678024` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9b514cda-875a-4c80-bae8-740bd86ce660

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b514cda-875a-4c80-bae8-740bd86ce660
Content-Type: application/json

--- request body ---
{"handle":"qa-ab5f02c35fdd","displayName":"QA ab5f02c35fdd","password":"****","region":"in"}

--- response: 201 in 342 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b514cda-875a-4c80-bae8-740bd86ce660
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
Location: /v1/accounts/qa-ab5f02c35fdd
X-Served-Region: in
Content-Length: 181

{"id":"acc_ebce415c-b3f3-4af2-86c9-c1770427edd3","handle":"qa-ab5f02c35fdd","displayName":"QA ab5f02c35fdd","region":"in","role":"user","createdAt":"2026-12-28T09:57:14.561997912Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-cfe20c6c-c88b-498a-b0a5-1b7d3db6a65d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfe20c6c-c88b-498a-b0a5-1b7d3db6a65d
Content-Type: application/json

--- request body ---
{"handle":"qa-ab5f02c35fdd","password":"****"}

--- response: 200 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfe20c6c-c88b-498a-b0a5-1b7d3db6a65d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebce415c-b3f3-4af2-86c9-c1770427edd3"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-63055eb0-c935-4377-97a2-84edd2cb6877

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-63055eb0-c935-4377-97a2-84edd2cb6877
Content-Type: application/json

--- response: 200 in 50 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-63055eb0-c935-4377-97a2-84edd2cb6877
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

{"id":"acc_ebce415c-b3f3-4af2-86c9-c1770427edd3","handle":"qa-ab5f02c35fdd","displayName":"QA ab5f02c35fdd","region":"in","role":"user","createdAt":"2026-12-28T09:57:14.561997912Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fb99ad5a-1f27-4b56-9d9c-e9b30af91154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb99ad5a-1f27-4b56-9d9c-e9b30af91154
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fb99ad5a-1f27-4b56-9d9c-e9b30af91154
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
correlation: qa-1d6a546c-1f0a-4a53-a6b0-87d027678024

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d6a546c-1f0a-4a53-a6b0-87d027678024
Content-Type: application/json

--- request body ---
{"handle":"qa-ab5f02c35fdd","password":"****"}

--- response: 401 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d6a546c-1f0a-4a53-a6b0-87d027678024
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1d6a546c-1f0a-4a53-a6b0-87d027678024"}
```
