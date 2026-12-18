# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-8be32691-9577-457f-b4e6-fca19561a60b` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-70ce5ffa-c5c3-4a46-b680-2a763eb11beb` |
| 3 | `GET /v1/conversations/{id}` | 404 | 28 | `qa-66884405-d3e6-4c1c-af1b-0760a45b956b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-afe95a51-8183-43b5-874a-6320ea89eb5a` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-cdeff2e4-626d-475e-a3bd-4ee209734b93` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8be32691-9577-457f-b4e6-fca19561a60b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8be32691-9577-457f-b4e6-fca19561a60b
Content-Type: application/json

--- request body ---
{"handle":"qa-77d73630f565","displayName":"QA 77d73630f565","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8be32691-9577-457f-b4e6-fca19561a60b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Location: /v1/accounts/qa-77d73630f565
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d77884f5-c68e-4f40-8488-c0baf0845e8d","handle":"qa-77d73630f565","displayName":"QA 77d73630f565","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.892158001Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-70ce5ffa-c5c3-4a46-b680-2a763eb11beb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70ce5ffa-c5c3-4a46-b680-2a763eb11beb
Content-Type: application/json

--- request body ---
{"handle":"qa-77d73630f565","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-70ce5ffa-c5c3-4a46-b680-2a763eb11beb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d77884f5-c68e-4f40-8488-c0baf0845e8d"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-66884405-d3e6-4c1c-af1b-0760a45b956b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66884405-d3e6-4c1c-af1b-0760a45b956b
Content-Type: application/json

--- response: 404 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66884405-d3e6-4c1c-af1b-0760a45b956b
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-66884405-d3e6-4c1c-af1b-0760a45b956b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-afe95a51-8183-43b5-874a-6320ea89eb5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afe95a51-8183-43b5-874a-6320ea89eb5a
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-afe95a51-8183-43b5-874a-6320ea89eb5a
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
correlation: qa-cdeff2e4-626d-475e-a3bd-4ee209734b93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdeff2e4-626d-475e-a3bd-4ee209734b93
Content-Type: application/json

--- request body ---
{"handle":"qa-77d73630f565","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdeff2e4-626d-475e-a3bd-4ee209734b93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cdeff2e4-626d-475e-a3bd-4ee209734b93"}
```
