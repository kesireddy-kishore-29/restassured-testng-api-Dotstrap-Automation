# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-7a8e32b4-6ae2-4666-82a2-7d1d8303522c` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-3e51cfe2-a5ae-46d7-98ca-d2e151d162db` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-f4195cc5-e435-477c-b708-a69de4742f88` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-1e52ebe6-9d81-4183-9fc4-7a39a19925c5` |
| 5 | `POST /v1/accounts` | 422 | 25 | `qa-88b3173d-35dc-416d-804c-dae4ead65049` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-183c686a-ff24-4432-9eb4-7a61d9617a09` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-d68d85c4-8a16-4e2b-b892-4dddb6af65f9` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-afb71d53-0d99-4f4b-a152-45fd03d940eb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-3168b78b-bf71-4301-ab56-208ba15c0290` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-951ab790-6a09-4c49-ad78-eef4b9ebc3ba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7a8e32b4-6ae2-4666-82a2-7d1d8303522c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a8e32b4-6ae2-4666-82a2-7d1d8303522c
Content-Type: application/json

--- request body ---
{"handle":"qa-ec55372f2192","displayName":"QA ec55372f2192","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a8e32b4-6ae2-4666-82a2-7d1d8303522c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Location: /v1/accounts/qa-ec55372f2192
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ac767ab-bcbc-4c0a-9426-87946f4343a2","handle":"qa-ec55372f2192","displayName":"QA ec55372f2192","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.268382965Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3e51cfe2-a5ae-46d7-98ca-d2e151d162db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e51cfe2-a5ae-46d7-98ca-d2e151d162db
Content-Type: application/json

--- request body ---
{"handle":"qa-3ba8665608d3","displayName":"QA 3ba8665608d3","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e51cfe2-a5ae-46d7-98ca-d2e151d162db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Location: /v1/accounts/qa-3ba8665608d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_824f46e7-2ca6-411d-92ce-385732f81279","handle":"qa-3ba8665608d3","displayName":"QA 3ba8665608d3","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.309230221Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f4195cc5-e435-477c-b708-a69de4742f88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4195cc5-e435-477c-b708-a69de4742f88
Content-Type: application/json

--- request body ---
{"handle":"qa-ec55372f2192","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4195cc5-e435-477c-b708-a69de4742f88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5ac767ab-bcbc-4c0a-9426-87946f4343a2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1e52ebe6-9d81-4183-9fc4-7a39a19925c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e52ebe6-9d81-4183-9fc4-7a39a19925c5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3ba8665608d3","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e52ebe6-9d81-4183-9fc4-7a39a19925c5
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
Location: /v1/conversations/cnv_7c128857-5fb0-4919-a6e3-d284b2eb8f45
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7c128857-5fb0-4919-a6e3-d284b2eb8f45","subject":"Error contract","status":"open","region":"eu","participants":["qa-ec55372f2192","qa-3ba8665608d3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.389543571Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-88b3173d-35dc-416d-804c-dae4ead65049

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88b3173d-35dc-416d-804c-dae4ead65049
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88b3173d-35dc-416d-804c-dae4ead65049
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-88b3173d-35dc-416d-804c-dae4ead65049","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-183c686a-ff24-4432-9eb4-7a61d9617a09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-183c686a-ff24-4432-9eb4-7a61d9617a09
Content-Type: application/json

--- request body ---
{"handle":"qa-3ba8665608d3","password":"****"}

--- response: 200 in 33 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-183c686a-ff24-4432-9eb4-7a61d9617a09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_824f46e7-2ca6-411d-92ce-385732f81279"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d68d85c4-8a16-4e2b-b892-4dddb6af65f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d68d85c4-8a16-4e2b-b892-4dddb6af65f9
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d68d85c4-8a16-4e2b-b892-4dddb6af65f9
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
correlation: qa-afb71d53-0d99-4f4b-a152-45fd03d940eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afb71d53-0d99-4f4b-a152-45fd03d940eb
Content-Type: application/json

--- request body ---
{"handle":"qa-3ba8665608d3","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afb71d53-0d99-4f4b-a152-45fd03d940eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afb71d53-0d99-4f4b-a152-45fd03d940eb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3168b78b-bf71-4301-ab56-208ba15c0290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3168b78b-bf71-4301-ab56-208ba15c0290
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3168b78b-bf71-4301-ab56-208ba15c0290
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-951ab790-6a09-4c49-ad78-eef4b9ebc3ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-951ab790-6a09-4c49-ad78-eef4b9ebc3ba
Content-Type: application/json

--- request body ---
{"handle":"qa-ec55372f2192","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-951ab790-6a09-4c49-ad78-eef4b9ebc3ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-951ab790-6a09-4c49-ad78-eef4b9ebc3ba"}
```
