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
| 1 | `POST /v1/accounts` | 201 | 75 | `qa-3272d7d6-f3df-48cb-b462-a4ae99c72704` |
| 2 | `POST /v1/accounts` | 201 | 56 | `qa-cae67881-4cb1-49e3-93c7-ed51703625f9` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-37661362-7a1c-4d5d-bce5-26176ffc8704` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-1a5d95e7-0d69-4e55-a77f-8921df660b80` |
| 5 | `POST /v1/accounts` | 422 | 30 | `qa-0d118a89-2573-44d1-b141-d6641f4fe380` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-d8018567-f4d0-4834-9dd2-67c21c54d6c3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-5e80bdfb-c46d-4b8c-b844-20894579ceb0` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-64a69f01-4b10-4b89-b401-23056de34704` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-08e96aaa-ebec-44a4-aafa-2a15a75fd21b` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-e01feb38-9496-4887-84a4-b0a80302f724` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3272d7d6-f3df-48cb-b462-a4ae99c72704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3272d7d6-f3df-48cb-b462-a4ae99c72704
Content-Type: application/json

--- request body ---
{"handle":"qa-e82f1c6e4a63","displayName":"QA e82f1c6e4a63","password":"****","region":"eu"}

--- response: 201 in 75 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3272d7d6-f3df-48cb-b462-a4ae99c72704
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 7
Location: /v1/accounts/qa-e82f1c6e4a63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0638584-47aa-4016-8a3e-5af6b641d5ad","handle":"qa-e82f1c6e4a63","displayName":"QA e82f1c6e4a63","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.837549391Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cae67881-4cb1-49e3-93c7-ed51703625f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cae67881-4cb1-49e3-93c7-ed51703625f9
Content-Type: application/json

--- request body ---
{"handle":"qa-989d30fa2614","displayName":"QA 989d30fa2614","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cae67881-4cb1-49e3-93c7-ed51703625f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 7
Location: /v1/accounts/qa-989d30fa2614
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6db39842-9670-48c6-8d28-f6270713fe9b","handle":"qa-989d30fa2614","displayName":"QA 989d30fa2614","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.931407488Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-37661362-7a1c-4d5d-bce5-26176ffc8704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37661362-7a1c-4d5d-bce5-26176ffc8704
Content-Type: application/json

--- request body ---
{"handle":"qa-e82f1c6e4a63","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-37661362-7a1c-4d5d-bce5-26176ffc8704
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0638584-47aa-4016-8a3e-5af6b641d5ad"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1a5d95e7-0d69-4e55-a77f-8921df660b80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a5d95e7-0d69-4e55-a77f-8921df660b80
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-989d30fa2614","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a5d95e7-0d69-4e55-a77f-8921df660b80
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
Location: /v1/conversations/cnv_fb5e0fb4-3da3-412c-8118-853376d7bb26
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fb5e0fb4-3da3-412c-8118-853376d7bb26","subject":"Error contract","status":"open","region":"eu","participants":["qa-e82f1c6e4a63","qa-989d30fa2614"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.030646232Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-0d118a89-2573-44d1-b141-d6641f4fe380

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d118a89-2573-44d1-b141-d6641f4fe380
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d118a89-2573-44d1-b141-d6641f4fe380
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-0d118a89-2573-44d1-b141-d6641f4fe380","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d8018567-f4d0-4834-9dd2-67c21c54d6c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8018567-f4d0-4834-9dd2-67c21c54d6c3
Content-Type: application/json

--- request body ---
{"handle":"qa-989d30fa2614","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8018567-f4d0-4834-9dd2-67c21c54d6c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6db39842-9670-48c6-8d28-f6270713fe9b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5e80bdfb-c46d-4b8c-b844-20894579ceb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e80bdfb-c46d-4b8c-b844-20894579ceb0
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5e80bdfb-c46d-4b8c-b844-20894579ceb0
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
correlation: qa-64a69f01-4b10-4b89-b401-23056de34704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a69f01-4b10-4b89-b401-23056de34704
Content-Type: application/json

--- request body ---
{"handle":"qa-989d30fa2614","password":"****"}

--- response: 401 in 29 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64a69f01-4b10-4b89-b401-23056de34704
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64a69f01-4b10-4b89-b401-23056de34704"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08e96aaa-ebec-44a4-aafa-2a15a75fd21b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08e96aaa-ebec-44a4-aafa-2a15a75fd21b
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08e96aaa-ebec-44a4-aafa-2a15a75fd21b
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
correlation: qa-e01feb38-9496-4887-84a4-b0a80302f724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e01feb38-9496-4887-84a4-b0a80302f724
Content-Type: application/json

--- request body ---
{"handle":"qa-e82f1c6e4a63","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e01feb38-9496-4887-84a4-b0a80302f724
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e01feb38-9496-4887-84a4-b0a80302f724"}
```
