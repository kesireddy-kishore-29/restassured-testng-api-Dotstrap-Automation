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
| 1 | `POST /v1/accounts` | 201 | 448 | `qa-e3f95e31-4d32-4e40-9098-9f685a839d1e` |
| 2 | `POST /v1/auth/token` | 200 | 61 | `qa-25bb89aa-2f6e-4c63-9222-a5979d5fe68f` |
| 3 | `GET /v1/accounts/me` | 200 | 52 | `qa-e4fadf9a-1ffa-4263-b543-312e9334d883` |
| 4 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-c025d226-586c-418e-8270-6b225ee84aee` |
| 5 | `POST /v1/auth/token` | 401 | 28 | `qa-23361ffc-f523-435b-a5fb-0123a6eae1ee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e3f95e31-4d32-4e40-9098-9f685a839d1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3f95e31-4d32-4e40-9098-9f685a839d1e
Content-Type: application/json

--- request body ---
{"handle":"qa-b9bb1cd8774e","displayName":"QA b9bb1cd8774e","password":"****","region":"in"}

--- response: 201 in 448 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3f95e31-4d32-4e40-9098-9f685a839d1e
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
Location: /v1/accounts/qa-b9bb1cd8774e
X-Served-Region: in
Content-Length: 181

{"id":"acc_8a53d700-0088-4ba0-b2e3-a855be055ea6","handle":"qa-b9bb1cd8774e","displayName":"QA b9bb1cd8774e","region":"in","role":"user","createdAt":"2026-12-07T11:44:49.849997923Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-25bb89aa-2f6e-4c63-9222-a5979d5fe68f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25bb89aa-2f6e-4c63-9222-a5979d5fe68f
Content-Type: application/json

--- request body ---
{"handle":"qa-b9bb1cd8774e","password":"****"}

--- response: 200 in 61 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-25bb89aa-2f6e-4c63-9222-a5979d5fe68f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a53d700-0088-4ba0-b2e3-a855be055ea6"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4fadf9a-1ffa-4263-b543-312e9334d883

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-e4fadf9a-1ffa-4263-b543-312e9334d883
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4fadf9a-1ffa-4263-b543-312e9334d883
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

{"id":"acc_8a53d700-0088-4ba0-b2e3-a855be055ea6","handle":"qa-b9bb1cd8774e","displayName":"QA b9bb1cd8774e","region":"in","role":"user","createdAt":"2026-12-07T11:44:49.849997923Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c025d226-586c-418e-8270-6b225ee84aee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c025d226-586c-418e-8270-6b225ee84aee
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c025d226-586c-418e-8270-6b225ee84aee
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
correlation: qa-23361ffc-f523-435b-a5fb-0123a6eae1ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23361ffc-f523-435b-a5fb-0123a6eae1ee
Content-Type: application/json

--- request body ---
{"handle":"qa-b9bb1cd8774e","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23361ffc-f523-435b-a5fb-0123a6eae1ee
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23361ffc-f523-435b-a5fb-0123a6eae1ee"}
```
