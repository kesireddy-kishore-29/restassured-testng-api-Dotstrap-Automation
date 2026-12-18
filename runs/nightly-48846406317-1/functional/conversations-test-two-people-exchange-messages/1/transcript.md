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
| 1 | `POST /v1/accounts` | 201 | 332 | `qa-da082864-3d24-4994-95e7-834e25cf8759` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-9be09889-07f9-4153-a98e-433fcc064cbc` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-768e2b20-4cf3-42ae-8b3a-b65afef7d9c6` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-d5f75ed6-4544-4d70-8dc5-3aa6d31ffc1e` |
| 5 | `POST /v1/auth/token` | 200 | 11 | `qa-d98fa75a-7f18-4ef7-be2d-5b9749735589` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 39 | `qa-2d28f39c-de76-4188-987c-16573b9079ff` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 20 | `qa-f5397e2a-4517-4e0e-842b-c1918a37183d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-f82ebdff-a8ba-4c1a-8246-55064d167455` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-03183495-f234-4427-9052-f6057f8f491a` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d28aefe7-ee05-40a2-9c2b-135e6534942d` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-747764ca-9b8b-4d0e-9c82-b5fc8b5175b3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-da082864-3d24-4994-95e7-834e25cf8759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da082864-3d24-4994-95e7-834e25cf8759
Content-Type: application/json

--- request body ---
{"handle":"qa-079893f5c31f","displayName":"QA 079893f5c31f","password":"****","region":"eu"}

--- response: 201 in 332 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-da082864-3d24-4994-95e7-834e25cf8759
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-079893f5c31f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_257c6d9f-bfbf-44ac-ac90-7ac0ac21dd19","handle":"qa-079893f5c31f","displayName":"QA 079893f5c31f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.860428396Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9be09889-07f9-4153-a98e-433fcc064cbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be09889-07f9-4153-a98e-433fcc064cbc
Content-Type: application/json

--- request body ---
{"handle":"qa-6419873bbff3","displayName":"QA 6419873bbff3","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9be09889-07f9-4153-a98e-433fcc064cbc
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
Location: /v1/accounts/qa-6419873bbff3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_65cc0836-b469-42b5-9936-5ed170bdd542","handle":"qa-6419873bbff3","displayName":"QA 6419873bbff3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:09.177971142Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-768e2b20-4cf3-42ae-8b3a-b65afef7d9c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-768e2b20-4cf3-42ae-8b3a-b65afef7d9c6
Content-Type: application/json

--- request body ---
{"handle":"qa-079893f5c31f","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-768e2b20-4cf3-42ae-8b3a-b65afef7d9c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_257c6d9f-bfbf-44ac-ac90-7ac0ac21dd19"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d5f75ed6-4544-4d70-8dc5-3aa6d31ffc1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5f75ed6-4544-4d70-8dc5-3aa6d31ffc1e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6419873bbff3","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 52 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5f75ed6-4544-4d70-8dc5-3aa6d31ffc1e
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
Location: /v1/conversations/cnv_1de1169e-857f-4080-88c6-869cca040e98
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_1de1169e-857f-4080-88c6-869cca040e98","subject":"Lunch?","status":"open","region":"eu","participants":["qa-079893f5c31f","qa-6419873bbff3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:09.304305145Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d98fa75a-7f18-4ef7-be2d-5b9749735589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d98fa75a-7f18-4ef7-be2d-5b9749735589
Content-Type: application/json

--- request body ---
{"handle":"qa-6419873bbff3","password":"****"}

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d98fa75a-7f18-4ef7-be2d-5b9749735589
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_65cc0836-b469-42b5-9936-5ed170bdd542"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_1de1169e-857f-4080-88c6-869cca040e98/messages
correlation: qa-2d28f39c-de76-4188-987c-16573b9079ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d28f39c-de76-4188-987c-16573b9079ff
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d28f39c-de76-4188-987c-16573b9079ff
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

{"id":"msg_e18f2530-d574-44b7-aced-0de78e092d00","conversationId":"cnv_1de1169e-857f-4080-88c6-869cca040e98","sender":"qa-6419873bbff3","body":"Friday works","createdAt":"2026-12-11T18:22:09.410276255Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_1de1169e-857f-4080-88c6-869cca040e98/messages
correlation: qa-f5397e2a-4517-4e0e-842b-c1918a37183d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5397e2a-4517-4e0e-842b-c1918a37183d
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5397e2a-4517-4e0e-842b-c1918a37183d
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

{"items":[{"id":"msg_1b484028-d8e0-4486-aefb-6ab5cf715f87","conversationId":"cnv_1de1169e-857f-4080-88c6-869cca040e98","sender":"qa-079893f5c31f","body":"Free on Friday?","createdAt":"2026-12-11T18:22:09.304511706Z"},{"id":"msg_e18f2530-d574-44b7-aced-0de78e092d00","conversationId":"cnv_1de1169e-857f-4080-88c6-869cca040e98","sender":"qa-6419873bbff3","body":"Friday works","createdAt":"2026-12-11T18:22:09.410276255Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f82ebdff-a8ba-4c1a-8246-55064d167455

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f82ebdff-a8ba-4c1a-8246-55064d167455
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f82ebdff-a8ba-4c1a-8246-55064d167455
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
correlation: qa-03183495-f234-4427-9052-f6057f8f491a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03183495-f234-4427-9052-f6057f8f491a
Content-Type: application/json

--- request body ---
{"handle":"qa-6419873bbff3","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03183495-f234-4427-9052-f6057f8f491a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03183495-f234-4427-9052-f6057f8f491a"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d28aefe7-ee05-40a2-9c2b-135e6534942d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d28aefe7-ee05-40a2-9c2b-135e6534942d
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d28aefe7-ee05-40a2-9c2b-135e6534942d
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
correlation: qa-747764ca-9b8b-4d0e-9c82-b5fc8b5175b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-747764ca-9b8b-4d0e-9c82-b5fc8b5175b3
Content-Type: application/json

--- request body ---
{"handle":"qa-079893f5c31f","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-747764ca-9b8b-4d0e-9c82-b5fc8b5175b3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-747764ca-9b8b-4d0e-9c82-b5fc8b5175b3"}
```
