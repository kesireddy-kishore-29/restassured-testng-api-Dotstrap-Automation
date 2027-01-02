# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-8981d71a-1fb8-4f3d-a4b1-b0b7488d74a0` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-ad96c370-cd7c-4fab-83c7-7a64faf9a411` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-f044e91c-4754-4818-a553-6dd0b9ab9227` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-dfe853f7-a2ee-43c3-85a9-84ea95da9cca` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 12 | `qa-856cd5d9-e65e-4985-bce3-cc4305fc95c7` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-bf97bb74-a60a-4478-9e59-b0192773e7bc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-b8e7ec87-41d3-413d-8519-24c21d42b7c5` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-82c004a7-b4c8-4438-bfd5-bbbbc4b163b4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-4572cd80-cf2f-44f0-b345-7e2a012873de` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-452b4323-c091-49f1-8465-6ecf60e5443e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8981d71a-1fb8-4f3d-a4b1-b0b7488d74a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8981d71a-1fb8-4f3d-a4b1-b0b7488d74a0
Content-Type: application/json

--- request body ---
{"handle":"qa-d9bebd914e9e","displayName":"QA d9bebd914e9e","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8981d71a-1fb8-4f3d-a4b1-b0b7488d74a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Location: /v1/accounts/qa-d9bebd914e9e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f2beabd4-4d10-4813-9258-213fcad2ea04","handle":"qa-d9bebd914e9e","displayName":"QA d9bebd914e9e","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.984448831Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ad96c370-cd7c-4fab-83c7-7a64faf9a411

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad96c370-cd7c-4fab-83c7-7a64faf9a411
Content-Type: application/json

--- request body ---
{"handle":"qa-312a95a403df","displayName":"QA 312a95a403df","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad96c370-cd7c-4fab-83c7-7a64faf9a411
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Location: /v1/accounts/qa-312a95a403df
X-Served-Region: eu
Content-Length: 181

{"id":"acc_65c314f9-a93f-4283-94e3-371259f5ee86","handle":"qa-312a95a403df","displayName":"QA 312a95a403df","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.003039766Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f044e91c-4754-4818-a553-6dd0b9ab9227

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f044e91c-4754-4818-a553-6dd0b9ab9227
Content-Type: application/json

--- request body ---
{"handle":"qa-d9bebd914e9e","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-f044e91c-4754-4818-a553-6dd0b9ab9227
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f2beabd4-4d10-4813-9258-213fcad2ea04"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dfe853f7-a2ee-43c3-85a9-84ea95da9cca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfe853f7-a2ee-43c3-85a9-84ea95da9cca
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-312a95a403df","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfe853f7-a2ee-43c3-85a9-84ea95da9cca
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
Location: /v1/conversations/cnv_48cf6480-9b2e-4f7f-83ef-04506b879acc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_48cf6480-9b2e-4f7f-83ef-04506b879acc","subject":"Error contract","status":"open","region":"eu","participants":["qa-d9bebd914e9e","qa-312a95a403df"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.062373594Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_48cf6480-9b2e-4f7f-83ef-04506b879acc/messages
correlation: qa-856cd5d9-e65e-4985-bce3-cc4305fc95c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-856cd5d9-e65e-4985-bce3-cc4305fc95c7
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-856cd5d9-e65e-4985-bce3-cc4305fc95c7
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_48cf6480-9b2e-4f7f-83ef-04506b879acc/messages","correlationId":"qa-856cd5d9-e65e-4985-bce3-cc4305fc95c7","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bf97bb74-a60a-4478-9e59-b0192773e7bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf97bb74-a60a-4478-9e59-b0192773e7bc
Content-Type: application/json

--- request body ---
{"handle":"qa-312a95a403df","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf97bb74-a60a-4478-9e59-b0192773e7bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_65c314f9-a93f-4283-94e3-371259f5ee86"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8e7ec87-41d3-413d-8519-24c21d42b7c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8e7ec87-41d3-413d-8519-24c21d42b7c5
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b8e7ec87-41d3-413d-8519-24c21d42b7c5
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-82c004a7-b4c8-4438-bfd5-bbbbc4b163b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82c004a7-b4c8-4438-bfd5-bbbbc4b163b4
Content-Type: application/json

--- request body ---
{"handle":"qa-312a95a403df","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82c004a7-b4c8-4438-bfd5-bbbbc4b163b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82c004a7-b4c8-4438-bfd5-bbbbc4b163b4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4572cd80-cf2f-44f0-b345-7e2a012873de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4572cd80-cf2f-44f0-b345-7e2a012873de
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4572cd80-cf2f-44f0-b345-7e2a012873de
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-452b4323-c091-49f1-8465-6ecf60e5443e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-452b4323-c091-49f1-8465-6ecf60e5443e
Content-Type: application/json

--- request body ---
{"handle":"qa-d9bebd914e9e","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-452b4323-c091-49f1-8465-6ecf60e5443e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-452b4323-c091-49f1-8465-6ecf60e5443e"}
```
