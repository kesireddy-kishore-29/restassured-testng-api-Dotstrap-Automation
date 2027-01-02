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
| 1 | `POST /v1/accounts` | 201 | 409 | `qa-f16a0e76-108e-4e83-8ea6-13b0e8b66ed6` |
| 2 | `POST /v1/auth/token` | 200 | 84 | `qa-c6a4ff3a-6b8d-4d0f-a59a-b047298aa37a` |
| 3 | `GET /v1/accounts/me` | 200 | 46 | `qa-fb5dd8dd-0756-4a77-b519-1142f19c362a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-3ade8b7b-a5f2-4148-b579-59609adc3965` |
| 5 | `POST /v1/auth/token` | 401 | 47 | `qa-a7cd4a40-7454-4430-b8ac-9ac985aacb0e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f16a0e76-108e-4e83-8ea6-13b0e8b66ed6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f16a0e76-108e-4e83-8ea6-13b0e8b66ed6
Content-Type: application/json

--- request body ---
{"handle":"qa-d2fe42720190","displayName":"QA d2fe42720190","password":"****","region":"eu"}

--- response: 201 in 409 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-f16a0e76-108e-4e83-8ea6-13b0e8b66ed6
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
Location: /v1/accounts/qa-d2fe42720190
X-Served-Region: eu
Content-Length: 181

{"id":"acc_449aa6af-d055-4ac6-9b85-ac424235f477","handle":"qa-d2fe42720190","displayName":"QA d2fe42720190","region":"eu","role":"user","createdAt":"2026-12-27T08:59:06.123988828Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c6a4ff3a-6b8d-4d0f-a59a-b047298aa37a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6a4ff3a-6b8d-4d0f-a59a-b047298aa37a
Content-Type: application/json

--- request body ---
{"handle":"qa-d2fe42720190","password":"****"}

--- response: 200 in 84 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6a4ff3a-6b8d-4d0f-a59a-b047298aa37a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_449aa6af-d055-4ac6-9b85-ac424235f477"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-fb5dd8dd-0756-4a77-b519-1142f19c362a

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-fb5dd8dd-0756-4a77-b519-1142f19c362a
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb5dd8dd-0756-4a77-b519-1142f19c362a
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

{"id":"acc_449aa6af-d055-4ac6-9b85-ac424235f477","handle":"qa-d2fe42720190","displayName":"QA d2fe42720190","region":"eu","role":"user","createdAt":"2026-12-27T08:59:06.123988828Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ade8b7b-a5f2-4148-b579-59609adc3965

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ade8b7b-a5f2-4148-b579-59609adc3965
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ade8b7b-a5f2-4148-b579-59609adc3965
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
correlation: qa-a7cd4a40-7454-4430-b8ac-9ac985aacb0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7cd4a40-7454-4430-b8ac-9ac985aacb0e
Content-Type: application/json

--- request body ---
{"handle":"qa-d2fe42720190","password":"****"}

--- response: 401 in 47 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7cd4a40-7454-4430-b8ac-9ac985aacb0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a7cd4a40-7454-4430-b8ac-9ac985aacb0e"}
```
