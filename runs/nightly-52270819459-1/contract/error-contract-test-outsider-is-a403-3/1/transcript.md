# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 467 | `qa-21d70cdd-6044-44f2-8bf3-9138754c3d66` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-f2045667-a1eb-4ac6-89f3-90a3328984fe` |
| 3 | `POST /v1/accounts` | 201 | 32 | `qa-69e52021-2944-4205-8a82-a3a3b8740054` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-49ec274a-391b-4435-98f1-ac54a8cf99db` |
| 5 | `POST /v1/conversations` | 201 | 34 | `qa-5e1e3659-a239-4cd1-82de-c13bf6ba4602` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-0ac76dce-f1c7-43a6-a889-01603f0accae` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 19 | `qa-0c4c59a4-9e8d-4caf-964b-81c1a0eea2af` |
| 8 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-44714fa1-a058-4b30-8e5d-6c76f514402c` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-a1fd3c9d-cdb4-49cb-9094-2c3258c111b9` |
| 10 | `POST /v1/auth/token` | 200 | 52 | `qa-f8de80b2-0ac1-41cd-8ab7-541089119ad0` |
| 11 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-7562efe4-0d29-4cd9-a0b3-148e44954d8c` |
| 12 | `POST /v1/auth/token` | 401 | 17 | `qa-c036089b-587c-43d2-8b91-3a7bf933bb75` |
| 13 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-1acd2afa-0ed7-4c9b-a8c2-5b8813ef0df5` |
| 14 | `POST /v1/auth/token` | 401 | 19 | `qa-544ececf-c057-44e9-8bc2-d2fc809e0289` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-21d70cdd-6044-44f2-8bf3-9138754c3d66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d70cdd-6044-44f2-8bf3-9138754c3d66
Content-Type: application/json

--- request body ---
{"handle":"qa-82019f028769","displayName":"QA 82019f028769","password":"****","region":"eu"}

--- response: 201 in 467 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-21d70cdd-6044-44f2-8bf3-9138754c3d66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Location: /v1/accounts/qa-82019f028769
X-Served-Region: eu
Content-Length: 181

{"id":"acc_56cf220b-7aac-4dc7-8b89-af628dcc66af","handle":"qa-82019f028769","displayName":"QA 82019f028769","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.959266337Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f2045667-a1eb-4ac6-89f3-90a3328984fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2045667-a1eb-4ac6-89f3-90a3328984fe
Content-Type: application/json

--- request body ---
{"handle":"qa-7fac5bbfb0c9","displayName":"QA 7fac5bbfb0c9","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2045667-a1eb-4ac6-89f3-90a3328984fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-7fac5bbfb0c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4b47c17d-6c93-40ff-a4de-d40edac7e6c6","handle":"qa-7fac5bbfb0c9","displayName":"QA 7fac5bbfb0c9","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.370196531Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-69e52021-2944-4205-8a82-a3a3b8740054

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69e52021-2944-4205-8a82-a3a3b8740054
Content-Type: application/json

--- request body ---
{"handle":"qa-5ce764cf6a8e","displayName":"QA 5ce764cf6a8e","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-69e52021-2944-4205-8a82-a3a3b8740054
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Location: /v1/accounts/qa-5ce764cf6a8e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c602fad-3bb3-4686-9e0a-30e6059dbd98","handle":"qa-5ce764cf6a8e","displayName":"QA 5ce764cf6a8e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.462558250Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-49ec274a-391b-4435-98f1-ac54a8cf99db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49ec274a-391b-4435-98f1-ac54a8cf99db
Content-Type: application/json

--- request body ---
{"handle":"qa-82019f028769","password":"****"}

--- response: 200 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-49ec274a-391b-4435-98f1-ac54a8cf99db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56cf220b-7aac-4dc7-8b89-af628dcc66af"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5e1e3659-a239-4cd1-82de-c13bf6ba4602

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e1e3659-a239-4cd1-82de-c13bf6ba4602
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7fac5bbfb0c9","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e1e3659-a239-4cd1-82de-c13bf6ba4602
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
Location: /v1/conversations/cnv_002f95ae-3732-4fde-a2d0-f60b29ef352c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_002f95ae-3732-4fde-a2d0-f60b29ef352c","subject":"Error contract","status":"open","region":"eu","participants":["qa-82019f028769","qa-7fac5bbfb0c9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.559320829Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0ac76dce-f1c7-43a6-a889-01603f0accae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ac76dce-f1c7-43a6-a889-01603f0accae
Content-Type: application/json

--- request body ---
{"handle":"qa-5ce764cf6a8e","password":"****"}

--- response: 200 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ac76dce-f1c7-43a6-a889-01603f0accae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 549
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c602fad-3bb3-4686-9e0a-30e6059dbd98"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_002f95ae-3732-4fde-a2d0-f60b29ef352c/read
correlation: qa-0c4c59a4-9e8d-4caf-964b-81c1a0eea2af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c4c59a4-9e8d-4caf-964b-81c1a0eea2af
Content-Type: application/json

--- response: 403 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c4c59a4-9e8d-4caf-964b-81c1a0eea2af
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_002f95ae-3732-4fde-a2d0-f60b29ef352c/read","correlationId":"qa-0c4c59a4-9e8d-4caf-964b-81c1a0eea2af"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44714fa1-a058-4b30-8e5d-6c76f514402c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44714fa1-a058-4b30-8e5d-6c76f514402c
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44714fa1-a058-4b30-8e5d-6c76f514402c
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a1fd3c9d-cdb4-49cb-9094-2c3258c111b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1fd3c9d-cdb4-49cb-9094-2c3258c111b9
Content-Type: application/json

--- request body ---
{"handle":"qa-5ce764cf6a8e","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1fd3c9d-cdb4-49cb-9094-2c3258c111b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1fd3c9d-cdb4-49cb-9094-2c3258c111b9"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f8de80b2-0ac1-41cd-8ab7-541089119ad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8de80b2-0ac1-41cd-8ab7-541089119ad0
Content-Type: application/json

--- request body ---
{"handle":"qa-7fac5bbfb0c9","password":"****"}

--- response: 200 in 52 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8de80b2-0ac1-41cd-8ab7-541089119ad0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4b47c17d-6c93-40ff-a4de-d40edac7e6c6"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7562efe4-0d29-4cd9-a0b3-148e44954d8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7562efe4-0d29-4cd9-a0b3-148e44954d8c
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7562efe4-0d29-4cd9-a0b3-148e44954d8c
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-c036089b-587c-43d2-8b91-3a7bf933bb75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c036089b-587c-43d2-8b91-3a7bf933bb75
Content-Type: application/json

--- request body ---
{"handle":"qa-7fac5bbfb0c9","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c036089b-587c-43d2-8b91-3a7bf933bb75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c036089b-587c-43d2-8b91-3a7bf933bb75"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1acd2afa-0ed7-4c9b-a8c2-5b8813ef0df5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1acd2afa-0ed7-4c9b-a8c2-5b8813ef0df5
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1acd2afa-0ed7-4c9b-a8c2-5b8813ef0df5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-544ececf-c057-44e9-8bc2-d2fc809e0289

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-544ececf-c057-44e9-8bc2-d2fc809e0289
Content-Type: application/json

--- request body ---
{"handle":"qa-82019f028769","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-544ececf-c057-44e9-8bc2-d2fc809e0289
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-544ececf-c057-44e9-8bc2-d2fc809e0289"}
```
