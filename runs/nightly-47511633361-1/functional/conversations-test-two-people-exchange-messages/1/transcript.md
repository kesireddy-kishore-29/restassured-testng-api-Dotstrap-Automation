# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 342 | `qa-85e11aec-297a-460e-aeaf-0de8f7e5422d` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-6827349f-1f45-4d66-ac23-21ebb3118b48` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-74b60476-f01f-4f79-8089-c8993d59b6c3` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-d04d4176-e92b-4add-8e29-83fd6ad8248b` |
| 5 | `POST /v1/auth/token` | 200 | 34 | `qa-69ea2ae5-48d4-49f5-9759-298d690ba3e9` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-6334f2d4-30f8-4497-8749-5e595dc6187f` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 21 | `qa-2a4be2f5-9672-49a5-884a-b4fa132070af` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-74daa9ff-351b-4f91-ba7b-b987c5e55680` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-5858a321-84a8-4588-ae2a-1a7e14352537` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f810cac9-6e63-4787-8d02-7c1a9bd25b17` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-27faced6-7c00-4510-bf6b-8a7a7a357730` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-85e11aec-297a-460e-aeaf-0de8f7e5422d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85e11aec-297a-460e-aeaf-0de8f7e5422d
Content-Type: application/json

--- request body ---
{"handle":"qa-f82ab40bd5d6","displayName":"QA f82ab40bd5d6","password":"****","region":"eu"}

--- response: 201 in 342 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-85e11aec-297a-460e-aeaf-0de8f7e5422d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-f82ab40bd5d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0ab456a-77c0-4bfb-a10a-37c4601102f1","handle":"qa-f82ab40bd5d6","displayName":"QA f82ab40bd5d6","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.503874475Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6827349f-1f45-4d66-ac23-21ebb3118b48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6827349f-1f45-4d66-ac23-21ebb3118b48
Content-Type: application/json

--- request body ---
{"handle":"qa-36c1e41d8ac7","displayName":"QA 36c1e41d8ac7","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6827349f-1f45-4d66-ac23-21ebb3118b48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-36c1e41d8ac7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bade9c9a-6124-4958-9e6d-1189748d2d61","handle":"qa-36c1e41d8ac7","displayName":"QA 36c1e41d8ac7","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.821294207Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-74b60476-f01f-4f79-8089-c8993d59b6c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74b60476-f01f-4f79-8089-c8993d59b6c3
Content-Type: application/json

--- request body ---
{"handle":"qa-f82ab40bd5d6","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-74b60476-f01f-4f79-8089-c8993d59b6c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0ab456a-77c0-4bfb-a10a-37c4601102f1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d04d4176-e92b-4add-8e29-83fd6ad8248b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d04d4176-e92b-4add-8e29-83fd6ad8248b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-36c1e41d8ac7","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d04d4176-e92b-4add-8e29-83fd6ad8248b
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
Location: /v1/conversations/cnv_73309641-a89e-4551-8397-b13c7da5684f
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_73309641-a89e-4551-8397-b13c7da5684f","subject":"Lunch?","status":"open","region":"eu","participants":["qa-f82ab40bd5d6","qa-36c1e41d8ac7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:44.957174462Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-69ea2ae5-48d4-49f5-9759-298d690ba3e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69ea2ae5-48d4-49f5-9759-298d690ba3e9
Content-Type: application/json

--- request body ---
{"handle":"qa-36c1e41d8ac7","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-69ea2ae5-48d4-49f5-9759-298d690ba3e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bade9c9a-6124-4958-9e6d-1189748d2d61"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_73309641-a89e-4551-8397-b13c7da5684f/messages
correlation: qa-6334f2d4-30f8-4497-8749-5e595dc6187f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6334f2d4-30f8-4497-8749-5e595dc6187f
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-6334f2d4-30f8-4497-8749-5e595dc6187f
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
Content-Length: 203

{"id":"msg_bcda4e78-7f36-4bc6-8d8a-2a8edac8d695","conversationId":"cnv_73309641-a89e-4551-8397-b13c7da5684f","sender":"qa-36c1e41d8ac7","body":"Friday works","createdAt":"2026-12-05T10:53:45.122727615Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_73309641-a89e-4551-8397-b13c7da5684f/messages
correlation: qa-2a4be2f5-9672-49a5-884a-b4fa132070af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a4be2f5-9672-49a5-884a-b4fa132070af
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a4be2f5-9672-49a5-884a-b4fa132070af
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
Content-Length: 432

{"items":[{"id":"msg_98c56b4b-6912-49fc-912d-80a4fae87231","conversationId":"cnv_73309641-a89e-4551-8397-b13c7da5684f","sender":"qa-f82ab40bd5d6","body":"Free on Friday?","createdAt":"2026-12-05T10:53:44.957453022Z"},{"id":"msg_bcda4e78-7f36-4bc6-8d8a-2a8edac8d695","conversationId":"cnv_73309641-a89e-4551-8397-b13c7da5684f","sender":"qa-36c1e41d8ac7","body":"Friday works","createdAt":"2026-12-05T10:53:45.122727615Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-74daa9ff-351b-4f91-ba7b-b987c5e55680

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74daa9ff-351b-4f91-ba7b-b987c5e55680
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-74daa9ff-351b-4f91-ba7b-b987c5e55680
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
correlation: qa-5858a321-84a8-4588-ae2a-1a7e14352537

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5858a321-84a8-4588-ae2a-1a7e14352537
Content-Type: application/json

--- request body ---
{"handle":"qa-36c1e41d8ac7","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5858a321-84a8-4588-ae2a-1a7e14352537
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5858a321-84a8-4588-ae2a-1a7e14352537"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f810cac9-6e63-4787-8d02-7c1a9bd25b17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f810cac9-6e63-4787-8d02-7c1a9bd25b17
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f810cac9-6e63-4787-8d02-7c1a9bd25b17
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-27faced6-7c00-4510-bf6b-8a7a7a357730

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27faced6-7c00-4510-bf6b-8a7a7a357730
Content-Type: application/json

--- request body ---
{"handle":"qa-f82ab40bd5d6","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27faced6-7c00-4510-bf6b-8a7a7a357730
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-27faced6-7c00-4510-bf6b-8a7a7a357730"}
```
