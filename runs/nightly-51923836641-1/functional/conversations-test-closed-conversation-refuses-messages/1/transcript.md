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
| 1 | `POST /v1/accounts` | 201 | 388 | `qa-e20f7195-37c0-4a33-8257-6da7dc90290f` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-0c3cbcaf-f347-4719-926e-12af0d2e699f` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-38d3de8b-62d8-4ca3-a0a1-a9ed4ae1eb1c` |
| 4 | `POST /v1/conversations` | 201 | 65 | `qa-6e5bdb54-aafd-450e-9754-bf4d909f5b02` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 28 | `qa-eab34e4e-d91e-4f31-be76-0540aefa1c48` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-a1b82d88-322d-43cc-aa8e-3f2e42f642e9` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 41 | `qa-00aaa8ec-a9ea-444e-9ec4-7e462988448c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-c3892460-1aba-472f-a47a-4104b7bf72a6` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-108ae5e9-6893-4f77-9257-06e667f7bb63` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0ff12099-0717-4308-9344-6bbf46a488e2` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-6633c6d8-9a3e-4d91-9475-1d8399258fb5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e20f7195-37c0-4a33-8257-6da7dc90290f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e20f7195-37c0-4a33-8257-6da7dc90290f
Content-Type: application/json

--- request body ---
{"handle":"qa-c1ff48d80170","displayName":"QA c1ff48d80170","password":"****","region":"eu"}

--- response: 201 in 388 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e20f7195-37c0-4a33-8257-6da7dc90290f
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
Location: /v1/accounts/qa-c1ff48d80170
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d971fff3-9521-44f7-b563-8dd45087e765","handle":"qa-c1ff48d80170","displayName":"QA c1ff48d80170","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.420725331Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0c3cbcaf-f347-4719-926e-12af0d2e699f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c3cbcaf-f347-4719-926e-12af0d2e699f
Content-Type: application/json

--- request body ---
{"handle":"qa-59b72adde30b","displayName":"QA 59b72adde30b","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c3cbcaf-f347-4719-926e-12af0d2e699f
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
Location: /v1/accounts/qa-59b72adde30b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e523e40-99e3-424f-a7d4-bc265335371c","handle":"qa-59b72adde30b","displayName":"QA 59b72adde30b","region":"eu","role":"user","createdAt":"2026-12-26T08:47:51.808658434Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-38d3de8b-62d8-4ca3-a0a1-a9ed4ae1eb1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38d3de8b-62d8-4ca3-a0a1-a9ed4ae1eb1c
Content-Type: application/json

--- request body ---
{"handle":"qa-c1ff48d80170","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-38d3de8b-62d8-4ca3-a0a1-a9ed4ae1eb1c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d971fff3-9521-44f7-b563-8dd45087e765"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6e5bdb54-aafd-450e-9754-bf4d909f5b02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e5bdb54-aafd-450e-9754-bf4d909f5b02
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-59b72adde30b","subject":"Quick question","message":"Hi"}

--- response: 201 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e5bdb54-aafd-450e-9754-bf4d909f5b02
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
Location: /v1/conversations/cnv_b5804650-703a-4ca5-9f1c-71016705be97
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b5804650-703a-4ca5-9f1c-71016705be97","subject":"Quick question","status":"open","region":"eu","participants":["qa-c1ff48d80170","qa-59b72adde30b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:51.975363597Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b5804650-703a-4ca5-9f1c-71016705be97/close
correlation: qa-eab34e4e-d91e-4f31-be76-0540aefa1c48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eab34e4e-d91e-4f31-be76-0540aefa1c48
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-eab34e4e-d91e-4f31-be76-0540aefa1c48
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

{"id":"cnv_b5804650-703a-4ca5-9f1c-71016705be97","subject":"Quick question","status":"closed","region":"eu","participants":["qa-c1ff48d80170","qa-59b72adde30b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:51.975363597Z","closedAt":"2026-12-26T08:47:52.098801655Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a1b82d88-322d-43cc-aa8e-3f2e42f642e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1b82d88-322d-43cc-aa8e-3f2e42f642e9
Content-Type: application/json

--- request body ---
{"handle":"qa-59b72adde30b","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1b82d88-322d-43cc-aa8e-3f2e42f642e9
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e523e40-99e3-424f-a7d4-bc265335371c"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_b5804650-703a-4ca5-9f1c-71016705be97/messages
correlation: qa-00aaa8ec-a9ea-444e-9ec4-7e462988448c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00aaa8ec-a9ea-444e-9ec4-7e462988448c
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 41 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00aaa8ec-a9ea-444e-9ec4-7e462988448c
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_b5804650-703a-4ca5-9f1c-71016705be97/messages","correlationId":"qa-00aaa8ec-a9ea-444e-9ec4-7e462988448c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3892460-1aba-472f-a47a-4104b7bf72a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3892460-1aba-472f-a47a-4104b7bf72a6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3892460-1aba-472f-a47a-4104b7bf72a6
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
correlation: qa-108ae5e9-6893-4f77-9257-06e667f7bb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-108ae5e9-6893-4f77-9257-06e667f7bb63
Content-Type: application/json

--- request body ---
{"handle":"qa-59b72adde30b","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-108ae5e9-6893-4f77-9257-06e667f7bb63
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-108ae5e9-6893-4f77-9257-06e667f7bb63"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ff12099-0717-4308-9344-6bbf46a488e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff12099-0717-4308-9344-6bbf46a488e2
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ff12099-0717-4308-9344-6bbf46a488e2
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
correlation: qa-6633c6d8-9a3e-4d91-9475-1d8399258fb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6633c6d8-9a3e-4d91-9475-1d8399258fb5
Content-Type: application/json

--- request body ---
{"handle":"qa-c1ff48d80170","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6633c6d8-9a3e-4d91-9475-1d8399258fb5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6633c6d8-9a3e-4d91-9475-1d8399258fb5"}
```
