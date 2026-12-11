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
| 1 | `POST /v1/accounts` | 201 | 447 | `qa-57682e1c-d8fd-40c1-afaa-728140896647` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-939f6a1d-8da8-4521-906a-697facb3a410` |
| 3 | `GET /v1/accounts/me` | 200 | 51 | `qa-ade40964-8fdf-4738-a38c-03664faf657a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 53 | `qa-cad4179f-75da-4e49-a8ea-7b87d891a64d` |
| 5 | `POST /v1/auth/token` | 401 | 32 | `qa-373e275f-5b63-43eb-8211-9a771f4ff684` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57682e1c-d8fd-40c1-afaa-728140896647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57682e1c-d8fd-40c1-afaa-728140896647
Content-Type: application/json

--- request body ---
{"handle":"qa-b4db64becc15","displayName":"QA b4db64becc15","password":"****","region":"eu"}

--- response: 201 in 447 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-57682e1c-d8fd-40c1-afaa-728140896647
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
Location: /v1/accounts/qa-b4db64becc15
X-Served-Region: eu
Content-Length: 181

{"id":"acc_50b6004f-d83e-4abb-8184-3c9aed21ecb8","handle":"qa-b4db64becc15","displayName":"QA b4db64becc15","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.839586834Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-939f6a1d-8da8-4521-906a-697facb3a410

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-939f6a1d-8da8-4521-906a-697facb3a410
Content-Type: application/json

--- request body ---
{"handle":"qa-b4db64becc15","password":"****"}

--- response: 200 in 58 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-939f6a1d-8da8-4521-906a-697facb3a410
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_50b6004f-d83e-4abb-8184-3c9aed21ecb8"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ade40964-8fdf-4738-a38c-03664faf657a

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-ade40964-8fdf-4738-a38c-03664faf657a
Content-Type: application/json

--- response: 200 in 51 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ade40964-8fdf-4738-a38c-03664faf657a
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

{"id":"acc_50b6004f-d83e-4abb-8184-3c9aed21ecb8","handle":"qa-b4db64becc15","displayName":"QA b4db64becc15","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.839586834Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cad4179f-75da-4e49-a8ea-7b87d891a64d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cad4179f-75da-4e49-a8ea-7b87d891a64d
Content-Type: application/json

--- response: 204 in 53 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cad4179f-75da-4e49-a8ea-7b87d891a64d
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
correlation: qa-373e275f-5b63-43eb-8211-9a771f4ff684

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-373e275f-5b63-43eb-8211-9a771f4ff684
Content-Type: application/json

--- request body ---
{"handle":"qa-b4db64becc15","password":"****"}

--- response: 401 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-373e275f-5b63-43eb-8211-9a771f4ff684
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-373e275f-5b63-43eb-8211-9a771f4ff684"}
```
