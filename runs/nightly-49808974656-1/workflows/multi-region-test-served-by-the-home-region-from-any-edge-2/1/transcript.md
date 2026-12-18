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
| 1 | `POST /v1/accounts` | 201 | 491 | `qa-f57592ce-699b-43ad-be57-7d0ddbde0c4d` |
| 2 | `POST /v1/auth/token` | 200 | 68 | `qa-559045d0-7316-48d7-8cab-ef7d3c96f38f` |
| 3 | `GET /v1/accounts/me` | 200 | 66 | `qa-59e625b5-4fc1-4e17-b72e-af6cb00e1636` |
| 4 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-8d0c105e-54d6-4d35-9633-f8a93834ea6e` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-278bd3eb-9849-4a5d-81f9-efbafd53b0d2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f57592ce-699b-43ad-be57-7d0ddbde0c4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f57592ce-699b-43ad-be57-7d0ddbde0c4d
Content-Type: application/json

--- request body ---
{"handle":"qa-d3477e8c09aa","displayName":"QA d3477e8c09aa","password":"****","region":"us"}

--- response: 201 in 491 ms ---
Date: Wed, 16 Dec 2026 13:34:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f57592ce-699b-43ad-be57-7d0ddbde0c4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-d3477e8c09aa
X-Served-Region: us
Content-Length: 181

{"id":"acc_4e6d8748-4cbf-4717-87ad-d325f8e90f82","handle":"qa-d3477e8c09aa","displayName":"QA d3477e8c09aa","region":"us","role":"user","createdAt":"2026-12-16T13:34:39.635016791Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-559045d0-7316-48d7-8cab-ef7d3c96f38f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-559045d0-7316-48d7-8cab-ef7d3c96f38f
Content-Type: application/json

--- request body ---
{"handle":"qa-d3477e8c09aa","password":"****"}

--- response: 200 in 68 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-559045d0-7316-48d7-8cab-ef7d3c96f38f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e6d8748-4cbf-4717-87ad-d325f8e90f82"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-59e625b5-4fc1-4e17-b72e-af6cb00e1636

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-59e625b5-4fc1-4e17-b72e-af6cb00e1636
Content-Type: application/json

--- response: 200 in 66 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-59e625b5-4fc1-4e17-b72e-af6cb00e1636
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

{"id":"acc_4e6d8748-4cbf-4717-87ad-d325f8e90f82","handle":"qa-d3477e8c09aa","displayName":"QA d3477e8c09aa","region":"us","role":"user","createdAt":"2026-12-16T13:34:39.635016791Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d0c105e-54d6-4d35-9633-f8a93834ea6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d0c105e-54d6-4d35-9633-f8a93834ea6e
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d0c105e-54d6-4d35-9633-f8a93834ea6e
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
correlation: qa-278bd3eb-9849-4a5d-81f9-efbafd53b0d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-278bd3eb-9849-4a5d-81f9-efbafd53b0d2
Content-Type: application/json

--- request body ---
{"handle":"qa-d3477e8c09aa","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-278bd3eb-9849-4a5d-81f9-efbafd53b0d2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-278bd3eb-9849-4a5d-81f9-efbafd53b0d2"}
```
