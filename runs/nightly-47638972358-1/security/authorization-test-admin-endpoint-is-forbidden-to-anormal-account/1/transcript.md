# Transcript: A normal account cannot use the admin endpoint

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#adminEndpointIsForbiddenToANormalAccount` |
| Features | FEAT-SEC-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-76aa06fe-df53-4407-8ebf-4beb7c772c28` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-7b411dd4-40bc-43ff-b9a6-8824591cd3fd` |
| 3 | `GET /v1/admin/stats` | 403 | 10 | `qa-47ddc7f5-e94d-43ed-97e2-a4ccd7cc1da7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-2de0df2c-072c-485f-abc0-c895ba3c99d0` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-64dfa5a1-7143-4335-b6a0-b80f16bd47ab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-76aa06fe-df53-4407-8ebf-4beb7c772c28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76aa06fe-df53-4407-8ebf-4beb7c772c28
Content-Type: application/json

--- request body ---
{"handle":"qa-5591ac4d3b36","displayName":"QA 5591ac4d3b36","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-76aa06fe-df53-4407-8ebf-4beb7c772c28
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
Location: /v1/accounts/qa-5591ac4d3b36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ec05557a-42d7-4081-99a6-0ebe38d9912b","handle":"qa-5591ac4d3b36","displayName":"QA 5591ac4d3b36","region":"eu","role":"user","createdAt":"2026-12-06T10:32:52.804644708Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7b411dd4-40bc-43ff-b9a6-8824591cd3fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b411dd4-40bc-43ff-b9a6-8824591cd3fd
Content-Type: application/json

--- request body ---
{"handle":"qa-5591ac4d3b36","password":"****"}

--- response: 200 in 39 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b411dd4-40bc-43ff-b9a6-8824591cd3fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ec05557a-42d7-4081-99a6-0ebe38d9912b"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-47ddc7f5-e94d-43ed-97e2-a4ccd7cc1da7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47ddc7f5-e94d-43ed-97e2-a4ccd7cc1da7
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47ddc7f5-e94d-43ed-97e2-a4ccd7cc1da7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-47ddc7f5-e94d-43ed-97e2-a4ccd7cc1da7"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2de0df2c-072c-485f-abc0-c895ba3c99d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2de0df2c-072c-485f-abc0-c895ba3c99d0
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2de0df2c-072c-485f-abc0-c895ba3c99d0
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
correlation: qa-64dfa5a1-7143-4335-b6a0-b80f16bd47ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64dfa5a1-7143-4335-b6a0-b80f16bd47ab
Content-Type: application/json

--- request body ---
{"handle":"qa-5591ac4d3b36","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64dfa5a1-7143-4335-b6a0-b80f16bd47ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64dfa5a1-7143-4335-b6a0-b80f16bd47ab"}
```
