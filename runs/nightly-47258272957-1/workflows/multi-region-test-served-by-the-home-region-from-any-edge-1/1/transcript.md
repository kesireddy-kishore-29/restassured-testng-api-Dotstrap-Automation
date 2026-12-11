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
| 1 | `POST /v1/accounts` | 201 | 352 | `qa-c4f2e9d5-e89b-4092-9a48-958af7c01855` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-cb471532-9d30-44c9-947a-1107e7c07834` |
| 3 | `GET /v1/accounts/me` | 200 | 54 | `qa-829f10fe-dc79-40e5-8bce-80d71c00489f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-46c84f9e-0fb1-46c2-ae7a-b38cf026acbf` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-265f7a3b-a3ef-43f4-8090-89fea40910b5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c4f2e9d5-e89b-4092-9a48-958af7c01855

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4f2e9d5-e89b-4092-9a48-958af7c01855
Content-Type: application/json

--- request body ---
{"handle":"qa-082bd5e5257d","displayName":"QA 082bd5e5257d","password":"****","region":"eu"}

--- response: 201 in 352 ms ---
Date: Fri, 04 Dec 2026 03:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4f2e9d5-e89b-4092-9a48-958af7c01855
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
Location: /v1/accounts/qa-082bd5e5257d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be6c6804-b132-440c-a960-fb0a23287486","handle":"qa-082bd5e5257d","displayName":"QA 082bd5e5257d","region":"eu","role":"user","createdAt":"2026-12-04T03:19:43.022082969Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-cb471532-9d30-44c9-947a-1107e7c07834

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb471532-9d30-44c9-947a-1107e7c07834
Content-Type: application/json

--- request body ---
{"handle":"qa-082bd5e5257d","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb471532-9d30-44c9-947a-1107e7c07834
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be6c6804-b132-440c-a960-fb0a23287486"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-829f10fe-dc79-40e5-8bce-80d71c00489f

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-829f10fe-dc79-40e5-8bce-80d71c00489f
Content-Type: application/json

--- response: 200 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-829f10fe-dc79-40e5-8bce-80d71c00489f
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

{"id":"acc_be6c6804-b132-440c-a960-fb0a23287486","handle":"qa-082bd5e5257d","displayName":"QA 082bd5e5257d","region":"eu","role":"user","createdAt":"2026-12-04T03:19:43.022082969Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46c84f9e-0fb1-46c2-ae7a-b38cf026acbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46c84f9e-0fb1-46c2-ae7a-b38cf026acbf
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46c84f9e-0fb1-46c2-ae7a-b38cf026acbf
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
correlation: qa-265f7a3b-a3ef-43f4-8090-89fea40910b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-265f7a3b-a3ef-43f4-8090-89fea40910b5
Content-Type: application/json

--- request body ---
{"handle":"qa-082bd5e5257d","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-265f7a3b-a3ef-43f4-8090-89fea40910b5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-265f7a3b-a3ef-43f4-8090-89fea40910b5"}
```
