# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-e08c8325-542d-4b50-b07e-5f89db152f43` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-82c6a770-af9d-4acd-bba0-3ad9ecf4bae9` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-fe95e1b3-a749-4b88-8767-1f1e499b5cb5` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-c8991639-12af-4bb3-90d1-5ca7a33ef97e` |
| 5 | `POST /v1/conversations` | 422 | 12 | `qa-5eb8c245-dacc-4c18-a914-ba85920bd0af` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-0a0200be-ae93-47e8-a82c-67fd3b3f2c7d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-5b597fbc-fa98-4b41-99c5-a8fe5abe6a5e` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-c84db1d6-d736-4cf4-985b-bd234a33ff20` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-bb28965a-e8ff-46d0-af50-a03fde21db5c` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-7fc7233e-4be1-4295-bf93-604904f1c894` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e08c8325-542d-4b50-b07e-5f89db152f43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e08c8325-542d-4b50-b07e-5f89db152f43
Content-Type: application/json

--- request body ---
{"handle":"qa-ad1656209abd","displayName":"QA ad1656209abd","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e08c8325-542d-4b50-b07e-5f89db152f43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 6
Location: /v1/accounts/qa-ad1656209abd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a4aa89c-74c5-47f4-9e9a-b10f61e3c4d8","handle":"qa-ad1656209abd","displayName":"QA ad1656209abd","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.474311221Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-82c6a770-af9d-4acd-bba0-3ad9ecf4bae9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82c6a770-af9d-4acd-bba0-3ad9ecf4bae9
Content-Type: application/json

--- request body ---
{"handle":"qa-17bc8af7af54","displayName":"QA 17bc8af7af54","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-82c6a770-af9d-4acd-bba0-3ad9ecf4bae9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 6
Location: /v1/accounts/qa-17bc8af7af54
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06d3f967-f65c-4142-a6b0-68d298fb6d90","handle":"qa-17bc8af7af54","displayName":"QA 17bc8af7af54","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.518039067Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fe95e1b3-a749-4b88-8767-1f1e499b5cb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe95e1b3-a749-4b88-8767-1f1e499b5cb5
Content-Type: application/json

--- request body ---
{"handle":"qa-ad1656209abd","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe95e1b3-a749-4b88-8767-1f1e499b5cb5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a4aa89c-74c5-47f4-9e9a-b10f61e3c4d8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c8991639-12af-4bb3-90d1-5ca7a33ef97e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8991639-12af-4bb3-90d1-5ca7a33ef97e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-17bc8af7af54","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8991639-12af-4bb3-90d1-5ca7a33ef97e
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
Location: /v1/conversations/cnv_047747d4-f953-4c1d-b938-19d4f876fa52
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_047747d4-f953-4c1d-b938-19d4f876fa52","subject":"Error contract","status":"open","region":"eu","participants":["qa-ad1656209abd","qa-17bc8af7af54"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.595429351Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5eb8c245-dacc-4c18-a914-ba85920bd0af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eb8c245-dacc-4c18-a914-ba85920bd0af
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-17bc8af7af54","subject":" ","message":"Hi"}

--- response: 422 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5eb8c245-dacc-4c18-a914-ba85920bd0af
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-5eb8c245-dacc-4c18-a914-ba85920bd0af","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0a0200be-ae93-47e8-a82c-67fd3b3f2c7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a0200be-ae93-47e8-a82c-67fd3b3f2c7d
Content-Type: application/json

--- request body ---
{"handle":"qa-17bc8af7af54","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a0200be-ae93-47e8-a82c-67fd3b3f2c7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06d3f967-f65c-4142-a6b0-68d298fb6d90"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b597fbc-fa98-4b41-99c5-a8fe5abe6a5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b597fbc-fa98-4b41-99c5-a8fe5abe6a5e
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b597fbc-fa98-4b41-99c5-a8fe5abe6a5e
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
correlation: qa-c84db1d6-d736-4cf4-985b-bd234a33ff20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c84db1d6-d736-4cf4-985b-bd234a33ff20
Content-Type: application/json

--- request body ---
{"handle":"qa-17bc8af7af54","password":"****"}

--- response: 401 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c84db1d6-d736-4cf4-985b-bd234a33ff20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c84db1d6-d736-4cf4-985b-bd234a33ff20"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb28965a-e8ff-46d0-af50-a03fde21db5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb28965a-e8ff-46d0-af50-a03fde21db5c
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb28965a-e8ff-46d0-af50-a03fde21db5c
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
correlation: qa-7fc7233e-4be1-4295-bf93-604904f1c894

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fc7233e-4be1-4295-bf93-604904f1c894
Content-Type: application/json

--- request body ---
{"handle":"qa-ad1656209abd","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7fc7233e-4be1-4295-bf93-604904f1c894
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7fc7233e-4be1-4295-bf93-604904f1c894"}
```
