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
| 1 | `POST /v1/accounts` | 201 | 540 | `qa-51f5e25e-5c6f-485a-9c74-b8a7f7f6607f` |
| 2 | `POST /v1/auth/token` | 200 | 67 | `qa-e02db40c-3399-496b-9056-65de14634a20` |
| 3 | `GET /v1/accounts/me` | 200 | 68 | `qa-b89cdb2f-70d4-4f5f-900d-4f70b0ade1b2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-7791804c-7c67-440b-a06d-9a6891bfe9fd` |
| 5 | `POST /v1/auth/token` | 401 | 48 | `qa-d4e59c80-8e2d-42a1-af93-151e1bda406f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-51f5e25e-5c6f-485a-9c74-b8a7f7f6607f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51f5e25e-5c6f-485a-9c74-b8a7f7f6607f
Content-Type: application/json

--- request body ---
{"handle":"qa-1a678def8049","displayName":"QA 1a678def8049","password":"****","region":"in"}

--- response: 201 in 540 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-51f5e25e-5c6f-485a-9c74-b8a7f7f6607f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 11
Location: /v1/accounts/qa-1a678def8049
X-Served-Region: in
Content-Length: 181

{"id":"acc_9e856a74-16b4-4098-9d33-586e09e1bb9c","handle":"qa-1a678def8049","displayName":"QA 1a678def8049","region":"in","role":"user","createdAt":"2026-12-24T08:59:13.449335310Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e02db40c-3399-496b-9056-65de14634a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e02db40c-3399-496b-9056-65de14634a20
Content-Type: application/json

--- request body ---
{"handle":"qa-1a678def8049","password":"****"}

--- response: 200 in 67 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e02db40c-3399-496b-9056-65de14634a20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9e856a74-16b4-4098-9d33-586e09e1bb9c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-b89cdb2f-70d4-4f5f-900d-4f70b0ade1b2

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-b89cdb2f-70d4-4f5f-900d-4f70b0ade1b2
Content-Type: application/json

--- response: 200 in 68 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b89cdb2f-70d4-4f5f-900d-4f70b0ade1b2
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

{"id":"acc_9e856a74-16b4-4098-9d33-586e09e1bb9c","handle":"qa-1a678def8049","displayName":"QA 1a678def8049","region":"in","role":"user","createdAt":"2026-12-24T08:59:13.449335310Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7791804c-7c67-440b-a06d-9a6891bfe9fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7791804c-7c67-440b-a06d-9a6891bfe9fd
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7791804c-7c67-440b-a06d-9a6891bfe9fd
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
correlation: qa-d4e59c80-8e2d-42a1-af93-151e1bda406f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4e59c80-8e2d-42a1-af93-151e1bda406f
Content-Type: application/json

--- request body ---
{"handle":"qa-1a678def8049","password":"****"}

--- response: 401 in 48 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4e59c80-8e2d-42a1-af93-151e1bda406f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4e59c80-8e2d-42a1-af93-151e1bda406f"}
```
