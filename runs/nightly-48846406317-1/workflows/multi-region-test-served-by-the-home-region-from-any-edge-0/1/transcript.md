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
| 1 | `POST /v1/accounts` | 201 | 500 | `qa-9a93e3e5-660c-4807-9540-5a3f04febe11` |
| 2 | `POST /v1/auth/token` | 200 | 69 | `qa-4be76a3b-f3ac-458f-8405-a6c6f92765ee` |
| 3 | `GET /v1/accounts/me` | 200 | 92 | `qa-4423f76a-4391-4cf7-9031-9e082a20dac1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-01ff8b32-955c-4ade-968e-f24b816f764c` |
| 5 | `POST /v1/auth/token` | 401 | 21 | `qa-251e68b5-1e94-477c-a738-8fa1ae6d6b72` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9a93e3e5-660c-4807-9540-5a3f04febe11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a93e3e5-660c-4807-9540-5a3f04febe11
Content-Type: application/json

--- request body ---
{"handle":"qa-540dad5a3779","displayName":"QA 540dad5a3779","password":"****","region":"in"}

--- response: 201 in 500 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a93e3e5-660c-4807-9540-5a3f04febe11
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
Location: /v1/accounts/qa-540dad5a3779
X-Served-Region: in
Content-Length: 181

{"id":"acc_b4fbc599-d25b-4fa8-b0ba-9e9bb4361255","handle":"qa-540dad5a3779","displayName":"QA 540dad5a3779","region":"in","role":"user","createdAt":"2026-12-11T18:22:15.411212264Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4be76a3b-f3ac-458f-8405-a6c6f92765ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4be76a3b-f3ac-458f-8405-a6c6f92765ee
Content-Type: application/json

--- request body ---
{"handle":"qa-540dad5a3779","password":"****"}

--- response: 200 in 69 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4be76a3b-f3ac-458f-8405-a6c6f92765ee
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b4fbc599-d25b-4fa8-b0ba-9e9bb4361255"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-4423f76a-4391-4cf7-9031-9e082a20dac1

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-4423f76a-4391-4cf7-9031-9e082a20dac1
Content-Type: application/json

--- response: 200 in 92 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4423f76a-4391-4cf7-9031-9e082a20dac1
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

{"id":"acc_b4fbc599-d25b-4fa8-b0ba-9e9bb4361255","handle":"qa-540dad5a3779","displayName":"QA 540dad5a3779","region":"in","role":"user","createdAt":"2026-12-11T18:22:15.411212264Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01ff8b32-955c-4ade-968e-f24b816f764c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01ff8b32-955c-4ade-968e-f24b816f764c
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01ff8b32-955c-4ade-968e-f24b816f764c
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
correlation: qa-251e68b5-1e94-477c-a738-8fa1ae6d6b72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-251e68b5-1e94-477c-a738-8fa1ae6d6b72
Content-Type: application/json

--- request body ---
{"handle":"qa-540dad5a3779","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-251e68b5-1e94-477c-a738-8fa1ae6d6b72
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-251e68b5-1e94-477c-a738-8fa1ae6d6b72"}
```
