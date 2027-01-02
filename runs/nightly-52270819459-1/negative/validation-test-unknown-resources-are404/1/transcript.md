# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 7 | `qa-89160228-49f4-49c8-9d01-99988f0dc5e2` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-459f6f71-5ac9-4c8b-891b-fd4374832a14` |
| 3 | `GET /v1/conversations/{id}` | 404 | 15 | `qa-a01c8803-b318-4691-b272-6127541545e0` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 10 | `qa-12f560c3-0b9e-403b-ba8c-0ced2d943491` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8574f051-a652-490c-b8e7-3271e6f60119` |
| 6 | `POST /v1/auth/token` | 401 | 9 | `qa-d3454267-8a63-4a43-aee6-688e1ae9cd89` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-89160228-49f4-49c8-9d01-99988f0dc5e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89160228-49f4-49c8-9d01-99988f0dc5e2
Content-Type: application/json

--- request body ---
{"handle":"qa-69b93d467f36","displayName":"QA 69b93d467f36","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-89160228-49f4-49c8-9d01-99988f0dc5e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-69b93d467f36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa3b733d-3cf8-4a7b-b705-c26d3649ee34","handle":"qa-69b93d467f36","displayName":"QA 69b93d467f36","region":"eu","role":"user","createdAt":"2026-12-28T09:57:28.472021008Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-459f6f71-5ac9-4c8b-891b-fd4374832a14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-459f6f71-5ac9-4c8b-891b-fd4374832a14
Content-Type: application/json

--- request body ---
{"handle":"qa-69b93d467f36","password":"****"}

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-459f6f71-5ac9-4c8b-891b-fd4374832a14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa3b733d-3cf8-4a7b-b705-c26d3649ee34"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-a01c8803-b318-4691-b272-6127541545e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a01c8803-b318-4691-b272-6127541545e0
Content-Type: application/json

--- response: 404 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a01c8803-b318-4691-b272-6127541545e0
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-a01c8803-b318-4691-b272-6127541545e0"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-12f560c3-0b9e-403b-ba8c-0ced2d943491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12f560c3-0b9e-403b-ba8c-0ced2d943491
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-12f560c3-0b9e-403b-ba8c-0ced2d943491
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-12f560c3-0b9e-403b-ba8c-0ced2d943491"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8574f051-a652-490c-b8e7-3271e6f60119

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8574f051-a652-490c-b8e7-3271e6f60119
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8574f051-a652-490c-b8e7-3271e6f60119
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d3454267-8a63-4a43-aee6-688e1ae9cd89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3454267-8a63-4a43-aee6-688e1ae9cd89
Content-Type: application/json

--- request body ---
{"handle":"qa-69b93d467f36","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3454267-8a63-4a43-aee6-688e1ae9cd89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3454267-8a63-4a43-aee6-688e1ae9cd89"}
```
