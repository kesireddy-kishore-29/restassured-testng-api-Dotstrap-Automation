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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-5567bfc4-5f77-47aa-87ec-a302d4a9bece` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-a3006d85-4fcd-4746-8858-69b19c1e619f` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-34b6e864-e95d-4eec-a8d7-f6d87a0f1aab` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-29b696e2-8d4b-4b5d-b3af-ddc81140e796` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 14 | `qa-beedb934-8eb0-4c54-94c5-7fe34c0583f8` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-d98010dd-667b-422c-acf0-7c8e837770db` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-e78d7168-7804-4ec7-ab0d-b053d4e6deeb` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-aabcf872-e41c-47a8-8995-160a4672d57e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-f4f89ee1-2d7c-4139-b980-bd06e0c0024a` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-c11a890d-6d61-446c-9e63-d56dab08fa6e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5567bfc4-5f77-47aa-87ec-a302d4a9bece

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5567bfc4-5f77-47aa-87ec-a302d4a9bece
Content-Type: application/json

--- request body ---
{"handle":"qa-cd494f72694f","displayName":"QA cd494f72694f","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5567bfc4-5f77-47aa-87ec-a302d4a9bece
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
Location: /v1/accounts/qa-cd494f72694f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_00dad597-363c-4efc-995a-d22b9c2449da","handle":"qa-cd494f72694f","displayName":"QA cd494f72694f","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.830982766Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a3006d85-4fcd-4746-8858-69b19c1e619f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3006d85-4fcd-4746-8858-69b19c1e619f
Content-Type: application/json

--- request body ---
{"handle":"qa-a695eb6e63e0","displayName":"QA a695eb6e63e0","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3006d85-4fcd-4746-8858-69b19c1e619f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Location: /v1/accounts/qa-a695eb6e63e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_00e8310a-f2a2-47cb-9de4-83007ad205e6","handle":"qa-a695eb6e63e0","displayName":"QA a695eb6e63e0","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.881738193Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-34b6e864-e95d-4eec-a8d7-f6d87a0f1aab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34b6e864-e95d-4eec-a8d7-f6d87a0f1aab
Content-Type: application/json

--- request body ---
{"handle":"qa-cd494f72694f","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-34b6e864-e95d-4eec-a8d7-f6d87a0f1aab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00dad597-363c-4efc-995a-d22b9c2449da"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-29b696e2-8d4b-4b5d-b3af-ddc81140e796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29b696e2-8d4b-4b5d-b3af-ddc81140e796
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a695eb6e63e0","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-29b696e2-8d4b-4b5d-b3af-ddc81140e796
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
Location: /v1/conversations/cnv_1d00ae4f-47b1-4707-8305-fea6255e0613
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1d00ae4f-47b1-4707-8305-fea6255e0613","subject":"Error contract","status":"open","region":"eu","participants":["qa-cd494f72694f","qa-a695eb6e63e0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.932810794Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1d00ae4f-47b1-4707-8305-fea6255e0613/messages
correlation: qa-beedb934-8eb0-4c54-94c5-7fe34c0583f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-beedb934-8eb0-4c54-94c5-7fe34c0583f8
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-beedb934-8eb0-4c54-94c5-7fe34c0583f8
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_1d00ae4f-47b1-4707-8305-fea6255e0613/messages","correlationId":"qa-beedb934-8eb0-4c54-94c5-7fe34c0583f8","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d98010dd-667b-422c-acf0-7c8e837770db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d98010dd-667b-422c-acf0-7c8e837770db
Content-Type: application/json

--- request body ---
{"handle":"qa-a695eb6e63e0","password":"****"}

--- response: 200 in 65 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d98010dd-667b-422c-acf0-7c8e837770db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00e8310a-f2a2-47cb-9de4-83007ad205e6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e78d7168-7804-4ec7-ab0d-b053d4e6deeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e78d7168-7804-4ec7-ab0d-b053d4e6deeb
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e78d7168-7804-4ec7-ab0d-b053d4e6deeb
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
correlation: qa-aabcf872-e41c-47a8-8995-160a4672d57e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aabcf872-e41c-47a8-8995-160a4672d57e
Content-Type: application/json

--- request body ---
{"handle":"qa-a695eb6e63e0","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aabcf872-e41c-47a8-8995-160a4672d57e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aabcf872-e41c-47a8-8995-160a4672d57e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4f89ee1-2d7c-4139-b980-bd06e0c0024a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4f89ee1-2d7c-4139-b980-bd06e0c0024a
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4f89ee1-2d7c-4139-b980-bd06e0c0024a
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
correlation: qa-c11a890d-6d61-446c-9e63-d56dab08fa6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c11a890d-6d61-446c-9e63-d56dab08fa6e
Content-Type: application/json

--- request body ---
{"handle":"qa-cd494f72694f","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c11a890d-6d61-446c-9e63-d56dab08fa6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c11a890d-6d61-446c-9e63-d56dab08fa6e"}
```
