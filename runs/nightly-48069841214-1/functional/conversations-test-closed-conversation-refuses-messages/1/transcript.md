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
| 1 | `POST /v1/accounts` | 201 | 350 | `qa-098c2180-4172-4784-9d2a-27dbf78d59d8` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-f0e28222-af7d-4bab-9a20-c0b88e2fc84e` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-f600f971-7b3c-4c80-91f2-89e238c6ce7e` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-3224a961-54b7-4b9e-8a79-5de3d8db8382` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 19 | `qa-c72936db-6c8a-486e-aea1-23e55b1b02cd` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-e5803f51-c7e4-41ef-8e86-6e0772d27c88` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 10 | `qa-8c3688cd-9718-42f0-a546-6a1364467a54` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b3c6ea8e-5391-4b19-adcf-99f08f6e4884` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-8ea635f2-1fc0-45ef-b660-a2519fe5a215` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-c74a86e2-b8dd-4a69-bb82-0b89e588a686` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-210fdef4-d3fa-4f60-8b93-3b0b400ce1a7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-098c2180-4172-4784-9d2a-27dbf78d59d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-098c2180-4172-4784-9d2a-27dbf78d59d8
Content-Type: application/json

--- request body ---
{"handle":"qa-394a3049bf51","displayName":"QA 394a3049bf51","password":"****","region":"eu"}

--- response: 201 in 350 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-098c2180-4172-4784-9d2a-27dbf78d59d8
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
Location: /v1/accounts/qa-394a3049bf51
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9a4cbb6-ac67-405b-bf14-21331a6eda3b","handle":"qa-394a3049bf51","displayName":"QA 394a3049bf51","region":"eu","role":"user","createdAt":"2026-12-08T13:25:12.421523813Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f0e28222-af7d-4bab-9a20-c0b88e2fc84e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0e28222-af7d-4bab-9a20-c0b88e2fc84e
Content-Type: application/json

--- request body ---
{"handle":"qa-a06ccbd90019","displayName":"QA a06ccbd90019","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0e28222-af7d-4bab-9a20-c0b88e2fc84e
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
Location: /v1/accounts/qa-a06ccbd90019
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c00d9533-c328-437c-b4c3-5faf365abc4f","handle":"qa-a06ccbd90019","displayName":"QA a06ccbd90019","region":"eu","role":"user","createdAt":"2026-12-08T13:25:12.747029302Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f600f971-7b3c-4c80-91f2-89e238c6ce7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f600f971-7b3c-4c80-91f2-89e238c6ce7e
Content-Type: application/json

--- request body ---
{"handle":"qa-394a3049bf51","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-f600f971-7b3c-4c80-91f2-89e238c6ce7e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9a4cbb6-ac67-405b-bf14-21331a6eda3b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3224a961-54b7-4b9e-8a79-5de3d8db8382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3224a961-54b7-4b9e-8a79-5de3d8db8382
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a06ccbd90019","subject":"Quick question","message":"Hi"}

--- response: 201 in 63 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3224a961-54b7-4b9e-8a79-5de3d8db8382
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
Location: /v1/conversations/cnv_73b47d67-4bae-4692-9a29-5a13cec59dbe
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_73b47d67-4bae-4692-9a29-5a13cec59dbe","subject":"Quick question","status":"open","region":"eu","participants":["qa-394a3049bf51","qa-a06ccbd90019"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:12.862122888Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_73b47d67-4bae-4692-9a29-5a13cec59dbe/close
correlation: qa-c72936db-6c8a-486e-aea1-23e55b1b02cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c72936db-6c8a-486e-aea1-23e55b1b02cd
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-c72936db-6c8a-486e-aea1-23e55b1b02cd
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

{"id":"cnv_73b47d67-4bae-4692-9a29-5a13cec59dbe","subject":"Quick question","status":"closed","region":"eu","participants":["qa-394a3049bf51","qa-a06ccbd90019"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:12.862122888Z","closedAt":"2026-12-08T13:25:12.941118437Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e5803f51-c7e4-41ef-8e86-6e0772d27c88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5803f51-c7e4-41ef-8e86-6e0772d27c88
Content-Type: application/json

--- request body ---
{"handle":"qa-a06ccbd90019","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5803f51-c7e4-41ef-8e86-6e0772d27c88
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c00d9533-c328-437c-b4c3-5faf365abc4f"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_73b47d67-4bae-4692-9a29-5a13cec59dbe/messages
correlation: qa-8c3688cd-9718-42f0-a546-6a1364467a54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c3688cd-9718-42f0-a546-6a1364467a54
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c3688cd-9718-42f0-a546-6a1364467a54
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_73b47d67-4bae-4692-9a29-5a13cec59dbe/messages","correlationId":"qa-8c3688cd-9718-42f0-a546-6a1364467a54"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3c6ea8e-5391-4b19-adcf-99f08f6e4884

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3c6ea8e-5391-4b19-adcf-99f08f6e4884
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3c6ea8e-5391-4b19-adcf-99f08f6e4884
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
correlation: qa-8ea635f2-1fc0-45ef-b660-a2519fe5a215

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ea635f2-1fc0-45ef-b660-a2519fe5a215
Content-Type: application/json

--- request body ---
{"handle":"qa-a06ccbd90019","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ea635f2-1fc0-45ef-b660-a2519fe5a215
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ea635f2-1fc0-45ef-b660-a2519fe5a215"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c74a86e2-b8dd-4a69-bb82-0b89e588a686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c74a86e2-b8dd-4a69-bb82-0b89e588a686
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c74a86e2-b8dd-4a69-bb82-0b89e588a686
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
correlation: qa-210fdef4-d3fa-4f60-8b93-3b0b400ce1a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-210fdef4-d3fa-4f60-8b93-3b0b400ce1a7
Content-Type: application/json

--- request body ---
{"handle":"qa-394a3049bf51","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-210fdef4-d3fa-4f60-8b93-3b0b400ce1a7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-210fdef4-d3fa-4f60-8b93-3b0b400ce1a7"}
```
