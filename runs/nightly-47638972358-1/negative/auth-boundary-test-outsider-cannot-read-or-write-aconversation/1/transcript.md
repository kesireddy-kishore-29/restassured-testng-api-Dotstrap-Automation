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
| 1 | `POST /v1/accounts` | 201 | 361 | `qa-acbf7657-023c-48c4-a92e-0ef61a896002` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-57a2b56d-cd5c-46ea-8ed4-4659b669ea72` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-a17d57c0-10d1-4d38-9d2e-1a6afa827248` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-5c3b1667-a07c-4452-8694-1e5d7ff66eea` |
| 5 | `POST /v1/conversations` | 201 | 18 | `qa-f80da47c-c7f5-4bfa-bb51-20ed21e732a1` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-6848b1e2-4c79-4a64-95ea-d8eafa4b745f` |
| 7 | `GET /v1/conversations/{id}` | 403 | 17 | `qa-70e9bcd8-aa08-4a04-b1bb-0c29bc6db6aa` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 28 | `qa-b9cb1ef7-2af8-4dbd-801f-8b2ede13c24a` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 16 | `qa-8bb9e4e1-03f3-4a4f-80e8-90cba882f792` |
| 10 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-94f01dca-99ff-45ac-9e0e-1b4f7137b0ce` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-084c2865-57e6-4ca7-8d6c-561264937153` |
| 12 | `POST /v1/auth/token` | 200 | 22 | `qa-35fdb2f6-860e-4e49-afad-34825975a87b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-e5e0c31d-f258-4815-bc96-f778bdf91851` |
| 14 | `POST /v1/auth/token` | 401 | 13 | `qa-0ad98f20-ff6f-43e8-8603-1cf21058c06d` |
| 15 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-70c5cff1-9add-4e34-bc47-c53ae67305b4` |
| 16 | `POST /v1/auth/token` | 401 | 11 | `qa-8f2ac9cf-9fb2-41b9-ba5f-590ebb43127a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-acbf7657-023c-48c4-a92e-0ef61a896002

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acbf7657-023c-48c4-a92e-0ef61a896002
Content-Type: application/json

--- request body ---
{"handle":"qa-94f38ad24457","displayName":"QA 94f38ad24457","password":"****","region":"eu"}

--- response: 201 in 361 ms ---
Date: Sun, 06 Dec 2026 10:32:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-acbf7657-023c-48c4-a92e-0ef61a896002
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-94f38ad24457
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6145b0c-bf91-4d29-8e25-bdb995120968","handle":"qa-94f38ad24457","displayName":"QA 94f38ad24457","region":"eu","role":"user","createdAt":"2026-12-06T10:32:50.638497432Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-57a2b56d-cd5c-46ea-8ed4-4659b669ea72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57a2b56d-cd5c-46ea-8ed4-4659b669ea72
Content-Type: application/json

--- request body ---
{"handle":"qa-7b7c2e0d266a","displayName":"QA 7b7c2e0d266a","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sun, 06 Dec 2026 10:32:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-57a2b56d-cd5c-46ea-8ed4-4659b669ea72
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
Location: /v1/accounts/qa-7b7c2e0d266a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b94c38ff-431b-4447-9118-3f1e03ed2bc1","handle":"qa-7b7c2e0d266a","displayName":"QA 7b7c2e0d266a","region":"eu","role":"user","createdAt":"2026-12-06T10:32:50.957503414Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-a17d57c0-10d1-4d38-9d2e-1a6afa827248

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a17d57c0-10d1-4d38-9d2e-1a6afa827248
Content-Type: application/json

--- request body ---
{"handle":"qa-4290a4c3526b","displayName":"QA 4290a4c3526b","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sun, 06 Dec 2026 10:32:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a17d57c0-10d1-4d38-9d2e-1a6afa827248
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
Location: /v1/accounts/qa-4290a4c3526b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5104c0ed-968b-4cc2-a598-a2d82188385c","handle":"qa-4290a4c3526b","displayName":"QA 4290a4c3526b","region":"eu","role":"user","createdAt":"2026-12-06T10:32:51.000530709Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5c3b1667-a07c-4452-8694-1e5d7ff66eea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c3b1667-a07c-4452-8694-1e5d7ff66eea
Content-Type: application/json

--- request body ---
{"handle":"qa-94f38ad24457","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c3b1667-a07c-4452-8694-1e5d7ff66eea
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6145b0c-bf91-4d29-8e25-bdb995120968"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f80da47c-c7f5-4bfa-bb51-20ed21e732a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f80da47c-c7f5-4bfa-bb51-20ed21e732a1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7b7c2e0d266a","subject":"Private","message":"Just us"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-f80da47c-c7f5-4bfa-bb51-20ed21e732a1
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
Location: /v1/conversations/cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd","subject":"Private","status":"open","region":"eu","participants":["qa-94f38ad24457","qa-7b7c2e0d266a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:51.084891096Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6848b1e2-4c79-4a64-95ea-d8eafa4b745f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6848b1e2-4c79-4a64-95ea-d8eafa4b745f
Content-Type: application/json

--- request body ---
{"handle":"qa-4290a4c3526b","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6848b1e2-4c79-4a64-95ea-d8eafa4b745f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5104c0ed-968b-4cc2-a598-a2d82188385c"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd
correlation: qa-70e9bcd8-aa08-4a04-b1bb-0c29bc6db6aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70e9bcd8-aa08-4a04-b1bb-0c29bc6db6aa
Content-Type: application/json

--- response: 403 in 17 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70e9bcd8-aa08-4a04-b1bb-0c29bc6db6aa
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd","correlationId":"qa-70e9bcd8-aa08-4a04-b1bb-0c29bc6db6aa"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd/messages
correlation: qa-b9cb1ef7-2af8-4dbd-801f-8b2ede13c24a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9cb1ef7-2af8-4dbd-801f-8b2ede13c24a
Content-Type: application/json

--- response: 403 in 28 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9cb1ef7-2af8-4dbd-801f-8b2ede13c24a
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd/messages","correlationId":"qa-b9cb1ef7-2af8-4dbd-801f-8b2ede13c24a"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd/messages
correlation: qa-8bb9e4e1-03f3-4a4f-80e8-90cba882f792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bb9e4e1-03f3-4a4f-80e8-90cba882f792
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bb9e4e1-03f3-4a4f-80e8-90cba882f792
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_4f747c23-02fe-4ead-9657-36ef5b1070fd/messages","correlationId":"qa-8bb9e4e1-03f3-4a4f-80e8-90cba882f792"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-94f01dca-99ff-45ac-9e0e-1b4f7137b0ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94f01dca-99ff-45ac-9e0e-1b4f7137b0ce
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-94f01dca-99ff-45ac-9e0e-1b4f7137b0ce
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
correlation: qa-084c2865-57e6-4ca7-8d6c-561264937153

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-084c2865-57e6-4ca7-8d6c-561264937153
Content-Type: application/json

--- request body ---
{"handle":"qa-4290a4c3526b","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-084c2865-57e6-4ca7-8d6c-561264937153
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-084c2865-57e6-4ca7-8d6c-561264937153"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-35fdb2f6-860e-4e49-afad-34825975a87b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35fdb2f6-860e-4e49-afad-34825975a87b
Content-Type: application/json

--- request body ---
{"handle":"qa-7b7c2e0d266a","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-35fdb2f6-860e-4e49-afad-34825975a87b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b94c38ff-431b-4447-9118-3f1e03ed2bc1"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e5e0c31d-f258-4815-bc96-f778bdf91851

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5e0c31d-f258-4815-bc96-f778bdf91851
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e5e0c31d-f258-4815-bc96-f778bdf91851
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
correlation: qa-0ad98f20-ff6f-43e8-8603-1cf21058c06d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ad98f20-ff6f-43e8-8603-1cf21058c06d
Content-Type: application/json

--- request body ---
{"handle":"qa-7b7c2e0d266a","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ad98f20-ff6f-43e8-8603-1cf21058c06d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ad98f20-ff6f-43e8-8603-1cf21058c06d"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70c5cff1-9add-4e34-bc47-c53ae67305b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70c5cff1-9add-4e34-bc47-c53ae67305b4
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70c5cff1-9add-4e34-bc47-c53ae67305b4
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
correlation: qa-8f2ac9cf-9fb2-41b9-ba5f-590ebb43127a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f2ac9cf-9fb2-41b9-ba5f-590ebb43127a
Content-Type: application/json

--- request body ---
{"handle":"qa-94f38ad24457","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f2ac9cf-9fb2-41b9-ba5f-590ebb43127a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f2ac9cf-9fb2-41b9-ba5f-590ebb43127a"}
```
