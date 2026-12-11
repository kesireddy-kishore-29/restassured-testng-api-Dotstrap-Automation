# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 373 | `qa-b4d19d4e-57b1-44d6-b4f7-5fde5633283c` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-e5c052f9-e2f6-47e4-8d13-9c035130192a` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-ede96e0f-2ebf-413e-8cb6-3a523833b723` |
| 4 | `POST /v1/conversations` | 201 | 75 | `qa-f00329e0-c490-44e5-9b88-59d1f0d8427e` |
| 5 | `GET /v1/conversations` | 200 | 26 | `qa-ecc51024-16f4-4914-8ade-e618f384620d` |
| 6 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-d612e242-0648-4059-9a2c-d199cd71d8f7` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-1d70f532-dda7-4ce8-b587-f1b109374e5b` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 11 | `qa-52d6887b-aa07-4bcf-bd86-eb9a2a4373d3` |
| 9 | `POST /v1/auth/token` | 200 | 11 | `qa-cd3d6875-5b50-4b06-aaed-213c9eee2750` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 11 | `qa-770fd014-7f5f-418b-bd5f-69796bf9a81e` |
| 11 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-5a5fdf43-60a4-4370-ba79-3afa4c138947` |
| 12 | `POST /v1/auth/token` | 401 | 8 | `qa-0bb6332b-6925-4c7f-8bb3-37f926adde3a` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-7519b000-58c0-4fd8-831d-53357e7d0c57` |
| 14 | `POST /v1/auth/token` | 401 | 9 | `qa-123a1838-7086-4ec2-8ae9-531fe76f4a01` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b4d19d4e-57b1-44d6-b4f7-5fde5633283c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4d19d4e-57b1-44d6-b4f7-5fde5633283c
Content-Type: application/json

--- request body ---
{"handle":"qa-4c5c8f2d2ebe","displayName":"QA 4c5c8f2d2ebe","password":"****","region":"eu"}

--- response: 201 in 373 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4d19d4e-57b1-44d6-b4f7-5fde5633283c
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
Location: /v1/accounts/qa-4c5c8f2d2ebe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9f02dced-713f-4c06-8049-8ddf84f01f55","handle":"qa-4c5c8f2d2ebe","displayName":"QA 4c5c8f2d2ebe","region":"eu","role":"user","createdAt":"2026-12-08T13:25:16.613408893Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e5c052f9-e2f6-47e4-8d13-9c035130192a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5c052f9-e2f6-47e4-8d13-9c035130192a
Content-Type: application/json

--- request body ---
{"handle":"qa-c55c349f5170","displayName":"QA c55c349f5170","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5c052f9-e2f6-47e4-8d13-9c035130192a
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
Location: /v1/accounts/qa-c55c349f5170
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2654d1bc-d700-48cd-a20f-3d699093cc59","handle":"qa-c55c349f5170","displayName":"QA c55c349f5170","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.089666318Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ede96e0f-2ebf-413e-8cb6-3a523833b723

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ede96e0f-2ebf-413e-8cb6-3a523833b723
Content-Type: application/json

--- request body ---
{"handle":"qa-4c5c8f2d2ebe","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ede96e0f-2ebf-413e-8cb6-3a523833b723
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9f02dced-713f-4c06-8049-8ddf84f01f55"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f00329e0-c490-44e5-9b88-59d1f0d8427e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f00329e0-c490-44e5-9b88-59d1f0d8427e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c55c349f5170","subject":"Contract check","message":"Hello"}

--- response: 201 in 75 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f00329e0-c490-44e5-9b88-59d1f0d8427e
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
Location: /v1/conversations/cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5","subject":"Contract check","status":"open","region":"eu","participants":["qa-4c5c8f2d2ebe","qa-c55c349f5170"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.215832084Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-ecc51024-16f4-4914-8ade-e618f384620d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc51024-16f4-4914-8ade-e618f384620d
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecc51024-16f4-4914-8ade-e618f384620d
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
Content-Length: 259

{"items":[{"id":"cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5","subject":"Contract check","status":"open","region":"eu","participants":["qa-4c5c8f2d2ebe","qa-c55c349f5170"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.215832084Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5
correlation: qa-d612e242-0648-4059-9a2c-d199cd71d8f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d612e242-0648-4059-9a2c-d199cd71d8f7
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d612e242-0648-4059-9a2c-d199cd71d8f7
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5","subject":"Contract check","status":"open","region":"eu","participants":["qa-4c5c8f2d2ebe","qa-c55c349f5170"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.215832084Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5/messages
correlation: qa-1d70f532-dda7-4ce8-b587-f1b109374e5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d70f532-dda7-4ce8-b587-f1b109374e5b
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d70f532-dda7-4ce8-b587-f1b109374e5b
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
Content-Length: 197

{"id":"msg_aaa4171a-1cf9-4345-8cd4-eff12908f62f","conversationId":"cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5","sender":"qa-4c5c8f2d2ebe","body":"Second","createdAt":"2026-12-08T13:25:17.401204798Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5/messages
correlation: qa-52d6887b-aa07-4bcf-bd86-eb9a2a4373d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52d6887b-aa07-4bcf-bd86-eb9a2a4373d3
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-52d6887b-aa07-4bcf-bd86-eb9a2a4373d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_8fd1ed2a-736b-42f7-8c3e-f79ce4cbad4a","conversationId":"cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5","sender":"qa-4c5c8f2d2ebe","body":"Hello","createdAt":"2026-12-08T13:25:17.216128965Z"},{"id":"msg_aaa4171a-1cf9-4345-8cd4-eff12908f62f","conversationId":"cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5","sender":"qa-4c5c8f2d2ebe","body":"Second","createdAt":"2026-12-08T13:25:17.401204798Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-cd3d6875-5b50-4b06-aaed-213c9eee2750

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd3d6875-5b50-4b06-aaed-213c9eee2750
Content-Type: application/json

--- request body ---
{"handle":"qa-c55c349f5170","password":"****"}

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd3d6875-5b50-4b06-aaed-213c9eee2750
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2654d1bc-d700-48cd-a20f-3d699093cc59"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5/read
correlation: qa-770fd014-7f5f-418b-bd5f-69796bf9a81e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-770fd014-7f5f-418b-bd5f-69796bf9a81e
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-770fd014-7f5f-418b-bd5f-69796bf9a81e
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
Content-Length: 77

{"conversationId":"cnv_2536ac23-7f89-47d8-8603-7ec59fc27ba5","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a5fdf43-60a4-4370-ba79-3afa4c138947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a5fdf43-60a4-4370-ba79-3afa4c138947
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a5fdf43-60a4-4370-ba79-3afa4c138947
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-0bb6332b-6925-4c7f-8bb3-37f926adde3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bb6332b-6925-4c7f-8bb3-37f926adde3a
Content-Type: application/json

--- request body ---
{"handle":"qa-c55c349f5170","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bb6332b-6925-4c7f-8bb3-37f926adde3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0bb6332b-6925-4c7f-8bb3-37f926adde3a"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7519b000-58c0-4fd8-831d-53357e7d0c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7519b000-58c0-4fd8-831d-53357e7d0c57
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7519b000-58c0-4fd8-831d-53357e7d0c57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-123a1838-7086-4ec2-8ae9-531fe76f4a01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-123a1838-7086-4ec2-8ae9-531fe76f4a01
Content-Type: application/json

--- request body ---
{"handle":"qa-4c5c8f2d2ebe","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-123a1838-7086-4ec2-8ae9-531fe76f4a01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-123a1838-7086-4ec2-8ae9-531fe76f4a01"}
```
