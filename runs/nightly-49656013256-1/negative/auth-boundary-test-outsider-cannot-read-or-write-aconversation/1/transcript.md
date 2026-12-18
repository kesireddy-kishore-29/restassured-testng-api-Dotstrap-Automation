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
| 1 | `POST /v1/accounts` | 201 | 395 | `qa-cfc33fee-1707-41ae-b46c-a2675f012a5a` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-ac6f9493-40a4-47ac-bf9f-8aad0e5bfd2f` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-5f7aec58-0598-4e01-a4e8-d3cfbbfc3e39` |
| 4 | `POST /v1/auth/token` | 200 | 49 | `qa-6833a8a6-724d-4835-a8d8-449038dae387` |
| 5 | `POST /v1/conversations` | 201 | 38 | `qa-218ee9b8-8c46-4dd5-80b9-22028e2c0c56` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-e9240129-82fb-4a64-afdb-d391c6494182` |
| 7 | `GET /v1/conversations/{id}` | 403 | 34 | `qa-cec394a6-682c-401c-8818-a58b39fbceb3` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 18 | `qa-79e50716-f371-4231-9fc5-36195cdc08b9` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 21 | `qa-da069bb6-7234-4abc-a67c-e73aa621d02f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-c687f075-3262-47a2-a7c5-bf01c5f63824` |
| 11 | `POST /v1/auth/token` | 401 | 18 | `qa-2f0a5734-87c9-4b95-8c96-34a77de80868` |
| 12 | `POST /v1/auth/token` | 200 | 25 | `qa-545293a3-5103-4869-8c88-54f4ddf6e6c5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-fa89ee13-147e-4a23-8b81-ce898ed7dc09` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-e633c360-4d9e-4cf7-825b-b0233de8c7e9` |
| 15 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-0e7d0041-0772-4f7d-bcfb-8411bca5467d` |
| 16 | `POST /v1/auth/token` | 401 | 12 | `qa-6a6d9975-7337-4ec7-8bb4-2897359ff21c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cfc33fee-1707-41ae-b46c-a2675f012a5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfc33fee-1707-41ae-b46c-a2675f012a5a
Content-Type: application/json

--- request body ---
{"handle":"qa-cb369c7610b8","displayName":"QA cb369c7610b8","password":"****","region":"eu"}

--- response: 201 in 395 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfc33fee-1707-41ae-b46c-a2675f012a5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 11
Location: /v1/accounts/qa-cb369c7610b8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a58ddc5-4bc8-4c33-b864-f6bb4f87f39e","handle":"qa-cb369c7610b8","displayName":"QA cb369c7610b8","region":"eu","role":"user","createdAt":"2026-12-15T21:50:25.175828401Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ac6f9493-40a4-47ac-bf9f-8aad0e5bfd2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac6f9493-40a4-47ac-bf9f-8aad0e5bfd2f
Content-Type: application/json

--- request body ---
{"handle":"qa-a7075faf6512","displayName":"QA a7075faf6512","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac6f9493-40a4-47ac-bf9f-8aad0e5bfd2f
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
Location: /v1/accounts/qa-a7075faf6512
X-Served-Region: eu
Content-Length: 181

{"id":"acc_806f6949-3c6c-44e2-9c26-832472ed0906","handle":"qa-a7075faf6512","displayName":"QA a7075faf6512","region":"eu","role":"user","createdAt":"2026-12-15T21:50:25.591002559Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-5f7aec58-0598-4e01-a4e8-d3cfbbfc3e39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f7aec58-0598-4e01-a4e8-d3cfbbfc3e39
Content-Type: application/json

--- request body ---
{"handle":"qa-78e4cfd8cd13","displayName":"QA 78e4cfd8cd13","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f7aec58-0598-4e01-a4e8-d3cfbbfc3e39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-78e4cfd8cd13
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ce3444e-2167-4db1-bdd8-28bf440c8cfa","handle":"qa-78e4cfd8cd13","displayName":"QA 78e4cfd8cd13","region":"eu","role":"user","createdAt":"2026-12-15T21:50:25.642849560Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6833a8a6-724d-4835-a8d8-449038dae387

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6833a8a6-724d-4835-a8d8-449038dae387
Content-Type: application/json

--- request body ---
{"handle":"qa-cb369c7610b8","password":"****"}

--- response: 200 in 49 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6833a8a6-724d-4835-a8d8-449038dae387
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a58ddc5-4bc8-4c33-b864-f6bb4f87f39e"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-218ee9b8-8c46-4dd5-80b9-22028e2c0c56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-218ee9b8-8c46-4dd5-80b9-22028e2c0c56
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a7075faf6512","subject":"Private","message":"Just us"}

--- response: 201 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-218ee9b8-8c46-4dd5-80b9-22028e2c0c56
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
Location: /v1/conversations/cnv_530bc452-f31c-499e-b7ed-edd74dda07ff
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_530bc452-f31c-499e-b7ed-edd74dda07ff","subject":"Private","status":"open","region":"eu","participants":["qa-cb369c7610b8","qa-a7075faf6512"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:25.808944682Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e9240129-82fb-4a64-afdb-d391c6494182

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9240129-82fb-4a64-afdb-d391c6494182
Content-Type: application/json

--- request body ---
{"handle":"qa-78e4cfd8cd13","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9240129-82fb-4a64-afdb-d391c6494182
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ce3444e-2167-4db1-bdd8-28bf440c8cfa"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_530bc452-f31c-499e-b7ed-edd74dda07ff
correlation: qa-cec394a6-682c-401c-8818-a58b39fbceb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cec394a6-682c-401c-8818-a58b39fbceb3
Content-Type: application/json

--- response: 403 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cec394a6-682c-401c-8818-a58b39fbceb3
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_530bc452-f31c-499e-b7ed-edd74dda07ff","correlationId":"qa-cec394a6-682c-401c-8818-a58b39fbceb3"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_530bc452-f31c-499e-b7ed-edd74dda07ff/messages
correlation: qa-79e50716-f371-4231-9fc5-36195cdc08b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79e50716-f371-4231-9fc5-36195cdc08b9
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79e50716-f371-4231-9fc5-36195cdc08b9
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_530bc452-f31c-499e-b7ed-edd74dda07ff/messages","correlationId":"qa-79e50716-f371-4231-9fc5-36195cdc08b9"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_530bc452-f31c-499e-b7ed-edd74dda07ff/messages
correlation: qa-da069bb6-7234-4abc-a67c-e73aa621d02f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da069bb6-7234-4abc-a67c-e73aa621d02f
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-da069bb6-7234-4abc-a67c-e73aa621d02f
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_530bc452-f31c-499e-b7ed-edd74dda07ff/messages","correlationId":"qa-da069bb6-7234-4abc-a67c-e73aa621d02f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c687f075-3262-47a2-a7c5-bf01c5f63824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c687f075-3262-47a2-a7c5-bf01c5f63824
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c687f075-3262-47a2-a7c5-bf01c5f63824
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
correlation: qa-2f0a5734-87c9-4b95-8c96-34a77de80868

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f0a5734-87c9-4b95-8c96-34a77de80868
Content-Type: application/json

--- request body ---
{"handle":"qa-78e4cfd8cd13","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f0a5734-87c9-4b95-8c96-34a77de80868
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f0a5734-87c9-4b95-8c96-34a77de80868"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-545293a3-5103-4869-8c88-54f4ddf6e6c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-545293a3-5103-4869-8c88-54f4ddf6e6c5
Content-Type: application/json

--- request body ---
{"handle":"qa-a7075faf6512","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-545293a3-5103-4869-8c88-54f4ddf6e6c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_806f6949-3c6c-44e2-9c26-832472ed0906"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa89ee13-147e-4a23-8b81-ce898ed7dc09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa89ee13-147e-4a23-8b81-ce898ed7dc09
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa89ee13-147e-4a23-8b81-ce898ed7dc09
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
correlation: qa-e633c360-4d9e-4cf7-825b-b0233de8c7e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e633c360-4d9e-4cf7-825b-b0233de8c7e9
Content-Type: application/json

--- request body ---
{"handle":"qa-a7075faf6512","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e633c360-4d9e-4cf7-825b-b0233de8c7e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e633c360-4d9e-4cf7-825b-b0233de8c7e9"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0e7d0041-0772-4f7d-bcfb-8411bca5467d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e7d0041-0772-4f7d-bcfb-8411bca5467d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0e7d0041-0772-4f7d-bcfb-8411bca5467d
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-6a6d9975-7337-4ec7-8bb4-2897359ff21c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a6d9975-7337-4ec7-8bb4-2897359ff21c
Content-Type: application/json

--- request body ---
{"handle":"qa-cb369c7610b8","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a6d9975-7337-4ec7-8bb4-2897359ff21c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a6d9975-7337-4ec7-8bb4-2897359ff21c"}
```
