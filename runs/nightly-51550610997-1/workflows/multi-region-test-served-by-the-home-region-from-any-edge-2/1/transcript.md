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
| 1 | `POST /v1/accounts` | 201 | 538 | `qa-5e07f4da-fa1a-4e52-96e8-21306d9a6b96` |
| 2 | `POST /v1/auth/token` | 200 | 118 | `qa-449b7995-d020-49d6-91d4-01e16bcb2d54` |
| 3 | `GET /v1/accounts/me` | 200 | 54 | `qa-8ee1999c-8b12-421c-a4dd-87df790ee138` |
| 4 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-b6cea9a7-2b70-4881-b5ad-799a77db3c5a` |
| 5 | `POST /v1/auth/token` | 401 | 63 | `qa-2654c2a6-8f7f-4ca4-97c3-b463fd9ca961` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5e07f4da-fa1a-4e52-96e8-21306d9a6b96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e07f4da-fa1a-4e52-96e8-21306d9a6b96
Content-Type: application/json

--- request body ---
{"handle":"qa-9eae61cf0131","displayName":"QA 9eae61cf0131","password":"****","region":"us"}

--- response: 201 in 538 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e07f4da-fa1a-4e52-96e8-21306d9a6b96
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
Location: /v1/accounts/qa-9eae61cf0131
X-Served-Region: us
Content-Length: 181

{"id":"acc_a6cc0eaa-5455-43b3-834d-cd1a963576a2","handle":"qa-9eae61cf0131","displayName":"QA 9eae61cf0131","region":"us","role":"user","createdAt":"2026-12-24T08:59:13.474960059Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-449b7995-d020-49d6-91d4-01e16bcb2d54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-449b7995-d020-49d6-91d4-01e16bcb2d54
Content-Type: application/json

--- request body ---
{"handle":"qa-9eae61cf0131","password":"****"}

--- response: 200 in 118 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-449b7995-d020-49d6-91d4-01e16bcb2d54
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6cc0eaa-5455-43b3-834d-cd1a963576a2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ee1999c-8b12-421c-a4dd-87df790ee138

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-8ee1999c-8b12-421c-a4dd-87df790ee138
Content-Type: application/json

--- response: 200 in 54 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ee1999c-8b12-421c-a4dd-87df790ee138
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

{"id":"acc_a6cc0eaa-5455-43b3-834d-cd1a963576a2","handle":"qa-9eae61cf0131","displayName":"QA 9eae61cf0131","region":"us","role":"user","createdAt":"2026-12-24T08:59:13.474960059Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b6cea9a7-2b70-4881-b5ad-799a77db3c5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6cea9a7-2b70-4881-b5ad-799a77db3c5a
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b6cea9a7-2b70-4881-b5ad-799a77db3c5a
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
correlation: qa-2654c2a6-8f7f-4ca4-97c3-b463fd9ca961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2654c2a6-8f7f-4ca4-97c3-b463fd9ca961
Content-Type: application/json

--- request body ---
{"handle":"qa-9eae61cf0131","password":"****"}

--- response: 401 in 63 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2654c2a6-8f7f-4ca4-97c3-b463fd9ca961
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2654c2a6-8f7f-4ca4-97c3-b463fd9ca961"}
```
