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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-532d61f0-f69b-4769-83ac-1b457c839217` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-ce8d1c75-7052-440f-9263-354c67cd0927` |
| 3 | `GET /v1/conversations/{id}` | 404 | 12 | `qa-2683f5db-3bfa-406c-9c61-52f3ce38b0bf` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 10 | `qa-7f201435-7b4b-4edb-9651-c23e3e70a918` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-7c6c5066-f2ab-479d-aada-8e2e960b8bdd` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-4e5cf009-c603-4dda-a604-4ddf8a120520` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-532d61f0-f69b-4769-83ac-1b457c839217

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-532d61f0-f69b-4769-83ac-1b457c839217
Content-Type: application/json

--- request body ---
{"handle":"qa-174bf9224818","displayName":"QA 174bf9224818","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-532d61f0-f69b-4769-83ac-1b457c839217
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Location: /v1/accounts/qa-174bf9224818
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e3ced81-ee6d-41ff-aef2-fdffb6a9de05","handle":"qa-174bf9224818","displayName":"QA 174bf9224818","region":"eu","role":"user","createdAt":"2026-12-05T10:53:53.492161142Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ce8d1c75-7052-440f-9263-354c67cd0927

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce8d1c75-7052-440f-9263-354c67cd0927
Content-Type: application/json

--- request body ---
{"handle":"qa-174bf9224818","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce8d1c75-7052-440f-9263-354c67cd0927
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e3ced81-ee6d-41ff-aef2-fdffb6a9de05"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-2683f5db-3bfa-406c-9c61-52f3ce38b0bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2683f5db-3bfa-406c-9c61-52f3ce38b0bf
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2683f5db-3bfa-406c-9c61-52f3ce38b0bf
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-2683f5db-3bfa-406c-9c61-52f3ce38b0bf"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-7f201435-7b4b-4edb-9651-c23e3e70a918

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f201435-7b4b-4edb-9651-c23e3e70a918
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f201435-7b4b-4edb-9651-c23e3e70a918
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-7f201435-7b4b-4edb-9651-c23e3e70a918"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7c6c5066-f2ab-479d-aada-8e2e960b8bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c6c5066-f2ab-479d-aada-8e2e960b8bdd
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7c6c5066-f2ab-479d-aada-8e2e960b8bdd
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
correlation: qa-4e5cf009-c603-4dda-a604-4ddf8a120520

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e5cf009-c603-4dda-a604-4ddf8a120520
Content-Type: application/json

--- request body ---
{"handle":"qa-174bf9224818","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e5cf009-c603-4dda-a604-4ddf8a120520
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e5cf009-c603-4dda-a604-4ddf8a120520"}
```
