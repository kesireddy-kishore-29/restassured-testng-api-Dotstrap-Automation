# Transcript: Every operation in the OpenAPI document answers as documented (checked per response)

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#everyOperationConformsToTheOpenApiDocument` |
| Features | FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 23 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 372 | `qa-b80c28d4-6dab-4ff1-a32b-e110ae8a2a25` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-ac6ba0c7-e067-4f67-9a86-f9d300928eb0` |
| 3 | `GET /health` | 200 | 38 | `qa-0fc92891-8745-47fe-846b-304946ca3796` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-496c1fe9-69ea-404b-b280-a29a3834b58d` |
| 5 | `GET /v1/accounts/me` | 200 | 15 | `qa-3453974e-8c9d-44a1-bec8-e2455cf83c7a` |
| 6 | `PATCH /v1/accounts/me` | 200 | 17 | `qa-2d1134c5-e90d-4964-9ba4-e5bf11349a31` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 11 | `qa-bb099bb8-f776-4439-8a53-9f3773f38d24` |
| 8 | `POST /v1/conversations` | 201 | 10 | `qa-45e7f222-9ec4-44ef-bb96-7af029ff046e` |
| 9 | `GET /v1/conversations` | 200 | 13 | `qa-8eceb91e-e205-4ca5-9c81-60d04dfae9f3` |
| 10 | `POST /v1/auth/token` | 200 | 13 | `qa-cf237f4b-a285-413f-bb27-023bc33baa4e` |
| 11 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-169af33d-6483-424e-bd04-8c5bc3c11001` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 13 | `qa-157f2e6b-70e3-4384-9306-5af927e71bd1` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-260e10fa-8b68-472f-b606-e682cc2d742a` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 19 | `qa-8747e28e-a5b6-4523-a617-9eea76d11485` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 14 | `qa-c2dde5b6-34e8-4de1-b21c-fe853060b871` |
| 16 | `GET /v1/credits/balance` | 200 | 19 | `qa-8f1cdd3c-d562-408b-9b59-51cb1e1cc6df` |
| 17 | `GET /v1/credits/ledger` | 200 | 8 | `qa-e2037a46-ce4d-4a51-8d11-3a4b70e7a1e3` |
| 18 | `POST /v1/credits/purchases` | 201 | 26 | `qa-dc3b11ce-f246-4bf6-b3b0-de4493cd0d1a` |
| 19 | `GET /v1/admin/stats` | 403 | 12 | `qa-c78b3aee-6f55-4814-8fd7-e3a56179746f` |
| 20 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-ffcf79af-9c97-45ee-82e2-27834d7343ee` |
| 21 | `POST /v1/auth/token` | 401 | 7 | `qa-7e49cfb1-c99f-46d0-9961-b3816a8359ea` |
| 22 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-acb44d4b-faf8-40ff-a3d7-70efced2a114` |
| 23 | `POST /v1/auth/token` | 401 | 17 | `qa-36825b00-c395-4393-a7d2-1c30ce4f1ead` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b80c28d4-6dab-4ff1-a32b-e110ae8a2a25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b80c28d4-6dab-4ff1-a32b-e110ae8a2a25
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d33c36bd1f","displayName":"QA a2d33c36bd1f","password":"****","region":"eu"}

--- response: 201 in 372 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b80c28d4-6dab-4ff1-a32b-e110ae8a2a25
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
Location: /v1/accounts/qa-a2d33c36bd1f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b69fbae1-7116-44a2-8866-98685a21a330","handle":"qa-a2d33c36bd1f","displayName":"QA a2d33c36bd1f","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.123844975Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ac6ba0c7-e067-4f67-9a86-f9d300928eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac6ba0c7-e067-4f67-9a86-f9d300928eb0
Content-Type: application/json

--- request body ---
{"handle":"qa-6e1a0d2dfc90","displayName":"QA 6e1a0d2dfc90","password":"****","region":"us"}

--- response: 201 in 34 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac6ba0c7-e067-4f67-9a86-f9d300928eb0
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
Location: /v1/accounts/qa-6e1a0d2dfc90
X-Served-Region: us
Content-Length: 181

{"id":"acc_14f29a8f-3073-4818-9db5-f39014a1d5eb","handle":"qa-6e1a0d2dfc90","displayName":"QA 6e1a0d2dfc90","region":"us","role":"user","createdAt":"2026-12-06T10:33:00.462058709Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-0fc92891-8745-47fe-846b-304946ca3796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fc92891-8745-47fe-846b-304946ca3796
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fc92891-8745-47fe-846b-304946ca3796
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-496c1fe9-69ea-404b-b280-a29a3834b58d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-496c1fe9-69ea-404b-b280-a29a3834b58d
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d33c36bd1f","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-496c1fe9-69ea-404b-b280-a29a3834b58d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b69fbae1-7116-44a2-8866-98685a21a330"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-3453974e-8c9d-44a1-bec8-e2455cf83c7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3453974e-8c9d-44a1-bec8-e2455cf83c7a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3453974e-8c9d-44a1-bec8-e2455cf83c7a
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
Content-Length: 181

{"id":"acc_b69fbae1-7116-44a2-8866-98685a21a330","handle":"qa-a2d33c36bd1f","displayName":"QA a2d33c36bd1f","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.123844975Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2d1134c5-e90d-4964-9ba4-e5bf11349a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d1134c5-e90d-4964-9ba4-e5bf11349a31
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d1134c5-e90d-4964-9ba4-e5bf11349a31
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
Content-Length: 178

{"id":"acc_b69fbae1-7116-44a2-8866-98685a21a330","handle":"qa-a2d33c36bd1f","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.123844975Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-6e1a0d2dfc90
correlation: qa-bb099bb8-f776-4439-8a53-9f3773f38d24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb099bb8-f776-4439-8a53-9f3773f38d24
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb099bb8-f776-4439-8a53-9f3773f38d24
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
Content-Length: 74

{"handle":"qa-6e1a0d2dfc90","displayName":"QA 6e1a0d2dfc90","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-45e7f222-9ec4-44ef-bb96-7af029ff046e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45e7f222-9ec4-44ef-bb96-7af029ff046e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6e1a0d2dfc90","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-45e7f222-9ec4-44ef-bb96-7af029ff046e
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
Location: /v1/conversations/cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35
X-Data-Region: us
Content-Length: 238

{"id":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a2d33c36bd1f","qa-6e1a0d2dfc90"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:00.708247038Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-8eceb91e-e205-4ca5-9c81-60d04dfae9f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eceb91e-e205-4ca5-9c81-60d04dfae9f3
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8eceb91e-e205-4ca5-9c81-60d04dfae9f3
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
Content-Length: 260

{"items":[{"id":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a2d33c36bd1f","qa-6e1a0d2dfc90"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:00.708247038Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-cf237f4b-a285-413f-bb27-023bc33baa4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf237f4b-a285-413f-bb27-023bc33baa4e
Content-Type: application/json

--- request body ---
{"handle":"qa-6e1a0d2dfc90","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf237f4b-a285-413f-bb27-023bc33baa4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14f29a8f-3073-4818-9db5-f39014a1d5eb"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35
correlation: qa-169af33d-6483-424e-bd04-8c5bc3c11001

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-169af33d-6483-424e-bd04-8c5bc3c11001
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-169af33d-6483-424e-bd04-8c5bc3c11001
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a2d33c36bd1f","qa-6e1a0d2dfc90"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-06T10:33:00.708247038Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35/messages
correlation: qa-157f2e6b-70e3-4384-9306-5af927e71bd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-157f2e6b-70e3-4384-9306-5af927e71bd1
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-157f2e6b-70e3-4384-9306-5af927e71bd1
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
X-Served-Region: us
Content-Length: 215

{"items":[{"id":"msg_8e05ff7a-e7f1-44c2-8e6e-5af6c68b3679","conversationId":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","sender":"qa-a2d33c36bd1f","body":"Hi","createdAt":"2026-12-06T10:33:00.708264150Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35/messages
correlation: qa-260e10fa-8b68-472f-b606-e682cc2d742a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-260e10fa-8b68-472f-b606-e682cc2d742a
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-260e10fa-8b68-472f-b606-e682cc2d742a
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
X-Served-Region: us
Content-Length: 196

{"id":"msg_936b6cf1-2f5b-4d26-9b36-bafb20f5a19f","conversationId":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","sender":"qa-6e1a0d2dfc90","body":"Reply","createdAt":"2026-12-06T10:33:00.820352914Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35/read
correlation: qa-8747e28e-a5b6-4523-a617-9eea76d11485

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8747e28e-a5b6-4523-a617-9eea76d11485
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8747e28e-a5b6-4523-a617-9eea76d11485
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
Content-Length: 77

{"conversationId":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35/close
correlation: qa-c2dde5b6-34e8-4de1-b21c-fe853060b871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2dde5b6-34e8-4de1-b21c-fe853060b871
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2dde5b6-34e8-4de1-b21c-fe853060b871
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-a2d33c36bd1f","qa-6e1a0d2dfc90"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-06T10:33:00.708247038Z","closedAt":"2026-12-06T10:33:00.868217720Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-8f1cdd3c-d562-408b-9b59-51cb1e1cc6df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f1cdd3c-d562-408b-9b59-51cb1e1cc6df
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f1cdd3c-d562-408b-9b59-51cb1e1cc6df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_b69fbae1-7116-44a2-8866-98685a21a330"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-e2037a46-ce4d-4a51-8d11-3a4b70e7a1e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2037a46-ce4d-4a51-8d11-3a4b70e7a1e3
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2037a46-ce4d-4a51-8d11-3a4b70e7a1e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 393

{"items":[{"id":"led_2db7b405-2f8c-4214-8589-b50103870fc1","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-06T10:33:00.123859124Z"},{"id":"led_59fe0284-f2b4-463d-9ad3-2a663d4cab27","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_0ab6088c-6cf6-4c3d-8836-8ca5b7763f35","createdAt":"2026-12-06T10:33:00.708225876Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dc3b11ce-f246-4bf6-b3b0-de4493cd0d1a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3c20236a6ded488a9c394e8dc133451f
X-Correlation-Id: qa-dc3b11ce-f246-4bf6-b3b0-de4493cd0d1a
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 26 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc3b11ce-f246-4bf6-b3b0-de4493cd0d1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_1dc3c7cc-d53f-4dd8-b0e6-a24836a43e10
Content-Length: 144

{"id":"pur_1dc3c7cc-d53f-4dd8-b0e6-a24836a43e10","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-06T10:33:00.949507668Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-c78b3aee-6f55-4814-8fd7-e3a56179746f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c78b3aee-6f55-4814-8fd7-e3a56179746f
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c78b3aee-6f55-4814-8fd7-e3a56179746f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-c78b3aee-6f55-4814-8fd7-e3a56179746f"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffcf79af-9c97-45ee-82e2-27834d7343ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffcf79af-9c97-45ee-82e2-27834d7343ee
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffcf79af-9c97-45ee-82e2-27834d7343ee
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
X-Served-Region: us
```

## 21. POST /v1/auth/token

```text
#21 POST http://localhost:7070/v1/auth/token
correlation: qa-7e49cfb1-c99f-46d0-9961-b3816a8359ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e49cfb1-c99f-46d0-9961-b3816a8359ea
Content-Type: application/json

--- request body ---
{"handle":"qa-6e1a0d2dfc90","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e49cfb1-c99f-46d0-9961-b3816a8359ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7e49cfb1-c99f-46d0-9961-b3816a8359ea"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-acb44d4b-faf8-40ff-a3d7-70efced2a114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acb44d4b-faf8-40ff-a3d7-70efced2a114
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-acb44d4b-faf8-40ff-a3d7-70efced2a114
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
```

## 23. POST /v1/auth/token

```text
#23 POST http://localhost:7070/v1/auth/token
correlation: qa-36825b00-c395-4393-a7d2-1c30ce4f1ead

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36825b00-c395-4393-a7d2-1c30ce4f1ead
Content-Type: application/json

--- request body ---
{"handle":"qa-a2d33c36bd1f","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36825b00-c395-4393-a7d2-1c30ce4f1ead
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36825b00-c395-4393-a7d2-1c30ce4f1ead"}
```
