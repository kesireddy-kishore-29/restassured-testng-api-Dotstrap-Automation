# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-c79c714c-5d7c-4b40-b17c-4ad1c1132ffb` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-2a5b8324-afe4-4317-b3b3-1eaf9aa91d08` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 10 | `qa-8d46155d-b31a-4a7e-beb8-4f614b668021` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-e0bf8afa-1fac-4c94-bec6-267923c2cb4b` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-996005ef-8373-465c-b298-cd1cc9a88cd8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c79c714c-5d7c-4b40-b17c-4ad1c1132ffb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c79c714c-5d7c-4b40-b17c-4ad1c1132ffb
Content-Type: application/json

--- request body ---
{"handle":"qa-2ac8a4bcefcc","displayName":"QA 2ac8a4bcefcc","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c79c714c-5d7c-4b40-b17c-4ad1c1132ffb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 6
Location: /v1/accounts/qa-2ac8a4bcefcc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f9e02f22-1f66-4463-a080-8d4ece6bf7cb","handle":"qa-2ac8a4bcefcc","displayName":"QA 2ac8a4bcefcc","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.383455930Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2a5b8324-afe4-4317-b3b3-1eaf9aa91d08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a5b8324-afe4-4317-b3b3-1eaf9aa91d08
Content-Type: application/json

--- request body ---
{"handle":"qa-2ac8a4bcefcc","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a5b8324-afe4-4317-b3b3-1eaf9aa91d08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f9e02f22-1f66-4463-a080-8d4ece6bf7cb"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-8d46155d-b31a-4a7e-beb8-4f614b668021

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d46155d-b31a-4a7e-beb8-4f614b668021
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d46155d-b31a-4a7e-beb8-4f614b668021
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-8d46155d-b31a-4a7e-beb8-4f614b668021"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e0bf8afa-1fac-4c94-bec6-267923c2cb4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0bf8afa-1fac-4c94-bec6-267923c2cb4b
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e0bf8afa-1fac-4c94-bec6-267923c2cb4b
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
correlation: qa-996005ef-8373-465c-b298-cd1cc9a88cd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-996005ef-8373-465c-b298-cd1cc9a88cd8
Content-Type: application/json

--- request body ---
{"handle":"qa-2ac8a4bcefcc","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-996005ef-8373-465c-b298-cd1cc9a88cd8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-996005ef-8373-465c-b298-cd1cc9a88cd8"}
```
