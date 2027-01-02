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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-171c5a7d-fd06-4b9a-9ab5-784d51828f62` |
| 2 | `POST /v1/auth/token` | 200 | 92 | `qa-21f6347d-2e73-4499-9469-bc9a688dfb38` |
| 3 | `GET /v1/accounts/me` | 200 | 102 | `qa-8daa4806-34e6-466e-b8d0-8548e15435c0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-8086eb30-2412-4d81-aa6b-eaa366162c1f` |
| 5 | `POST /v1/auth/token` | 401 | 48 | `qa-59024887-b778-4397-9f44-998ffa22cfaa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-171c5a7d-fd06-4b9a-9ab5-784d51828f62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171c5a7d-fd06-4b9a-9ab5-784d51828f62
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5789cd4fa7","displayName":"QA 6c5789cd4fa7","password":"****","region":"in"}

--- response: 201 in 484 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-171c5a7d-fd06-4b9a-9ab5-784d51828f62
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
Location: /v1/accounts/qa-6c5789cd4fa7
X-Served-Region: in
Content-Length: 181

{"id":"acc_b24f2fdb-7ad6-474c-877c-2918c3566b33","handle":"qa-6c5789cd4fa7","displayName":"QA 6c5789cd4fa7","region":"in","role":"user","createdAt":"2026-12-26T08:47:52.901149390Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-21f6347d-2e73-4499-9469-bc9a688dfb38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21f6347d-2e73-4499-9469-bc9a688dfb38
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5789cd4fa7","password":"****"}

--- response: 200 in 92 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-21f6347d-2e73-4499-9469-bc9a688dfb38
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b24f2fdb-7ad6-474c-877c-2918c3566b33"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8daa4806-34e6-466e-b8d0-8548e15435c0

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-8daa4806-34e6-466e-b8d0-8548e15435c0
Content-Type: application/json

--- response: 200 in 102 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8daa4806-34e6-466e-b8d0-8548e15435c0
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

{"id":"acc_b24f2fdb-7ad6-474c-877c-2918c3566b33","handle":"qa-6c5789cd4fa7","displayName":"QA 6c5789cd4fa7","region":"in","role":"user","createdAt":"2026-12-26T08:47:52.901149390Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8086eb30-2412-4d81-aa6b-eaa366162c1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8086eb30-2412-4d81-aa6b-eaa366162c1f
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8086eb30-2412-4d81-aa6b-eaa366162c1f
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
correlation: qa-59024887-b778-4397-9f44-998ffa22cfaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59024887-b778-4397-9f44-998ffa22cfaa
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5789cd4fa7","password":"****"}

--- response: 401 in 48 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59024887-b778-4397-9f44-998ffa22cfaa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-59024887-b778-4397-9f44-998ffa22cfaa"}
```
