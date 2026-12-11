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
| 1 | `POST /v1/accounts` | 201 | 355 | `qa-e6b4d5b0-adce-4366-a2fd-e5f3f5f8b43f` |
| 2 | `POST /v1/auth/token` | 200 | 53 | `qa-5c14e571-d5cd-4151-a6ec-bce2634ca4d8` |
| 3 | `GET /v1/accounts/me` | 200 | 45 | `qa-18e79f44-52f3-4bb4-994b-29d16dcfd2c3` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-fcc0be52-7de8-4a74-bf01-d60f4c35b42e` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-dd57939c-2538-499a-b83a-179fb35a7a20` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6b4d5b0-adce-4366-a2fd-e5f3f5f8b43f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6b4d5b0-adce-4366-a2fd-e5f3f5f8b43f
Content-Type: application/json

--- request body ---
{"handle":"qa-371ead5d8fe6","displayName":"QA 371ead5d8fe6","password":"****","region":"in"}

--- response: 201 in 355 ms ---
Date: Fri, 04 Dec 2026 03:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6b4d5b0-adce-4366-a2fd-e5f3f5f8b43f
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
Location: /v1/accounts/qa-371ead5d8fe6
X-Served-Region: in
Content-Length: 181

{"id":"acc_bceea222-b701-484f-bb3d-a01fc407c286","handle":"qa-371ead5d8fe6","displayName":"QA 371ead5d8fe6","region":"in","role":"user","createdAt":"2026-12-04T03:19:43.018364275Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5c14e571-d5cd-4151-a6ec-bce2634ca4d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c14e571-d5cd-4151-a6ec-bce2634ca4d8
Content-Type: application/json

--- request body ---
{"handle":"qa-371ead5d8fe6","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c14e571-d5cd-4151-a6ec-bce2634ca4d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bceea222-b701-484f-bb3d-a01fc407c286"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-18e79f44-52f3-4bb4-994b-29d16dcfd2c3

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-18e79f44-52f3-4bb4-994b-29d16dcfd2c3
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-18e79f44-52f3-4bb4-994b-29d16dcfd2c3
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

{"id":"acc_bceea222-b701-484f-bb3d-a01fc407c286","handle":"qa-371ead5d8fe6","displayName":"QA 371ead5d8fe6","region":"in","role":"user","createdAt":"2026-12-04T03:19:43.018364275Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fcc0be52-7de8-4a74-bf01-d60f4c35b42e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcc0be52-7de8-4a74-bf01-d60f4c35b42e
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fcc0be52-7de8-4a74-bf01-d60f4c35b42e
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
correlation: qa-dd57939c-2538-499a-b83a-179fb35a7a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd57939c-2538-499a-b83a-179fb35a7a20
Content-Type: application/json

--- request body ---
{"handle":"qa-371ead5d8fe6","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd57939c-2538-499a-b83a-179fb35a7a20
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd57939c-2538-499a-b83a-179fb35a7a20"}
```
