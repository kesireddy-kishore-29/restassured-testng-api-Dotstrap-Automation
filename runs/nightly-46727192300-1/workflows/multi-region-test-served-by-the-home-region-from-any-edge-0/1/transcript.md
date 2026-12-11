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
| 1 | `POST /v1/accounts` | 201 | 348 | `qa-e9af96aa-0130-4333-b60d-0de0bd96c179` |
| 2 | `POST /v1/auth/token` | 200 | 52 | `qa-d34a9a48-9abe-40cd-b995-fdadec58492a` |
| 3 | `GET /v1/accounts/me` | 200 | 61 | `qa-0f3eefab-2cd5-489b-aa3b-769f670f75e6` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-626c1f76-5bf2-4bbe-a6a6-9bf844d94362` |
| 5 | `POST /v1/auth/token` | 401 | 17 | `qa-9170cb8c-b880-4f3e-9ccb-04a9ab9a77f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e9af96aa-0130-4333-b60d-0de0bd96c179

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9af96aa-0130-4333-b60d-0de0bd96c179
Content-Type: application/json

--- request body ---
{"handle":"qa-1851f7a0bdff","displayName":"QA 1851f7a0bdff","password":"****","region":"in"}

--- response: 201 in 348 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9af96aa-0130-4333-b60d-0de0bd96c179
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
Location: /v1/accounts/qa-1851f7a0bdff
X-Served-Region: in
Content-Length: 181

{"id":"acc_b820a33f-1c52-4a03-99e4-9a0e5cae54bf","handle":"qa-1851f7a0bdff","displayName":"QA 1851f7a0bdff","region":"in","role":"user","createdAt":"2026-12-01T19:31:32.565047923Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d34a9a48-9abe-40cd-b995-fdadec58492a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d34a9a48-9abe-40cd-b995-fdadec58492a
Content-Type: application/json

--- request body ---
{"handle":"qa-1851f7a0bdff","password":"****"}

--- response: 200 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d34a9a48-9abe-40cd-b995-fdadec58492a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b820a33f-1c52-4a03-99e4-9a0e5cae54bf"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f3eefab-2cd5-489b-aa3b-769f670f75e6

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-0f3eefab-2cd5-489b-aa3b-769f670f75e6
Content-Type: application/json

--- response: 200 in 61 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f3eefab-2cd5-489b-aa3b-769f670f75e6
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

{"id":"acc_b820a33f-1c52-4a03-99e4-9a0e5cae54bf","handle":"qa-1851f7a0bdff","displayName":"QA 1851f7a0bdff","region":"in","role":"user","createdAt":"2026-12-01T19:31:32.565047923Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-626c1f76-5bf2-4bbe-a6a6-9bf844d94362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-626c1f76-5bf2-4bbe-a6a6-9bf844d94362
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-626c1f76-5bf2-4bbe-a6a6-9bf844d94362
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
correlation: qa-9170cb8c-b880-4f3e-9ccb-04a9ab9a77f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9170cb8c-b880-4f3e-9ccb-04a9ab9a77f6
Content-Type: application/json

--- request body ---
{"handle":"qa-1851f7a0bdff","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9170cb8c-b880-4f3e-9ccb-04a9ab9a77f6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9170cb8c-b880-4f3e-9ccb-04a9ab9a77f6"}
```
