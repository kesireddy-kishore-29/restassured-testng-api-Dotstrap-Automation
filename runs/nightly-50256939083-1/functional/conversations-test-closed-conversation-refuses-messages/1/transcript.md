# Transcript: A closed conversation refuses new messages with 409

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#closedConversationRefusesMessages` |
| Features | FEAT-CONV-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 464 | `qa-42ad2bab-8aa4-4036-b0c2-08ee94a28c0e` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-371956ab-8e21-444d-81e2-48466604cbda` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-a1f22193-e0f9-48ce-b2be-589aaaac5b84` |
| 4 | `POST /v1/conversations` | 201 | 79 | `qa-cd3f675e-bdab-486d-9fec-3e250292476e` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 41 | `qa-0c511555-c417-46f0-b4ea-7f3a1e2e44b3` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-447eb519-835a-4d5a-b4e9-164e6397b53d` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 29 | `qa-f1479f8d-53d5-4be8-882b-e0b958b3cabc` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-56f8b95e-83ec-4030-84ec-3fea03e69937` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-aac4dbce-6c0c-47a8-8af4-5c877064444f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-52df5fdd-52ef-4a86-a265-1bb9ad1bec72` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-fb68396b-3dfd-4bdd-8bf0-b0c8edf0296e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-42ad2bab-8aa4-4036-b0c2-08ee94a28c0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42ad2bab-8aa4-4036-b0c2-08ee94a28c0e
Content-Type: application/json

--- request body ---
{"handle":"qa-4aaf192140c8","displayName":"QA 4aaf192140c8","password":"****","region":"eu"}

--- response: 201 in 464 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-42ad2bab-8aa4-4036-b0c2-08ee94a28c0e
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
Location: /v1/accounts/qa-4aaf192140c8
X-Served-Region: eu
Content-Length: 178

{"id":"acc_59df5382-82a4-4cec-9d6d-e61783952884","handle":"qa-4aaf192140c8","displayName":"QA 4aaf192140c8","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.459124Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-371956ab-8e21-444d-81e2-48466604cbda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-371956ab-8e21-444d-81e2-48466604cbda
Content-Type: application/json

--- request body ---
{"handle":"qa-472472d45912","displayName":"QA 472472d45912","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-371956ab-8e21-444d-81e2-48466604cbda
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
Location: /v1/accounts/qa-472472d45912
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd3e3099-d48e-47b4-a5ec-0ad37ea3119f","handle":"qa-472472d45912","displayName":"QA 472472d45912","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.856315245Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a1f22193-e0f9-48ce-b2be-589aaaac5b84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1f22193-e0f9-48ce-b2be-589aaaac5b84
Content-Type: application/json

--- request body ---
{"handle":"qa-4aaf192140c8","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1f22193-e0f9-48ce-b2be-589aaaac5b84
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_59df5382-82a4-4cec-9d6d-e61783952884"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cd3f675e-bdab-486d-9fec-3e250292476e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd3f675e-bdab-486d-9fec-3e250292476e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-472472d45912","subject":"Quick question","message":"Hi"}

--- response: 201 in 79 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd3f675e-bdab-486d-9fec-3e250292476e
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
Location: /v1/conversations/cnv_8dcad925-30d2-418d-bb10-20dd2e810115
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8dcad925-30d2-418d-bb10-20dd2e810115","subject":"Quick question","status":"open","region":"eu","participants":["qa-4aaf192140c8","qa-472472d45912"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:07.994581576Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8dcad925-30d2-418d-bb10-20dd2e810115/close
correlation: qa-0c511555-c417-46f0-b4ea-7f3a1e2e44b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c511555-c417-46f0-b4ea-7f3a1e2e44b3
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c511555-c417-46f0-b4ea-7f3a1e2e44b3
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
Content-Length: 283

{"id":"cnv_8dcad925-30d2-418d-bb10-20dd2e810115","subject":"Quick question","status":"closed","region":"eu","participants":["qa-4aaf192140c8","qa-472472d45912"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:07.994581576Z","closedAt":"2026-12-18T08:28:08.147746566Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-447eb519-835a-4d5a-b4e9-164e6397b53d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-447eb519-835a-4d5a-b4e9-164e6397b53d
Content-Type: application/json

--- request body ---
{"handle":"qa-472472d45912","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-447eb519-835a-4d5a-b4e9-164e6397b53d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd3e3099-d48e-47b4-a5ec-0ad37ea3119f"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_8dcad925-30d2-418d-bb10-20dd2e810115/messages
correlation: qa-f1479f8d-53d5-4be8-882b-e0b958b3cabc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1479f8d-53d5-4be8-882b-e0b958b3cabc
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1479f8d-53d5-4be8-882b-e0b958b3cabc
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
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_8dcad925-30d2-418d-bb10-20dd2e810115/messages","correlationId":"qa-f1479f8d-53d5-4be8-882b-e0b958b3cabc"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56f8b95e-83ec-4030-84ec-3fea03e69937

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56f8b95e-83ec-4030-84ec-3fea03e69937
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56f8b95e-83ec-4030-84ec-3fea03e69937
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-aac4dbce-6c0c-47a8-8af4-5c877064444f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aac4dbce-6c0c-47a8-8af4-5c877064444f
Content-Type: application/json

--- request body ---
{"handle":"qa-472472d45912","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aac4dbce-6c0c-47a8-8af4-5c877064444f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aac4dbce-6c0c-47a8-8af4-5c877064444f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52df5fdd-52ef-4a86-a265-1bb9ad1bec72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52df5fdd-52ef-4a86-a265-1bb9ad1bec72
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52df5fdd-52ef-4a86-a265-1bb9ad1bec72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-fb68396b-3dfd-4bdd-8bf0-b0c8edf0296e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb68396b-3dfd-4bdd-8bf0-b0c8edf0296e
Content-Type: application/json

--- request body ---
{"handle":"qa-4aaf192140c8","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb68396b-3dfd-4bdd-8bf0-b0c8edf0296e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb68396b-3dfd-4bdd-8bf0-b0c8edf0296e"}
```
