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
| 1 | `POST /v1/accounts` | 201 | 392 | `qa-d5fea6de-f18b-4d24-bfea-001c7671e456` |
| 2 | `POST /v1/accounts` | 201 | 104 | `qa-1efb9311-758b-43f1-afc5-7abf761c12a7` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-42c94848-8cee-4124-8fa4-6bb7182e68cb` |
| 4 | `POST /v1/conversations` | 201 | 88 | `qa-593e63f9-1d33-4093-ab9f-6385bb9adb31` |
| 5 | `POST /v1/auth/token` | 200 | 31 | `qa-a62a3230-5f99-4443-8362-dd22f9e2b297` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-4809e2e6-a1a3-4d2a-b6af-58186ba1d060` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 19 | `qa-c5ff0b46-dddc-4555-8d2d-31fa3f26428b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ecb3342f-8e9e-4e8b-9a7c-bcba8e6f7b0f` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-cf0aeb93-6b79-4265-8d25-4a8b428e6fe3` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ff02ea8b-6fab-42f1-8888-bc540e9e1e11` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-6b16f4a7-2f2c-4395-ae82-aa80215b68d7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5fea6de-f18b-4d24-bfea-001c7671e456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5fea6de-f18b-4d24-bfea-001c7671e456
Content-Type: application/json

--- request body ---
{"handle":"qa-dd7287f5ee99","displayName":"QA dd7287f5ee99","password":"****","region":"eu"}

--- response: 201 in 392 ms ---
Date: Mon, 28 Dec 2026 09:57:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5fea6de-f18b-4d24-bfea-001c7671e456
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
Location: /v1/accounts/qa-dd7287f5ee99
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ec851bc-9457-4177-abff-8f6f8f47fc0f","handle":"qa-dd7287f5ee99","displayName":"QA dd7287f5ee99","region":"eu","role":"user","createdAt":"2026-12-28T09:57:21.772586079Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1efb9311-758b-43f1-afc5-7abf761c12a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1efb9311-758b-43f1-afc5-7abf761c12a7
Content-Type: application/json

--- request body ---
{"handle":"qa-a7489bba3106","displayName":"QA a7489bba3106","password":"****","region":"eu"}

--- response: 201 in 104 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1efb9311-758b-43f1-afc5-7abf761c12a7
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
Location: /v1/accounts/qa-a7489bba3106
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd117624-e31f-4617-9d63-e4aedc73d80b","handle":"qa-a7489bba3106","displayName":"QA a7489bba3106","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.248881019Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-42c94848-8cee-4124-8fa4-6bb7182e68cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42c94848-8cee-4124-8fa4-6bb7182e68cb
Content-Type: application/json

--- request body ---
{"handle":"qa-dd7287f5ee99","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-42c94848-8cee-4124-8fa4-6bb7182e68cb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ec851bc-9457-4177-abff-8f6f8f47fc0f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-593e63f9-1d33-4093-ab9f-6385bb9adb31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-593e63f9-1d33-4093-ab9f-6385bb9adb31
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a7489bba3106","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 88 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-593e63f9-1d33-4093-ab9f-6385bb9adb31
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
Location: /v1/conversations/cnv_6c7d27dc-4440-4ac4-a3db-6a6e739a7031
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_6c7d27dc-4440-4ac4-a3db-6a6e739a7031","subject":"Lunch?","status":"open","region":"eu","participants":["qa-dd7287f5ee99","qa-a7489bba3106"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:22.387321417Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a62a3230-5f99-4443-8362-dd22f9e2b297

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a62a3230-5f99-4443-8362-dd22f9e2b297
Content-Type: application/json

--- request body ---
{"handle":"qa-a7489bba3106","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a62a3230-5f99-4443-8362-dd22f9e2b297
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd117624-e31f-4617-9d63-e4aedc73d80b"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_6c7d27dc-4440-4ac4-a3db-6a6e739a7031/messages
correlation: qa-4809e2e6-a1a3-4d2a-b6af-58186ba1d060

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4809e2e6-a1a3-4d2a-b6af-58186ba1d060
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4809e2e6-a1a3-4d2a-b6af-58186ba1d060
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

{"id":"msg_aecdb9ec-6d84-4313-9e58-e6a668ce8ead","conversationId":"cnv_6c7d27dc-4440-4ac4-a3db-6a6e739a7031","sender":"qa-a7489bba3106","body":"Friday works","createdAt":"2026-12-28T09:57:22.549626551Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_6c7d27dc-4440-4ac4-a3db-6a6e739a7031/messages
correlation: qa-c5ff0b46-dddc-4555-8d2d-31fa3f26428b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5ff0b46-dddc-4555-8d2d-31fa3f26428b
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5ff0b46-dddc-4555-8d2d-31fa3f26428b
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

{"items":[{"id":"msg_2c304bf3-a60d-4f4d-b735-7b78227e565c","conversationId":"cnv_6c7d27dc-4440-4ac4-a3db-6a6e739a7031","sender":"qa-dd7287f5ee99","body":"Free on Friday?","createdAt":"2026-12-28T09:57:22.387699897Z"},{"id":"msg_aecdb9ec-6d84-4313-9e58-e6a668ce8ead","conversationId":"cnv_6c7d27dc-4440-4ac4-a3db-6a6e739a7031","sender":"qa-a7489bba3106","body":"Friday works","createdAt":"2026-12-28T09:57:22.549626551Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ecb3342f-8e9e-4e8b-9a7c-bcba8e6f7b0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecb3342f-8e9e-4e8b-9a7c-bcba8e6f7b0f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ecb3342f-8e9e-4e8b-9a7c-bcba8e6f7b0f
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
correlation: qa-cf0aeb93-6b79-4265-8d25-4a8b428e6fe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf0aeb93-6b79-4265-8d25-4a8b428e6fe3
Content-Type: application/json

--- request body ---
{"handle":"qa-a7489bba3106","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf0aeb93-6b79-4265-8d25-4a8b428e6fe3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cf0aeb93-6b79-4265-8d25-4a8b428e6fe3"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff02ea8b-6fab-42f1-8888-bc540e9e1e11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff02ea8b-6fab-42f1-8888-bc540e9e1e11
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff02ea8b-6fab-42f1-8888-bc540e9e1e11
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
correlation: qa-6b16f4a7-2f2c-4395-ae82-aa80215b68d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b16f4a7-2f2c-4395-ae82-aa80215b68d7
Content-Type: application/json

--- request body ---
{"handle":"qa-dd7287f5ee99","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b16f4a7-2f2c-4395-ae82-aa80215b68d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b16f4a7-2f2c-4395-ae82-aa80215b68d7"}
```
