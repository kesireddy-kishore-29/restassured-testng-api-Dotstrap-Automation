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
| 1 | `POST /v1/accounts` | 201 | 425 | `qa-e46b0eee-3a23-4480-8dc2-e8e821c82317` |
| 2 | `POST /v1/auth/token` | 200 | 62 | `qa-782299ff-0869-4a59-a99a-6ae59e57b0e9` |
| 3 | `GET /v1/accounts/me` | 200 | 62 | `qa-e77fe1b4-d2ea-490b-beff-9cf0d1eab6e2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-dd34b0cf-35a1-42db-b0f4-50a7039e6ede` |
| 5 | `POST /v1/auth/token` | 401 | 32 | `qa-39a567d7-2437-4c4d-84f9-bfbaed1c5584` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e46b0eee-3a23-4480-8dc2-e8e821c82317

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e46b0eee-3a23-4480-8dc2-e8e821c82317
Content-Type: application/json

--- request body ---
{"handle":"qa-8ec7683ed2d9","displayName":"QA 8ec7683ed2d9","password":"****","region":"in"}

--- response: 201 in 425 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e46b0eee-3a23-4480-8dc2-e8e821c82317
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
Location: /v1/accounts/qa-8ec7683ed2d9
X-Served-Region: in
Content-Length: 181

{"id":"acc_7f677213-7160-4ada-82a6-17f5216f1502","handle":"qa-8ec7683ed2d9","displayName":"QA 8ec7683ed2d9","region":"in","role":"user","createdAt":"2026-12-17T08:35:49.099627286Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-782299ff-0869-4a59-a99a-6ae59e57b0e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-782299ff-0869-4a59-a99a-6ae59e57b0e9
Content-Type: application/json

--- request body ---
{"handle":"qa-8ec7683ed2d9","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-782299ff-0869-4a59-a99a-6ae59e57b0e9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7f677213-7160-4ada-82a6-17f5216f1502"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-e77fe1b4-d2ea-490b-beff-9cf0d1eab6e2

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-e77fe1b4-d2ea-490b-beff-9cf0d1eab6e2
Content-Type: application/json

--- response: 200 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e77fe1b4-d2ea-490b-beff-9cf0d1eab6e2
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

{"id":"acc_7f677213-7160-4ada-82a6-17f5216f1502","handle":"qa-8ec7683ed2d9","displayName":"QA 8ec7683ed2d9","region":"in","role":"user","createdAt":"2026-12-17T08:35:49.099627286Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd34b0cf-35a1-42db-b0f4-50a7039e6ede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd34b0cf-35a1-42db-b0f4-50a7039e6ede
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd34b0cf-35a1-42db-b0f4-50a7039e6ede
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
correlation: qa-39a567d7-2437-4c4d-84f9-bfbaed1c5584

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39a567d7-2437-4c4d-84f9-bfbaed1c5584
Content-Type: application/json

--- request body ---
{"handle":"qa-8ec7683ed2d9","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39a567d7-2437-4c4d-84f9-bfbaed1c5584
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-39a567d7-2437-4c4d-84f9-bfbaed1c5584"}
```
