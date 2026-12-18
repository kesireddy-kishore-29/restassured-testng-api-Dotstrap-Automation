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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-b1597b80-c53e-4ba6-9a4a-6f461b2aef30` |
| 2 | `POST /v1/auth/token` | 200 | 8 | `qa-325a9558-eae4-4c4f-9fd4-0bf6272dfc68` |
| 3 | `GET /v1/conversations/{id}` | 404 | 12 | `qa-3eaf8f43-3fdf-4908-a4dd-fd12ddf803c7` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 10 | `qa-40fead41-aa94-44bd-8c6b-28fdb8686f32` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-022a1f4e-9807-4118-9f77-1a23d59cf2ec` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-4d1fcf36-4490-40a8-8c77-b42f1af8aeae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b1597b80-c53e-4ba6-9a4a-6f461b2aef30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1597b80-c53e-4ba6-9a4a-6f461b2aef30
Content-Type: application/json

--- request body ---
{"handle":"qa-6024c2ef9507","displayName":"QA 6024c2ef9507","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1597b80-c53e-4ba6-9a4a-6f461b2aef30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Location: /v1/accounts/qa-6024c2ef9507
X-Served-Region: eu
Content-Length: 181

{"id":"acc_309f0254-229b-4766-b120-05b43005592b","handle":"qa-6024c2ef9507","displayName":"QA 6024c2ef9507","region":"eu","role":"user","createdAt":"2026-12-12T17:00:13.219674656Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-325a9558-eae4-4c4f-9fd4-0bf6272dfc68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-325a9558-eae4-4c4f-9fd4-0bf6272dfc68
Content-Type: application/json

--- request body ---
{"handle":"qa-6024c2ef9507","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-325a9558-eae4-4c4f-9fd4-0bf6272dfc68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_309f0254-229b-4766-b120-05b43005592b"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-3eaf8f43-3fdf-4908-a4dd-fd12ddf803c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eaf8f43-3fdf-4908-a4dd-fd12ddf803c7
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3eaf8f43-3fdf-4908-a4dd-fd12ddf803c7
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-3eaf8f43-3fdf-4908-a4dd-fd12ddf803c7"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-40fead41-aa94-44bd-8c6b-28fdb8686f32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40fead41-aa94-44bd-8c6b-28fdb8686f32
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40fead41-aa94-44bd-8c6b-28fdb8686f32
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-40fead41-aa94-44bd-8c6b-28fdb8686f32"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-022a1f4e-9807-4118-9f77-1a23d59cf2ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-022a1f4e-9807-4118-9f77-1a23d59cf2ec
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-022a1f4e-9807-4118-9f77-1a23d59cf2ec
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
correlation: qa-4d1fcf36-4490-40a8-8c77-b42f1af8aeae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d1fcf36-4490-40a8-8c77-b42f1af8aeae
Content-Type: application/json

--- request body ---
{"handle":"qa-6024c2ef9507","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d1fcf36-4490-40a8-8c77-b42f1af8aeae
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d1fcf36-4490-40a8-8c77-b42f1af8aeae"}
```
