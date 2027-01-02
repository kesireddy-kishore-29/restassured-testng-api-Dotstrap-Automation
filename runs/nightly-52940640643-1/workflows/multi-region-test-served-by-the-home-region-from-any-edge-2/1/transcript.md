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
| 1 | `POST /v1/accounts` | 201 | 437 | `qa-9310287f-2386-43ed-98f0-4a32351b2b2c` |
| 2 | `POST /v1/auth/token` | 200 | 87 | `qa-d2d745dc-3f7e-481b-9217-a5714abf4654` |
| 3 | `GET /v1/accounts/me` | 200 | 80 | `qa-c97d70b6-36dd-44ed-9d17-8f7e176d3c1e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-cf1cd55b-a825-4bd4-9cc9-48b7e049623f` |
| 5 | `POST /v1/auth/token` | 401 | 26 | `qa-7a7cd6a7-2fb0-4aee-a543-5e572a04509b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9310287f-2386-43ed-98f0-4a32351b2b2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9310287f-2386-43ed-98f0-4a32351b2b2c
Content-Type: application/json

--- request body ---
{"handle":"qa-5884578b5b7c","displayName":"QA 5884578b5b7c","password":"****","region":"us"}

--- response: 201 in 437 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-9310287f-2386-43ed-98f0-4a32351b2b2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-5884578b5b7c
X-Served-Region: us
Content-Length: 181

{"id":"acc_b2af3701-127f-4e06-a5fd-ad1079805324","handle":"qa-5884578b5b7c","displayName":"QA 5884578b5b7c","region":"us","role":"user","createdAt":"2026-12-31T09:35:30.890492969Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d2d745dc-3f7e-481b-9217-a5714abf4654

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2d745dc-3f7e-481b-9217-a5714abf4654
Content-Type: application/json

--- request body ---
{"handle":"qa-5884578b5b7c","password":"****"}

--- response: 200 in 87 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2d745dc-3f7e-481b-9217-a5714abf4654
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b2af3701-127f-4e06-a5fd-ad1079805324"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c97d70b6-36dd-44ed-9d17-8f7e176d3c1e

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-c97d70b6-36dd-44ed-9d17-8f7e176d3c1e
Content-Type: application/json

--- response: 200 in 80 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c97d70b6-36dd-44ed-9d17-8f7e176d3c1e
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

{"id":"acc_b2af3701-127f-4e06-a5fd-ad1079805324","handle":"qa-5884578b5b7c","displayName":"QA 5884578b5b7c","region":"us","role":"user","createdAt":"2026-12-31T09:35:30.890492969Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf1cd55b-a825-4bd4-9cc9-48b7e049623f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf1cd55b-a825-4bd4-9cc9-48b7e049623f
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf1cd55b-a825-4bd4-9cc9-48b7e049623f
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
correlation: qa-7a7cd6a7-2fb0-4aee-a543-5e572a04509b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a7cd6a7-2fb0-4aee-a543-5e572a04509b
Content-Type: application/json

--- request body ---
{"handle":"qa-5884578b5b7c","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a7cd6a7-2fb0-4aee-a543-5e572a04509b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a7cd6a7-2fb0-4aee-a543-5e572a04509b"}
```
