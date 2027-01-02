# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-bee59b15-e9ed-4cb2-a202-edae5348524e` |
| 2 | `POST /v1/accounts` | 409 | 13 | `qa-4ad4ae95-d853-456b-9eaf-801247be41fe` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-bec71f80-1c4a-49d6-a2ba-129b4c3909f8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-96c6f5eb-d82c-4953-95f1-1479a2e68294` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-88213297-6a72-4750-aa4a-e3b80429d6fd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bee59b15-e9ed-4cb2-a202-edae5348524e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee59b15-e9ed-4cb2-a202-edae5348524e
Content-Type: application/json

--- request body ---
{"handle":"qa-b1de268aef9c","displayName":"QA b1de268aef9c","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-bee59b15-e9ed-4cb2-a202-edae5348524e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-b1de268aef9c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fdf92d6d-2a7d-48d6-ad68-340cbca7edb5","handle":"qa-b1de268aef9c","displayName":"QA b1de268aef9c","region":"eu","role":"user","createdAt":"2026-12-27T08:59:11.102450699Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4ad4ae95-d853-456b-9eaf-801247be41fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ad4ae95-d853-456b-9eaf-801247be41fe
Content-Type: application/json

--- request body ---
{"handle":"qa-b1de268aef9c","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ad4ae95-d853-456b-9eaf-801247be41fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 8
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-b1de268aef9c' is in use.","instance":"/v1/accounts","correlationId":"qa-4ad4ae95-d853-456b-9eaf-801247be41fe"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bec71f80-1c4a-49d6-a2ba-129b4c3909f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bec71f80-1c4a-49d6-a2ba-129b4c3909f8
Content-Type: application/json

--- request body ---
{"handle":"qa-b1de268aef9c","password":"****"}

--- response: 200 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-bec71f80-1c4a-49d6-a2ba-129b4c3909f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fdf92d6d-2a7d-48d6-ad68-340cbca7edb5"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-96c6f5eb-d82c-4953-95f1-1479a2e68294

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c6f5eb-d82c-4953-95f1-1479a2e68294
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-96c6f5eb-d82c-4953-95f1-1479a2e68294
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-88213297-6a72-4750-aa4a-e3b80429d6fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88213297-6a72-4750-aa4a-e3b80429d6fd
Content-Type: application/json

--- request body ---
{"handle":"qa-b1de268aef9c","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88213297-6a72-4750-aa4a-e3b80429d6fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88213297-6a72-4750-aa4a-e3b80429d6fd"}
```
