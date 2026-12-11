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
| 1 | `POST /v1/accounts` | 201 | 355 | `qa-61d4174a-f6c4-43f7-a90d-f8e9a47b2c04` |
| 2 | `POST /v1/auth/token` | 200 | 37 | `qa-f0d45b23-d32a-4a60-9946-dff4bcddcebc` |
| 3 | `GET /v1/accounts/me` | 200 | 62 | `qa-54081b7f-eb26-45b6-a3f1-0d91f5dd69c2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-d6148074-4316-4650-b9ae-c37146e4aafa` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-2e5d8254-8584-4c0e-b6ea-6af6ecfd7cbd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-61d4174a-f6c4-43f7-a90d-f8e9a47b2c04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61d4174a-f6c4-43f7-a90d-f8e9a47b2c04
Content-Type: application/json

--- request body ---
{"handle":"qa-fe9513d3b926","displayName":"QA fe9513d3b926","password":"****","region":"us"}

--- response: 201 in 355 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-61d4174a-f6c4-43f7-a90d-f8e9a47b2c04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-fe9513d3b926
X-Served-Region: us
Content-Length: 181

{"id":"acc_293b91aa-a7cc-4bdc-8b7e-ff6340f8a399","handle":"qa-fe9513d3b926","displayName":"QA fe9513d3b926","region":"us","role":"user","createdAt":"2026-12-03T00:40:39.039880218Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f0d45b23-d32a-4a60-9946-dff4bcddcebc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0d45b23-d32a-4a60-9946-dff4bcddcebc
Content-Type: application/json

--- request body ---
{"handle":"qa-fe9513d3b926","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0d45b23-d32a-4a60-9946-dff4bcddcebc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_293b91aa-a7cc-4bdc-8b7e-ff6340f8a399"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-54081b7f-eb26-45b6-a3f1-0d91f5dd69c2

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-54081b7f-eb26-45b6-a3f1-0d91f5dd69c2
Content-Type: application/json

--- response: 200 in 62 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-54081b7f-eb26-45b6-a3f1-0d91f5dd69c2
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

{"id":"acc_293b91aa-a7cc-4bdc-8b7e-ff6340f8a399","handle":"qa-fe9513d3b926","displayName":"QA fe9513d3b926","region":"us","role":"user","createdAt":"2026-12-03T00:40:39.039880218Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6148074-4316-4650-b9ae-c37146e4aafa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6148074-4316-4650-b9ae-c37146e4aafa
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6148074-4316-4650-b9ae-c37146e4aafa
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
correlation: qa-2e5d8254-8584-4c0e-b6ea-6af6ecfd7cbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e5d8254-8584-4c0e-b6ea-6af6ecfd7cbd
Content-Type: application/json

--- request body ---
{"handle":"qa-fe9513d3b926","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e5d8254-8584-4c0e-b6ea-6af6ecfd7cbd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2e5d8254-8584-4c0e-b6ea-6af6ecfd7cbd"}
```
