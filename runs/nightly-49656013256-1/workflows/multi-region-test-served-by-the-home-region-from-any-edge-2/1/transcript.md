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
| 1 | `POST /v1/accounts` | 201 | 393 | `qa-18c41d29-2d8c-41bc-a75f-99bb1a5a0c23` |
| 2 | `POST /v1/auth/token` | 200 | 66 | `qa-84b8d40d-b2ed-4789-93ef-5a752919df58` |
| 3 | `GET /v1/accounts/me` | 200 | 45 | `qa-6a15f1ab-de13-4538-978f-6b5283ada20a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3a50c691-e7c9-4f24-a964-bea33dfa514d` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-b3590743-5cc5-42af-96bf-c8a424d4d2cb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-18c41d29-2d8c-41bc-a75f-99bb1a5a0c23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18c41d29-2d8c-41bc-a75f-99bb1a5a0c23
Content-Type: application/json

--- request body ---
{"handle":"qa-5bbeab89b928","displayName":"QA 5bbeab89b928","password":"****","region":"us"}

--- response: 201 in 393 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-18c41d29-2d8c-41bc-a75f-99bb1a5a0c23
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
Location: /v1/accounts/qa-5bbeab89b928
X-Served-Region: us
Content-Length: 181

{"id":"acc_67ced501-8e92-47d3-a7e1-3f812a95c3bd","handle":"qa-5bbeab89b928","displayName":"QA 5bbeab89b928","region":"us","role":"user","createdAt":"2026-12-15T21:50:30.508890041Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-84b8d40d-b2ed-4789-93ef-5a752919df58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84b8d40d-b2ed-4789-93ef-5a752919df58
Content-Type: application/json

--- request body ---
{"handle":"qa-5bbeab89b928","password":"****"}

--- response: 200 in 66 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-84b8d40d-b2ed-4789-93ef-5a752919df58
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67ced501-8e92-47d3-a7e1-3f812a95c3bd"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6a15f1ab-de13-4538-978f-6b5283ada20a

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-6a15f1ab-de13-4538-978f-6b5283ada20a
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a15f1ab-de13-4538-978f-6b5283ada20a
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

{"id":"acc_67ced501-8e92-47d3-a7e1-3f812a95c3bd","handle":"qa-5bbeab89b928","displayName":"QA 5bbeab89b928","region":"us","role":"user","createdAt":"2026-12-15T21:50:30.508890041Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a50c691-e7c9-4f24-a964-bea33dfa514d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a50c691-e7c9-4f24-a964-bea33dfa514d
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a50c691-e7c9-4f24-a964-bea33dfa514d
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
correlation: qa-b3590743-5cc5-42af-96bf-c8a424d4d2cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3590743-5cc5-42af-96bf-c8a424d4d2cb
Content-Type: application/json

--- request body ---
{"handle":"qa-5bbeab89b928","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3590743-5cc5-42af-96bf-c8a424d4d2cb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3590743-5cc5-42af-96bf-c8a424d4d2cb"}
```
