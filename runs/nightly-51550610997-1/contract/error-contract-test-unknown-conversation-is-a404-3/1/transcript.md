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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-2326fe45-7741-43cc-b8d0-b2b146971e7a` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-e2e6bbd7-e40b-4a96-be01-307cc6e2cc39` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 16 | `qa-fcfdc033-6945-438e-af63-5711f0677ae2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-4cd37c2b-b26c-4311-a7f3-a9d9622682c9` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-d0247f2b-30bb-4545-b8d0-e34c1e71cd54` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2326fe45-7741-43cc-b8d0-b2b146971e7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2326fe45-7741-43cc-b8d0-b2b146971e7a
Content-Type: application/json

--- request body ---
{"handle":"qa-46c509439eac","displayName":"QA 46c509439eac","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2326fe45-7741-43cc-b8d0-b2b146971e7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Location: /v1/accounts/qa-46c509439eac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be6181a7-2006-42f4-a061-08f84d965b7c","handle":"qa-46c509439eac","displayName":"QA 46c509439eac","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.570698327Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e2e6bbd7-e40b-4a96-be01-307cc6e2cc39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2e6bbd7-e40b-4a96-be01-307cc6e2cc39
Content-Type: application/json

--- request body ---
{"handle":"qa-46c509439eac","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2e6bbd7-e40b-4a96-be01-307cc6e2cc39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be6181a7-2006-42f4-a061-08f84d965b7c"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-fcfdc033-6945-438e-af63-5711f0677ae2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcfdc033-6945-438e-af63-5711f0677ae2
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fcfdc033-6945-438e-af63-5711f0677ae2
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-fcfdc033-6945-438e-af63-5711f0677ae2"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4cd37c2b-b26c-4311-a7f3-a9d9622682c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cd37c2b-b26c-4311-a7f3-a9d9622682c9
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4cd37c2b-b26c-4311-a7f3-a9d9622682c9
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
correlation: qa-d0247f2b-30bb-4545-b8d0-e34c1e71cd54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0247f2b-30bb-4545-b8d0-e34c1e71cd54
Content-Type: application/json

--- request body ---
{"handle":"qa-46c509439eac","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0247f2b-30bb-4545-b8d0-e34c1e71cd54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0247f2b-30bb-4545-b8d0-e34c1e71cd54"}
```
