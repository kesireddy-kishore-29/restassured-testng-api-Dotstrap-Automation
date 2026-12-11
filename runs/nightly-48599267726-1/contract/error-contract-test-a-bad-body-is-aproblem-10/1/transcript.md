# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-08f695b3-9736-4599-9a8a-faf880ce9503` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-a91ecdf7-7a09-4411-b762-3e707e461fe3` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-969c6628-6d73-41a8-86d6-bbdcd8af0d7f` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-a7e14f12-ee0b-45ae-b3e2-76c494fe44e4` |
| 5 | `POST /v1/conversations` | 415 | 11 | `qa-3b5a93ae-be23-4e8b-b2f0-1f79f9f81ab2` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-fc6fcb71-bb58-4a09-99e1-7b296bd27f77` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-6dd25ca0-c09a-45a7-b31c-1f4922e0e1ab` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-e30e0bc5-2e62-488a-9fb6-ebf9ae5c39b6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-5cb9894d-e3ba-4b60-8165-54e00213e1cb` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-f90e4b86-a68b-42df-b256-b656ae5ea5ce` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-08f695b3-9736-4599-9a8a-faf880ce9503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08f695b3-9736-4599-9a8a-faf880ce9503
Content-Type: application/json

--- request body ---
{"handle":"qa-d7c73d7fd9c7","displayName":"QA d7c73d7fd9c7","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-08f695b3-9736-4599-9a8a-faf880ce9503
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Location: /v1/accounts/qa-d7c73d7fd9c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_26d80dab-0521-40a3-be4a-0788e104d987","handle":"qa-d7c73d7fd9c7","displayName":"QA d7c73d7fd9c7","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.167014498Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a91ecdf7-7a09-4411-b762-3e707e461fe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a91ecdf7-7a09-4411-b762-3e707e461fe3
Content-Type: application/json

--- request body ---
{"handle":"qa-8a2e584ef5ed","displayName":"QA 8a2e584ef5ed","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a91ecdf7-7a09-4411-b762-3e707e461fe3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Location: /v1/accounts/qa-8a2e584ef5ed
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddfba2e8-6902-45b6-88c6-35c827ed9e73","handle":"qa-8a2e584ef5ed","displayName":"QA 8a2e584ef5ed","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.187588685Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-969c6628-6d73-41a8-86d6-bbdcd8af0d7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-969c6628-6d73-41a8-86d6-bbdcd8af0d7f
Content-Type: application/json

--- request body ---
{"handle":"qa-d7c73d7fd9c7","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-969c6628-6d73-41a8-86d6-bbdcd8af0d7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_26d80dab-0521-40a3-be4a-0788e104d987"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a7e14f12-ee0b-45ae-b3e2-76c494fe44e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7e14f12-ee0b-45ae-b3e2-76c494fe44e4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8a2e584ef5ed","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7e14f12-ee0b-45ae-b3e2-76c494fe44e4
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
Location: /v1/conversations/cnv_9fd2bbd5-d6f2-43ce-b926-7629becd887a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9fd2bbd5-d6f2-43ce-b926-7629becd887a","subject":"Error contract","status":"open","region":"eu","participants":["qa-d7c73d7fd9c7","qa-8a2e584ef5ed"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.275388231Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3b5a93ae-be23-4e8b-b2f0-1f79f9f81ab2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b5a93ae-be23-4e8b-b2f0-1f79f9f81ab2
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b5a93ae-be23-4e8b-b2f0-1f79f9f81ab2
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-3b5a93ae-be23-4e8b-b2f0-1f79f9f81ab2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fc6fcb71-bb58-4a09-99e1-7b296bd27f77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc6fcb71-bb58-4a09-99e1-7b296bd27f77
Content-Type: application/json

--- request body ---
{"handle":"qa-8a2e584ef5ed","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc6fcb71-bb58-4a09-99e1-7b296bd27f77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddfba2e8-6902-45b6-88c6-35c827ed9e73"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6dd25ca0-c09a-45a7-b31c-1f4922e0e1ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dd25ca0-c09a-45a7-b31c-1f4922e0e1ab
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6dd25ca0-c09a-45a7-b31c-1f4922e0e1ab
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
correlation: qa-e30e0bc5-2e62-488a-9fb6-ebf9ae5c39b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e30e0bc5-2e62-488a-9fb6-ebf9ae5c39b6
Content-Type: application/json

--- request body ---
{"handle":"qa-8a2e584ef5ed","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e30e0bc5-2e62-488a-9fb6-ebf9ae5c39b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e30e0bc5-2e62-488a-9fb6-ebf9ae5c39b6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5cb9894d-e3ba-4b60-8165-54e00213e1cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cb9894d-e3ba-4b60-8165-54e00213e1cb
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5cb9894d-e3ba-4b60-8165-54e00213e1cb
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
correlation: qa-f90e4b86-a68b-42df-b256-b656ae5ea5ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f90e4b86-a68b-42df-b256-b656ae5ea5ce
Content-Type: application/json

--- request body ---
{"handle":"qa-d7c73d7fd9c7","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f90e4b86-a68b-42df-b256-b656ae5ea5ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f90e4b86-a68b-42df-b256-b656ae5ea5ce"}
```
