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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-8f202a01-27f7-4c75-90c9-02579a68a5b3` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-57ec052f-57a5-4dc4-9023-b2f42c80fcb6` |
| 3 | `GET /v1/conversations/{id}` | 404 | 10 | `qa-4ce1b72b-75a4-4611-a9c9-8ce6fcda4152` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 10 | `qa-3d0d1160-4e3b-49d0-85be-192071454ec1` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-c7c9ad73-89f5-4ae2-a6dc-dcd1532e3383` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-8896f308-4a51-4685-9899-d96e6c3c803a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8f202a01-27f7-4c75-90c9-02579a68a5b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f202a01-27f7-4c75-90c9-02579a68a5b3
Content-Type: application/json

--- request body ---
{"handle":"qa-428de2ec2fc1","displayName":"QA 428de2ec2fc1","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f202a01-27f7-4c75-90c9-02579a68a5b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-428de2ec2fc1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d4c6248-ef9a-4a61-8b86-c9a12195f5a1","handle":"qa-428de2ec2fc1","displayName":"QA 428de2ec2fc1","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.161996715Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-57ec052f-57a5-4dc4-9023-b2f42c80fcb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57ec052f-57a5-4dc4-9023-b2f42c80fcb6
Content-Type: application/json

--- request body ---
{"handle":"qa-428de2ec2fc1","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-57ec052f-57a5-4dc4-9023-b2f42c80fcb6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d4c6248-ef9a-4a61-8b86-c9a12195f5a1"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-4ce1b72b-75a4-4611-a9c9-8ce6fcda4152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ce1b72b-75a4-4611-a9c9-8ce6fcda4152
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ce1b72b-75a4-4611-a9c9-8ce6fcda4152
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-4ce1b72b-75a4-4611-a9c9-8ce6fcda4152"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-3d0d1160-4e3b-49d0-85be-192071454ec1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d0d1160-4e3b-49d0-85be-192071454ec1
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d0d1160-4e3b-49d0-85be-192071454ec1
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-3d0d1160-4e3b-49d0-85be-192071454ec1"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7c9ad73-89f5-4ae2-a6dc-dcd1532e3383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7c9ad73-89f5-4ae2-a6dc-dcd1532e3383
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7c9ad73-89f5-4ae2-a6dc-dcd1532e3383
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
correlation: qa-8896f308-4a51-4685-9899-d96e6c3c803a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8896f308-4a51-4685-9899-d96e6c3c803a
Content-Type: application/json

--- request body ---
{"handle":"qa-428de2ec2fc1","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8896f308-4a51-4685-9899-d96e6c3c803a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8896f308-4a51-4685-9899-d96e6c3c803a"}
```
