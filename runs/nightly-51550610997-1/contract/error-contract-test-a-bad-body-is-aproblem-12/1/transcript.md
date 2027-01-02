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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-dcdb5f89-38b5-4b17-ba63-c41a9fe9ef29` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-37bc6900-0267-4781-a8dc-6f58a7b49125` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-c450cbd8-fa1c-4b92-9d02-2050ed2abccb` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-a80d850d-4bfe-4452-b180-12e26bfca744` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 10 | `qa-e91be764-4e81-4578-bd05-617eb3096406` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-1a6d79da-ce19-4eed-8e80-47e9c6f3d0b1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c994de78-3196-45e4-a3c8-5b977c3cf11f` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-086b9557-92a1-4fc4-881d-a1bfe093104a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-66b9e319-ca4f-4b56-b9d9-b4ee34e4e2eb` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-965f07f3-271f-4940-9213-87a172922b5e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dcdb5f89-38b5-4b17-ba63-c41a9fe9ef29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcdb5f89-38b5-4b17-ba63-c41a9fe9ef29
Content-Type: application/json

--- request body ---
{"handle":"qa-28658601dce7","displayName":"QA 28658601dce7","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcdb5f89-38b5-4b17-ba63-c41a9fe9ef29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Location: /v1/accounts/qa-28658601dce7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3861c17e-c5db-4a35-a412-55698c77067b","handle":"qa-28658601dce7","displayName":"QA 28658601dce7","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.675310456Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-37bc6900-0267-4781-a8dc-6f58a7b49125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37bc6900-0267-4781-a8dc-6f58a7b49125
Content-Type: application/json

--- request body ---
{"handle":"qa-6dc38242bb2a","displayName":"QA 6dc38242bb2a","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-37bc6900-0267-4781-a8dc-6f58a7b49125
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Location: /v1/accounts/qa-6dc38242bb2a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_23081016-7da8-45d5-9c81-1660f69c12f4","handle":"qa-6dc38242bb2a","displayName":"QA 6dc38242bb2a","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.708805101Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c450cbd8-fa1c-4b92-9d02-2050ed2abccb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c450cbd8-fa1c-4b92-9d02-2050ed2abccb
Content-Type: application/json

--- request body ---
{"handle":"qa-28658601dce7","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c450cbd8-fa1c-4b92-9d02-2050ed2abccb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3861c17e-c5db-4a35-a412-55698c77067b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a80d850d-4bfe-4452-b180-12e26bfca744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a80d850d-4bfe-4452-b180-12e26bfca744
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6dc38242bb2a","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a80d850d-4bfe-4452-b180-12e26bfca744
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
Location: /v1/conversations/cnv_d362db70-85d8-478d-b8a0-4b27e2f25f3a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d362db70-85d8-478d-b8a0-4b27e2f25f3a","subject":"Error contract","status":"open","region":"eu","participants":["qa-28658601dce7","qa-6dc38242bb2a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.770815184Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d362db70-85d8-478d-b8a0-4b27e2f25f3a/messages
correlation: qa-e91be764-4e81-4578-bd05-617eb3096406

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e91be764-4e81-4578-bd05-617eb3096406
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e91be764-4e81-4578-bd05-617eb3096406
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_d362db70-85d8-478d-b8a0-4b27e2f25f3a/messages","correlationId":"qa-e91be764-4e81-4578-bd05-617eb3096406"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1a6d79da-ce19-4eed-8e80-47e9c6f3d0b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a6d79da-ce19-4eed-8e80-47e9c6f3d0b1
Content-Type: application/json

--- request body ---
{"handle":"qa-6dc38242bb2a","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a6d79da-ce19-4eed-8e80-47e9c6f3d0b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_23081016-7da8-45d5-9c81-1660f69c12f4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c994de78-3196-45e4-a3c8-5b977c3cf11f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c994de78-3196-45e4-a3c8-5b977c3cf11f
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c994de78-3196-45e4-a3c8-5b977c3cf11f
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
correlation: qa-086b9557-92a1-4fc4-881d-a1bfe093104a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-086b9557-92a1-4fc4-881d-a1bfe093104a
Content-Type: application/json

--- request body ---
{"handle":"qa-6dc38242bb2a","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-086b9557-92a1-4fc4-881d-a1bfe093104a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-086b9557-92a1-4fc4-881d-a1bfe093104a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-66b9e319-ca4f-4b56-b9d9-b4ee34e4e2eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66b9e319-ca4f-4b56-b9d9-b4ee34e4e2eb
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-66b9e319-ca4f-4b56-b9d9-b4ee34e4e2eb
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
correlation: qa-965f07f3-271f-4940-9213-87a172922b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-965f07f3-271f-4940-9213-87a172922b5e
Content-Type: application/json

--- request body ---
{"handle":"qa-28658601dce7","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-965f07f3-271f-4940-9213-87a172922b5e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-965f07f3-271f-4940-9213-87a172922b5e"}
```
