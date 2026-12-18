# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-153d3d49-8b71-4abf-91a4-441af870c3f1` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-b24635c2-903b-4c0f-af5e-c6713ccd4dde` |
| 3 | `POST /v1/accounts` | 201 | 22 | `qa-ddf5098e-90d5-4941-b74c-e7d187eea529` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-8a3718cd-f884-4c8a-b4b1-84455a2c4259` |
| 5 | `POST /v1/conversations` | 201 | 9 | `qa-69477580-c503-4776-9ec6-fe068a85431f` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-120aee97-308c-43d7-b0b7-1c5e4c1f8d4b` |
| 7 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-1a77790c-d6d0-4362-bcf3-c6d4f3fa752b` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 48 | `qa-84835b1a-4d37-440b-b90f-571abd720784` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 8 | `qa-6429bfaf-c11b-44ea-986f-f94e4b471a24` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e538aae8-b41b-4be5-9976-3bc191f17043` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-b3c38ba4-1338-4e93-85da-9c1ca07ac9ab` |
| 12 | `POST /v1/auth/token` | 200 | 7 | `qa-e233d1ef-325e-4f20-bf0a-d94181fd4a24` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-bc214906-e47d-4fb6-9f8f-bacaeffbc9b8` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-044000ad-8c02-402c-bb80-922faacc01bc` |
| 15 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ca19e41f-d4a6-4fbf-9939-43475b957ffd` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-55dc51e5-9996-474f-b163-97da634b399d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-153d3d49-8b71-4abf-91a4-441af870c3f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-153d3d49-8b71-4abf-91a4-441af870c3f1
Content-Type: application/json

--- request body ---
{"handle":"qa-9b704549cb1a","displayName":"QA 9b704549cb1a","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-153d3d49-8b71-4abf-91a4-441af870c3f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Location: /v1/accounts/qa-9b704549cb1a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2c92c6f3-88c2-476c-8716-c54f9e16c695","handle":"qa-9b704549cb1a","displayName":"QA 9b704549cb1a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.191200340Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b24635c2-903b-4c0f-af5e-c6713ccd4dde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b24635c2-903b-4c0f-af5e-c6713ccd4dde
Content-Type: application/json

--- request body ---
{"handle":"qa-4a26a8d8da89","displayName":"QA 4a26a8d8da89","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-b24635c2-903b-4c0f-af5e-c6713ccd4dde
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-4a26a8d8da89
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c725e1fe-6e42-49b0-a149-37534080ac78","handle":"qa-4a26a8d8da89","displayName":"QA 4a26a8d8da89","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.238132134Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-ddf5098e-90d5-4941-b74c-e7d187eea529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddf5098e-90d5-4941-b74c-e7d187eea529
Content-Type: application/json

--- request body ---
{"handle":"qa-f4dedab88f3b","displayName":"QA f4dedab88f3b","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-ddf5098e-90d5-4941-b74c-e7d187eea529
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-f4dedab88f3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5122d4b9-9c7a-4bb4-b74a-4c1d64e37c2e","handle":"qa-f4dedab88f3b","displayName":"QA f4dedab88f3b","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.272974139Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-8a3718cd-f884-4c8a-b4b1-84455a2c4259

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a3718cd-f884-4c8a-b4b1-84455a2c4259
Content-Type: application/json

--- request body ---
{"handle":"qa-9b704549cb1a","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a3718cd-f884-4c8a-b4b1-84455a2c4259
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2c92c6f3-88c2-476c-8716-c54f9e16c695"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-69477580-c503-4776-9ec6-fe068a85431f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69477580-c503-4776-9ec6-fe068a85431f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4a26a8d8da89","subject":"Private","message":"Just us"}

--- response: 201 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-69477580-c503-4776-9ec6-fe068a85431f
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
Location: /v1/conversations/cnv_a4c521a8-590e-426a-bd64-cd679d40d820
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_a4c521a8-590e-426a-bd64-cd679d40d820","subject":"Private","status":"open","region":"eu","participants":["qa-9b704549cb1a","qa-4a26a8d8da89"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:45.338721824Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-120aee97-308c-43d7-b0b7-1c5e4c1f8d4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-120aee97-308c-43d7-b0b7-1c5e4c1f8d4b
Content-Type: application/json

--- request body ---
{"handle":"qa-f4dedab88f3b","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-120aee97-308c-43d7-b0b7-1c5e4c1f8d4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5122d4b9-9c7a-4bb4-b74a-4c1d64e37c2e"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_a4c521a8-590e-426a-bd64-cd679d40d820
correlation: qa-1a77790c-d6d0-4362-bcf3-c6d4f3fa752b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a77790c-d6d0-4362-bcf3-c6d4f3fa752b
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a77790c-d6d0-4362-bcf3-c6d4f3fa752b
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a4c521a8-590e-426a-bd64-cd679d40d820","correlationId":"qa-1a77790c-d6d0-4362-bcf3-c6d4f3fa752b"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a4c521a8-590e-426a-bd64-cd679d40d820/messages
correlation: qa-84835b1a-4d37-440b-b90f-571abd720784

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84835b1a-4d37-440b-b90f-571abd720784
Content-Type: application/json

--- response: 403 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84835b1a-4d37-440b-b90f-571abd720784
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a4c521a8-590e-426a-bd64-cd679d40d820/messages","correlationId":"qa-84835b1a-4d37-440b-b90f-571abd720784"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_a4c521a8-590e-426a-bd64-cd679d40d820/messages
correlation: qa-6429bfaf-c11b-44ea-986f-f94e4b471a24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6429bfaf-c11b-44ea-986f-f94e4b471a24
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6429bfaf-c11b-44ea-986f-f94e4b471a24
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a4c521a8-590e-426a-bd64-cd679d40d820/messages","correlationId":"qa-6429bfaf-c11b-44ea-986f-f94e4b471a24"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e538aae8-b41b-4be5-9976-3bc191f17043

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e538aae8-b41b-4be5-9976-3bc191f17043
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e538aae8-b41b-4be5-9976-3bc191f17043
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-b3c38ba4-1338-4e93-85da-9c1ca07ac9ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3c38ba4-1338-4e93-85da-9c1ca07ac9ab
Content-Type: application/json

--- request body ---
{"handle":"qa-f4dedab88f3b","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3c38ba4-1338-4e93-85da-9c1ca07ac9ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3c38ba4-1338-4e93-85da-9c1ca07ac9ab"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-e233d1ef-325e-4f20-bf0a-d94181fd4a24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e233d1ef-325e-4f20-bf0a-d94181fd4a24
Content-Type: application/json

--- request body ---
{"handle":"qa-4a26a8d8da89","password":"****"}

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e233d1ef-325e-4f20-bf0a-d94181fd4a24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c725e1fe-6e42-49b0-a149-37534080ac78"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bc214906-e47d-4fb6-9f8f-bacaeffbc9b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc214906-e47d-4fb6-9f8f-bacaeffbc9b8
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bc214906-e47d-4fb6-9f8f-bacaeffbc9b8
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-044000ad-8c02-402c-bb80-922faacc01bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-044000ad-8c02-402c-bb80-922faacc01bc
Content-Type: application/json

--- request body ---
{"handle":"qa-4a26a8d8da89","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-044000ad-8c02-402c-bb80-922faacc01bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-044000ad-8c02-402c-bb80-922faacc01bc"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca19e41f-d4a6-4fbf-9939-43475b957ffd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca19e41f-d4a6-4fbf-9939-43475b957ffd
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca19e41f-d4a6-4fbf-9939-43475b957ffd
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-55dc51e5-9996-474f-b163-97da634b399d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55dc51e5-9996-474f-b163-97da634b399d
Content-Type: application/json

--- request body ---
{"handle":"qa-9b704549cb1a","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55dc51e5-9996-474f-b163-97da634b399d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-55dc51e5-9996-474f-b163-97da634b399d"}
```
