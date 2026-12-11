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
| 1 | `POST /v1/accounts` | 201 | 381 | `qa-0310c26b-aad1-4b10-ba85-5add96be131f` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-7f539209-363f-40fb-906a-934bd550d3e0` |
| 3 | `GET /v1/accounts/me` | 200 | 45 | `qa-6179f6bf-b579-4d8e-ab8e-fac9c5ab9f35` |
| 4 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-9254f90e-ad07-4b1e-b47a-515b39f697e0` |
| 5 | `POST /v1/auth/token` | 401 | 20 | `qa-89129194-0e4e-4696-ad3f-a1584df7f035` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0310c26b-aad1-4b10-ba85-5add96be131f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0310c26b-aad1-4b10-ba85-5add96be131f
Content-Type: application/json

--- request body ---
{"handle":"qa-b2f18c2b376f","displayName":"QA b2f18c2b376f","password":"****","region":"in"}

--- response: 201 in 381 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-0310c26b-aad1-4b10-ba85-5add96be131f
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
Location: /v1/accounts/qa-b2f18c2b376f
X-Served-Region: in
Content-Length: 181

{"id":"acc_be277c39-2277-4c0c-98d0-1afdfd08a09d","handle":"qa-b2f18c2b376f","displayName":"QA b2f18c2b376f","region":"in","role":"user","createdAt":"2026-12-06T10:32:55.618254774Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7f539209-363f-40fb-906a-934bd550d3e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f539209-363f-40fb-906a-934bd550d3e0
Content-Type: application/json

--- request body ---
{"handle":"qa-b2f18c2b376f","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f539209-363f-40fb-906a-934bd550d3e0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be277c39-2277-4c0c-98d0-1afdfd08a09d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6179f6bf-b579-4d8e-ab8e-fac9c5ab9f35

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-6179f6bf-b579-4d8e-ab8e-fac9c5ab9f35
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6179f6bf-b579-4d8e-ab8e-fac9c5ab9f35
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

{"id":"acc_be277c39-2277-4c0c-98d0-1afdfd08a09d","handle":"qa-b2f18c2b376f","displayName":"QA b2f18c2b376f","region":"in","role":"user","createdAt":"2026-12-06T10:32:55.618254774Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9254f90e-ad07-4b1e-b47a-515b39f697e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9254f90e-ad07-4b1e-b47a-515b39f697e0
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9254f90e-ad07-4b1e-b47a-515b39f697e0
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
correlation: qa-89129194-0e4e-4696-ad3f-a1584df7f035

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89129194-0e4e-4696-ad3f-a1584df7f035
Content-Type: application/json

--- request body ---
{"handle":"qa-b2f18c2b376f","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89129194-0e4e-4696-ad3f-a1584df7f035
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89129194-0e4e-4696-ad3f-a1584df7f035"}
```
