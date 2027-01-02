# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-1bdd67d7-9bfd-4b78-b90f-39ee64d21292` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-528c0b12-e92f-4e23-85a7-8d7d3e971a03` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-40c81a07-26ab-453c-aff1-1a1c6de912bf` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-9dd64c78-01ee-4184-9f95-7d06a8eff47f` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 11 | `qa-90f0c612-be00-4d7c-9be7-a36861a9de9f` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-a68f8f66-c3e7-4e64-b54c-e66be5aed5a8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d6bc3890-2930-4bc7-a6fd-a80474b9279d` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-384b1a90-196b-4598-9e7d-fcfff6d0f65e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-9f3915c8-2fef-4bb8-86e3-1974f29f15d2` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-22f5c681-7491-444f-be04-c237c7ed1cab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1bdd67d7-9bfd-4b78-b90f-39ee64d21292

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bdd67d7-9bfd-4b78-b90f-39ee64d21292
Content-Type: application/json

--- request body ---
{"handle":"qa-59ec60cb6c24","displayName":"QA 59ec60cb6c24","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bdd67d7-9bfd-4b78-b90f-39ee64d21292
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Location: /v1/accounts/qa-59ec60cb6c24
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9616b6fe-6ffa-4c23-87c9-ad3ad27d2522","handle":"qa-59ec60cb6c24","displayName":"QA 59ec60cb6c24","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.893294662Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-528c0b12-e92f-4e23-85a7-8d7d3e971a03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-528c0b12-e92f-4e23-85a7-8d7d3e971a03
Content-Type: application/json

--- request body ---
{"handle":"qa-03f46dd8459e","displayName":"QA 03f46dd8459e","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-528c0b12-e92f-4e23-85a7-8d7d3e971a03
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Location: /v1/accounts/qa-03f46dd8459e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c42a0be2-5c74-47bb-a877-bfde4765e7e2","handle":"qa-03f46dd8459e","displayName":"QA 03f46dd8459e","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.922638418Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-40c81a07-26ab-453c-aff1-1a1c6de912bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40c81a07-26ab-453c-aff1-1a1c6de912bf
Content-Type: application/json

--- request body ---
{"handle":"qa-59ec60cb6c24","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-40c81a07-26ab-453c-aff1-1a1c6de912bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9616b6fe-6ffa-4c23-87c9-ad3ad27d2522"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9dd64c78-01ee-4184-9f95-7d06a8eff47f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dd64c78-01ee-4184-9f95-7d06a8eff47f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-03f46dd8459e","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9dd64c78-01ee-4184-9f95-7d06a8eff47f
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
Location: /v1/conversations/cnv_31f34bc5-aff8-4a26-b484-8266717f108a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_31f34bc5-aff8-4a26-b484-8266717f108a","subject":"Error contract","status":"open","region":"eu","participants":["qa-59ec60cb6c24","qa-03f46dd8459e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.969834812Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_31f34bc5-aff8-4a26-b484-8266717f108a/messages
correlation: qa-90f0c612-be00-4d7c-9be7-a36861a9de9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90f0c612-be00-4d7c-9be7-a36861a9de9f
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90f0c612-be00-4d7c-9be7-a36861a9de9f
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_31f34bc5-aff8-4a26-b484-8266717f108a/messages","correlationId":"qa-90f0c612-be00-4d7c-9be7-a36861a9de9f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a68f8f66-c3e7-4e64-b54c-e66be5aed5a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68f8f66-c3e7-4e64-b54c-e66be5aed5a8
Content-Type: application/json

--- request body ---
{"handle":"qa-03f46dd8459e","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a68f8f66-c3e7-4e64-b54c-e66be5aed5a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c42a0be2-5c74-47bb-a877-bfde4765e7e2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6bc3890-2930-4bc7-a6fd-a80474b9279d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6bc3890-2930-4bc7-a6fd-a80474b9279d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6bc3890-2930-4bc7-a6fd-a80474b9279d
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
correlation: qa-384b1a90-196b-4598-9e7d-fcfff6d0f65e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-384b1a90-196b-4598-9e7d-fcfff6d0f65e
Content-Type: application/json

--- request body ---
{"handle":"qa-03f46dd8459e","password":"****"}

--- response: 401 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-384b1a90-196b-4598-9e7d-fcfff6d0f65e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-384b1a90-196b-4598-9e7d-fcfff6d0f65e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9f3915c8-2fef-4bb8-86e3-1974f29f15d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f3915c8-2fef-4bb8-86e3-1974f29f15d2
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9f3915c8-2fef-4bb8-86e3-1974f29f15d2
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
correlation: qa-22f5c681-7491-444f-be04-c237c7ed1cab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f5c681-7491-444f-be04-c237c7ed1cab
Content-Type: application/json

--- request body ---
{"handle":"qa-59ec60cb6c24","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22f5c681-7491-444f-be04-c237c7ed1cab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22f5c681-7491-444f-be04-c237c7ed1cab"}
```
