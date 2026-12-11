# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[7]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-b5ef3e57-ccda-4ac5-b7a6-2ad52e5e0488` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-88b85c5d-4952-4e6c-975e-fc461f5a9c67` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-880c1dd1-d2ba-4b8d-bfba-5a166688884e` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-5fef40e1-2db5-4d94-9e2a-fa32fd89246c` |
| 5 | `PATCH /v1/accounts/me` | 415 | 10 | `qa-64b10dd4-0a61-4bac-9f3c-9ce144f0e274` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-9c5f7c62-d892-4984-80b1-252bac8d82ec` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-785e4929-f3ef-4f02-9e01-2e0630a8c986` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-48fa5ca7-0540-4c40-9fe1-8217272e1729` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-2add08a0-43d9-4c74-b6d7-d808c86fc3ec` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-0fe67358-7117-4218-a0bf-f674df819b53` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5ef3e57-ccda-4ac5-b7a6-2ad52e5e0488

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5ef3e57-ccda-4ac5-b7a6-2ad52e5e0488
Content-Type: application/json

--- request body ---
{"handle":"qa-c6b44d87d0dd","displayName":"QA c6b44d87d0dd","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5ef3e57-ccda-4ac5-b7a6-2ad52e5e0488
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Location: /v1/accounts/qa-c6b44d87d0dd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_736f4a1c-c631-4049-b558-89f3fa645468","handle":"qa-c6b44d87d0dd","displayName":"QA c6b44d87d0dd","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.391454435Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-88b85c5d-4952-4e6c-975e-fc461f5a9c67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88b85c5d-4952-4e6c-975e-fc461f5a9c67
Content-Type: application/json

--- request body ---
{"handle":"qa-8be9ce6c4c19","displayName":"QA 8be9ce6c4c19","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-88b85c5d-4952-4e6c-975e-fc461f5a9c67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Location: /v1/accounts/qa-8be9ce6c4c19
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0069f61b-ee81-4992-925a-0bc0ad7635d7","handle":"qa-8be9ce6c4c19","displayName":"QA 8be9ce6c4c19","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.420096986Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-880c1dd1-d2ba-4b8d-bfba-5a166688884e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-880c1dd1-d2ba-4b8d-bfba-5a166688884e
Content-Type: application/json

--- request body ---
{"handle":"qa-c6b44d87d0dd","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-880c1dd1-d2ba-4b8d-bfba-5a166688884e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_736f4a1c-c631-4049-b558-89f3fa645468"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5fef40e1-2db5-4d94-9e2a-fa32fd89246c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fef40e1-2db5-4d94-9e2a-fa32fd89246c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8be9ce6c4c19","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fef40e1-2db5-4d94-9e2a-fa32fd89246c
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
Location: /v1/conversations/cnv_a4febc27-965e-44b7-aec2-b841d633a506
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a4febc27-965e-44b7-aec2-b841d633a506","subject":"Error contract","status":"open","region":"eu","participants":["qa-c6b44d87d0dd","qa-8be9ce6c4c19"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.484682583Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-64b10dd4-0a61-4bac-9f3c-9ce144f0e274

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64b10dd4-0a61-4bac-9f3c-9ce144f0e274
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64b10dd4-0a61-4bac-9f3c-9ce144f0e274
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
Content-Length: 255

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts/me","correlationId":"qa-64b10dd4-0a61-4bac-9f3c-9ce144f0e274"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9c5f7c62-d892-4984-80b1-252bac8d82ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c5f7c62-d892-4984-80b1-252bac8d82ec
Content-Type: application/json

--- request body ---
{"handle":"qa-8be9ce6c4c19","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c5f7c62-d892-4984-80b1-252bac8d82ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0069f61b-ee81-4992-925a-0bc0ad7635d7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-785e4929-f3ef-4f02-9e01-2e0630a8c986

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-785e4929-f3ef-4f02-9e01-2e0630a8c986
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-785e4929-f3ef-4f02-9e01-2e0630a8c986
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
correlation: qa-48fa5ca7-0540-4c40-9fe1-8217272e1729

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48fa5ca7-0540-4c40-9fe1-8217272e1729
Content-Type: application/json

--- request body ---
{"handle":"qa-8be9ce6c4c19","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48fa5ca7-0540-4c40-9fe1-8217272e1729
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-48fa5ca7-0540-4c40-9fe1-8217272e1729"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2add08a0-43d9-4c74-b6d7-d808c86fc3ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2add08a0-43d9-4c74-b6d7-d808c86fc3ec
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2add08a0-43d9-4c74-b6d7-d808c86fc3ec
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
correlation: qa-0fe67358-7117-4218-a0bf-f674df819b53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fe67358-7117-4218-a0bf-f674df819b53
Content-Type: application/json

--- request body ---
{"handle":"qa-c6b44d87d0dd","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fe67358-7117-4218-a0bf-f674df819b53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fe67358-7117-4218-a0bf-f674df819b53"}
```
