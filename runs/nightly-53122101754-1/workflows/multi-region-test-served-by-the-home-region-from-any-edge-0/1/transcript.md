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
| 1 | `POST /v1/accounts` | 201 | 411 | `qa-76ede27c-7959-4cdc-ab1c-3d736510a1d9` |
| 2 | `POST /v1/auth/token` | 200 | 130 | `qa-b089b893-b5e1-4ad4-b701-79f7396ce517` |
| 3 | `GET /v1/accounts/me` | 200 | 37 | `qa-bd74c9b8-6d59-4ff7-ab39-7e4f52fb611a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-72579219-55ec-4401-af9a-872590592481` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-9e1c3d90-fd2d-468f-a021-1e85663ee6e0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-76ede27c-7959-4cdc-ab1c-3d736510a1d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76ede27c-7959-4cdc-ab1c-3d736510a1d9
Content-Type: application/json

--- request body ---
{"handle":"qa-818e3d97ed4c","displayName":"QA 818e3d97ed4c","password":"****","region":"in"}

--- response: 201 in 411 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-76ede27c-7959-4cdc-ab1c-3d736510a1d9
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
Location: /v1/accounts/qa-818e3d97ed4c
X-Served-Region: in
Content-Length: 181

{"id":"acc_f57f17dd-6bc2-46fd-8a2a-53a007bff26a","handle":"qa-818e3d97ed4c","displayName":"QA 818e3d97ed4c","region":"in","role":"user","createdAt":"2027-01-01T09:55:08.272988853Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b089b893-b5e1-4ad4-b701-79f7396ce517

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b089b893-b5e1-4ad4-b701-79f7396ce517
Content-Type: application/json

--- request body ---
{"handle":"qa-818e3d97ed4c","password":"****"}

--- response: 200 in 130 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b089b893-b5e1-4ad4-b701-79f7396ce517
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f57f17dd-6bc2-46fd-8a2a-53a007bff26a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-bd74c9b8-6d59-4ff7-ab39-7e4f52fb611a

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-bd74c9b8-6d59-4ff7-ab39-7e4f52fb611a
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd74c9b8-6d59-4ff7-ab39-7e4f52fb611a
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

{"id":"acc_f57f17dd-6bc2-46fd-8a2a-53a007bff26a","handle":"qa-818e3d97ed4c","displayName":"QA 818e3d97ed4c","region":"in","role":"user","createdAt":"2027-01-01T09:55:08.272988853Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72579219-55ec-4401-af9a-872590592481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72579219-55ec-4401-af9a-872590592481
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72579219-55ec-4401-af9a-872590592481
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
correlation: qa-9e1c3d90-fd2d-468f-a021-1e85663ee6e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e1c3d90-fd2d-468f-a021-1e85663ee6e0
Content-Type: application/json

--- request body ---
{"handle":"qa-818e3d97ed4c","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e1c3d90-fd2d-468f-a021-1e85663ee6e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e1c3d90-fd2d-468f-a021-1e85663ee6e0"}
```
