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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-242ae311-3564-475f-a000-bed5ff786b46` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-6f2894da-8aab-4d91-bbe4-dec305f6f55c` |
| 3 | `GET /health` | 200 | 9 | `qa-2b712153-e488-43ad-9ba2-d660f98b91d6` |
| 4 | `POST /v1/auth/token` | 200 | 17 | `qa-06fb5252-f726-4ff1-bcb2-a1b170e45975` |
| 5 | `GET /v1/accounts/me` | 200 | 4 | `qa-48f06c01-66c1-445f-b28a-20c812ed3047` |
| 6 | `PATCH /v1/accounts/me` | 200 | 17 | `qa-1fe4bc0a-e5ec-4506-8495-4d93cf947d23` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 19 | `qa-76313a66-430e-44b1-ab67-829f13ec8925` |
| 8 | `POST /v1/conversations` | 201 | 12 | `qa-ec2e745c-a231-4a07-b162-80e1b866f087` |
| 9 | `GET /v1/conversations` | 200 | 9 | `qa-0c778c6d-f0f9-4a91-a75f-60cc380e4a23` |
| 10 | `POST /v1/auth/token` | 200 | 14 | `qa-84751e94-663f-4255-b1fa-9c6e009382ce` |
| 11 | `GET /v1/conversations/{id}` | 200 | 5 | `qa-239af448-12a4-4ac6-9064-1f454f95a233` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-2d7c7643-f31c-4991-aa7f-5ec832c53d8f` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-dea26765-23af-4522-81f6-c1f8f1772cb6` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-88ebc7a0-4d0f-4435-802c-3b5b74ec9325` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-b95cd8e2-b893-4985-a544-a494b0f8203c` |
| 16 | `GET /v1/credits/balance` | 200 | 11 | `qa-1a3e11b2-b4e3-469a-b6ba-41335eb1dd42` |
| 17 | `GET /v1/credits/ledger` | 200 | 3 | `qa-3bc60d09-b74c-4b30-ad89-862e922aafe3` |
| 18 | `POST /v1/credits/purchases` | 201 | 6 | `qa-b706fb7c-4c65-41cf-8cc4-a3104328b648` |
| 19 | `GET /v1/admin/stats` | 403 | 7 | `qa-7f94d74d-4943-4e56-a571-c6e5c5c2cc6a` |
| 20 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-cf191e72-d80a-4932-89e7-2a336b7d44e5` |
| 21 | `POST /v1/auth/token` | 401 | 7 | `qa-578fb6ea-9a22-4646-a919-eb6ce7e8d777` |
| 22 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-ec4f67aa-5c12-427a-869e-762acb56b8f2` |
| 23 | `POST /v1/auth/token` | 401 | 7 | `qa-4beb2f49-0bdd-48d8-9d39-dbfd2c49ac67` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-242ae311-3564-475f-a000-bed5ff786b46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-242ae311-3564-475f-a000-bed5ff786b46
Content-Type: application/json

--- request body ---
{"handle":"qa-a935aba6c8e8","displayName":"QA a935aba6c8e8","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-242ae311-3564-475f-a000-bed5ff786b46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 5
Location: /v1/accounts/qa-a935aba6c8e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c1187c0-5380-4110-b874-c2befe2e55bc","handle":"qa-a935aba6c8e8","displayName":"QA a935aba6c8e8","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.684311381Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6f2894da-8aab-4d91-bbe4-dec305f6f55c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f2894da-8aab-4d91-bbe4-dec305f6f55c
Content-Type: application/json

--- request body ---
{"handle":"qa-a61db46d92ff","displayName":"QA a61db46d92ff","password":"****","region":"us"}

--- response: 201 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f2894da-8aab-4d91-bbe4-dec305f6f55c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Location: /v1/accounts/qa-a61db46d92ff
X-Served-Region: us
Content-Length: 181

{"id":"acc_13258dd8-c760-4a98-94a0-d033b3ac8cd3","handle":"qa-a61db46d92ff","displayName":"QA a61db46d92ff","region":"us","role":"user","createdAt":"2026-12-31T09:35:28.704750532Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-2b712153-e488-43ad-9ba2-d660f98b91d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b712153-e488-43ad-9ba2-d660f98b91d6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b712153-e488-43ad-9ba2-d660f98b91d6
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
correlation: qa-06fb5252-f726-4ff1-bcb2-a1b170e45975

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06fb5252-f726-4ff1-bcb2-a1b170e45975
Content-Type: application/json

--- request body ---
{"handle":"qa-a935aba6c8e8","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-06fb5252-f726-4ff1-bcb2-a1b170e45975
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c1187c0-5380-4110-b874-c2befe2e55bc"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-48f06c01-66c1-445f-b28a-20c812ed3047

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48f06c01-66c1-445f-b28a-20c812ed3047
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-48f06c01-66c1-445f-b28a-20c812ed3047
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

{"id":"acc_4c1187c0-5380-4110-b874-c2befe2e55bc","handle":"qa-a935aba6c8e8","displayName":"QA a935aba6c8e8","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.684311381Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-1fe4bc0a-e5ec-4506-8495-4d93cf947d23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fe4bc0a-e5ec-4506-8495-4d93cf947d23
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fe4bc0a-e5ec-4506-8495-4d93cf947d23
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

{"id":"acc_4c1187c0-5380-4110-b874-c2befe2e55bc","handle":"qa-a935aba6c8e8","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.684311381Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-a61db46d92ff
correlation: qa-76313a66-430e-44b1-ab67-829f13ec8925

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76313a66-430e-44b1-ab67-829f13ec8925
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-76313a66-430e-44b1-ab67-829f13ec8925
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

{"handle":"qa-a61db46d92ff","displayName":"QA a61db46d92ff","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-ec2e745c-a231-4a07-b162-80e1b866f087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec2e745c-a231-4a07-b162-80e1b866f087
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a61db46d92ff","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec2e745c-a231-4a07-b162-80e1b866f087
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
Location: /v1/conversations/cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8
X-Data-Region: us
Content-Length: 238

{"id":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a935aba6c8e8","qa-a61db46d92ff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:28.837385185Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-0c778c6d-f0f9-4a91-a75f-60cc380e4a23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c778c6d-f0f9-4a91-a75f-60cc380e4a23
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c778c6d-f0f9-4a91-a75f-60cc380e4a23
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

{"items":[{"id":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a935aba6c8e8","qa-a61db46d92ff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:28.837385185Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-84751e94-663f-4255-b1fa-9c6e009382ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84751e94-663f-4255-b1fa-9c6e009382ce
Content-Type: application/json

--- request body ---
{"handle":"qa-a61db46d92ff","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-84751e94-663f-4255-b1fa-9c6e009382ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13258dd8-c760-4a98-94a0-d033b3ac8cd3"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8
correlation: qa-239af448-12a4-4ac6-9064-1f454f95a233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-239af448-12a4-4ac6-9064-1f454f95a233
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-239af448-12a4-4ac6-9064-1f454f95a233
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

{"id":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a935aba6c8e8","qa-a61db46d92ff"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-31T09:35:28.837385185Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8/messages
correlation: qa-2d7c7643-f31c-4991-aa7f-5ec832c53d8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d7c7643-f31c-4991-aa7f-5ec832c53d8f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d7c7643-f31c-4991-aa7f-5ec832c53d8f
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

{"items":[{"id":"msg_4e1f9b5d-7f14-420a-8c96-0648053c0a2f","conversationId":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","sender":"qa-a935aba6c8e8","body":"Hi","createdAt":"2026-12-31T09:35:28.837391887Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8/messages
correlation: qa-dea26765-23af-4522-81f6-c1f8f1772cb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dea26765-23af-4522-81f6-c1f8f1772cb6
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-dea26765-23af-4522-81f6-c1f8f1772cb6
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

{"id":"msg_6ec0a662-23ed-4c9e-b874-3cbcc198d990","conversationId":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","sender":"qa-a61db46d92ff","body":"Reply","createdAt":"2026-12-31T09:35:28.928457160Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8/read
correlation: qa-88ebc7a0-4d0f-4435-802c-3b5b74ec9325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88ebc7a0-4d0f-4435-802c-3b5b74ec9325
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-88ebc7a0-4d0f-4435-802c-3b5b74ec9325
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

{"conversationId":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8/close
correlation: qa-b95cd8e2-b893-4985-a544-a494b0f8203c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b95cd8e2-b893-4985-a544-a494b0f8203c
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b95cd8e2-b893-4985-a544-a494b0f8203c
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

{"id":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-a935aba6c8e8","qa-a61db46d92ff"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-31T09:35:28.837385185Z","closedAt":"2026-12-31T09:35:28.959076123Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-1a3e11b2-b4e3-469a-b6ba-41335eb1dd42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a3e11b2-b4e3-469a-b6ba-41335eb1dd42
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a3e11b2-b4e3-469a-b6ba-41335eb1dd42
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

{"balance":4,"currency":"credits","accountId":"acc_4c1187c0-5380-4110-b874-c2befe2e55bc"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3bc60d09-b74c-4b30-ad89-862e922aafe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bc60d09-b74c-4b30-ad89-862e922aafe3
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bc60d09-b74c-4b30-ad89-862e922aafe3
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

{"items":[{"id":"led_40f611c4-985e-4939-8db4-7ee883c0823e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-31T09:35:28.684326469Z"},{"id":"led_3c574818-24c6-4394-8364-0d277e4704b7","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_a8c94415-2aa6-4fbc-9c00-51ed2ca288b8","createdAt":"2026-12-31T09:35:28.837375637Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b706fb7c-4c65-41cf-8cc4-a3104328b648

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4180fc3f3e914625a2f227c63c0ee230
X-Correlation-Id: qa-b706fb7c-4c65-41cf-8cc4-a3104328b648
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b706fb7c-4c65-41cf-8cc4-a3104328b648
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
Location: /v1/credits/purchases/pur_a524d451-0044-46b2-ab65-c5d934f7e806
Content-Length: 144

{"id":"pur_a524d451-0044-46b2-ab65-c5d934f7e806","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-31T09:35:28.998254238Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-7f94d74d-4943-4e56-a571-c6e5c5c2cc6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f94d74d-4943-4e56-a571-c6e5c5c2cc6a
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f94d74d-4943-4e56-a571-c6e5c5c2cc6a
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-7f94d74d-4943-4e56-a571-c6e5c5c2cc6a"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cf191e72-d80a-4932-89e7-2a336b7d44e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf191e72-d80a-4932-89e7-2a336b7d44e5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cf191e72-d80a-4932-89e7-2a336b7d44e5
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
correlation: qa-578fb6ea-9a22-4646-a919-eb6ce7e8d777

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-578fb6ea-9a22-4646-a919-eb6ce7e8d777
Content-Type: application/json

--- request body ---
{"handle":"qa-a61db46d92ff","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-578fb6ea-9a22-4646-a919-eb6ce7e8d777
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-578fb6ea-9a22-4646-a919-eb6ce7e8d777"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec4f67aa-5c12-427a-869e-762acb56b8f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec4f67aa-5c12-427a-869e-762acb56b8f2
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec4f67aa-5c12-427a-869e-762acb56b8f2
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
correlation: qa-4beb2f49-0bdd-48d8-9d39-dbfd2c49ac67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4beb2f49-0bdd-48d8-9d39-dbfd2c49ac67
Content-Type: application/json

--- request body ---
{"handle":"qa-a935aba6c8e8","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4beb2f49-0bdd-48d8-9d39-dbfd2c49ac67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4beb2f49-0bdd-48d8-9d39-dbfd2c49ac67"}
```
