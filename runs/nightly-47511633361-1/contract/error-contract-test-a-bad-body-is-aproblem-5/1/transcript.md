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
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-f04feaf5-66d8-4359-9bad-1d550f03c1d9` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-1f602a78-ba63-438a-8e6b-62558bd38aea` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-bbb38cf3-91fa-4a48-b787-ebfdcc9fcf78` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-c8535eb7-6897-4e5e-ba04-63a0082f14d0` |
| 5 | `POST /v1/accounts` | 422 | 23 | `qa-53475c35-0a9f-4565-99b7-8b3edd7cc17e` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-0b78e2ba-ebf0-4729-a0c1-f21bd2ae6489` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-b98dc1da-2b76-4e51-8a2c-4aaa2b8bf19a` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-f4b4b293-e87c-4876-bbd6-88d54363fe7c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-87b8636e-62d1-4aee-b92c-649b4337a1c2` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-e86129ae-117f-4ba0-bfc0-8fc656e3cb4c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f04feaf5-66d8-4359-9bad-1d550f03c1d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f04feaf5-66d8-4359-9bad-1d550f03c1d9
Content-Type: application/json

--- request body ---
{"handle":"qa-865f26782afe","displayName":"QA 865f26782afe","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-f04feaf5-66d8-4359-9bad-1d550f03c1d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Location: /v1/accounts/qa-865f26782afe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b34a6dab-d63c-47e7-9ac9-7a407fad1a56","handle":"qa-865f26782afe","displayName":"QA 865f26782afe","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.533610751Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1f602a78-ba63-438a-8e6b-62558bd38aea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f602a78-ba63-438a-8e6b-62558bd38aea
Content-Type: application/json

--- request body ---
{"handle":"qa-c016dd0f0871","displayName":"QA c016dd0f0871","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f602a78-ba63-438a-8e6b-62558bd38aea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Location: /v1/accounts/qa-c016dd0f0871
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0a6dce5f-df43-44f6-b48c-0818ad90ff48","handle":"qa-c016dd0f0871","displayName":"QA c016dd0f0871","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.590019346Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bbb38cf3-91fa-4a48-b787-ebfdcc9fcf78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbb38cf3-91fa-4a48-b787-ebfdcc9fcf78
Content-Type: application/json

--- request body ---
{"handle":"qa-865f26782afe","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbb38cf3-91fa-4a48-b787-ebfdcc9fcf78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b34a6dab-d63c-47e7-9ac9-7a407fad1a56"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c8535eb7-6897-4e5e-ba04-63a0082f14d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8535eb7-6897-4e5e-ba04-63a0082f14d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c016dd0f0871","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8535eb7-6897-4e5e-ba04-63a0082f14d0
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
Location: /v1/conversations/cnv_67c90350-f8b0-4a47-b591-94cddd716e6d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_67c90350-f8b0-4a47-b591-94cddd716e6d","subject":"Error contract","status":"open","region":"eu","participants":["qa-865f26782afe","qa-c016dd0f0871"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.667272480Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-53475c35-0a9f-4565-99b7-8b3edd7cc17e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53475c35-0a9f-4565-99b7-8b3edd7cc17e
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53475c35-0a9f-4565-99b7-8b3edd7cc17e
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-53475c35-0a9f-4565-99b7-8b3edd7cc17e","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0b78e2ba-ebf0-4729-a0c1-f21bd2ae6489

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b78e2ba-ebf0-4729-a0c1-f21bd2ae6489
Content-Type: application/json

--- request body ---
{"handle":"qa-c016dd0f0871","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b78e2ba-ebf0-4729-a0c1-f21bd2ae6489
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a6dce5f-df43-44f6-b48c-0818ad90ff48"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b98dc1da-2b76-4e51-8a2c-4aaa2b8bf19a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b98dc1da-2b76-4e51-8a2c-4aaa2b8bf19a
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b98dc1da-2b76-4e51-8a2c-4aaa2b8bf19a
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
correlation: qa-f4b4b293-e87c-4876-bbd6-88d54363fe7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4b4b293-e87c-4876-bbd6-88d54363fe7c
Content-Type: application/json

--- request body ---
{"handle":"qa-c016dd0f0871","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4b4b293-e87c-4876-bbd6-88d54363fe7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4b4b293-e87c-4876-bbd6-88d54363fe7c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87b8636e-62d1-4aee-b92c-649b4337a1c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87b8636e-62d1-4aee-b92c-649b4337a1c2
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87b8636e-62d1-4aee-b92c-649b4337a1c2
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
correlation: qa-e86129ae-117f-4ba0-bfc0-8fc656e3cb4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e86129ae-117f-4ba0-bfc0-8fc656e3cb4c
Content-Type: application/json

--- request body ---
{"handle":"qa-865f26782afe","password":"****"}

--- response: 401 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e86129ae-117f-4ba0-bfc0-8fc656e3cb4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e86129ae-117f-4ba0-bfc0-8fc656e3cb4c"}
```
