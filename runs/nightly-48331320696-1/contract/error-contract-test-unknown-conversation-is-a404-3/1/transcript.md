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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-e4d49aff-c04b-4cbe-bd4f-8fa74e08a353` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-2d899921-f52b-4549-8016-6502be85571b` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 11 | `qa-a18e0f09-40ff-4568-bd85-aaff92982328` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-15479cb8-a4dd-4bc4-b03a-2850f872eebc` |
| 5 | `POST /v1/auth/token` | 401 | 2 | `qa-30dbe8ca-c233-44a2-ac97-1a491e81c011` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e4d49aff-c04b-4cbe-bd4f-8fa74e08a353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4d49aff-c04b-4cbe-bd4f-8fa74e08a353
Content-Type: application/json

--- request body ---
{"handle":"qa-a0dc9c423907","displayName":"QA a0dc9c423907","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4d49aff-c04b-4cbe-bd4f-8fa74e08a353
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 7
Location: /v1/accounts/qa-a0dc9c423907
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c38c12a6-e856-49e4-a637-2a7fa32f988a","handle":"qa-a0dc9c423907","displayName":"QA a0dc9c423907","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.724511894Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2d899921-f52b-4549-8016-6502be85571b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d899921-f52b-4549-8016-6502be85571b
Content-Type: application/json

--- request body ---
{"handle":"qa-a0dc9c423907","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d899921-f52b-4549-8016-6502be85571b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c38c12a6-e856-49e4-a637-2a7fa32f988a"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-a18e0f09-40ff-4568-bd85-aaff92982328

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a18e0f09-40ff-4568-bd85-aaff92982328
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a18e0f09-40ff-4568-bd85-aaff92982328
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-a18e0f09-40ff-4568-bd85-aaff92982328"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15479cb8-a4dd-4bc4-b03a-2850f872eebc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15479cb8-a4dd-4bc4-b03a-2850f872eebc
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15479cb8-a4dd-4bc4-b03a-2850f872eebc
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
correlation: qa-30dbe8ca-c233-44a2-ac97-1a491e81c011

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30dbe8ca-c233-44a2-ac97-1a491e81c011
Content-Type: application/json

--- request body ---
{"handle":"qa-a0dc9c423907","password":"****"}

--- response: 401 in 2 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30dbe8ca-c233-44a2-ac97-1a491e81c011
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30dbe8ca-c233-44a2-ac97-1a491e81c011"}
```
