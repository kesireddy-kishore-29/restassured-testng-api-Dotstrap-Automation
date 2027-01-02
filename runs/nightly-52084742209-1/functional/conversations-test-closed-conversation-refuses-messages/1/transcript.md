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
| 1 | `POST /v1/accounts` | 201 | 431 | `qa-b9163de2-eaec-48e3-bbc2-f5ce07139299` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-ede9d2c4-903a-4d1c-95ce-1518e6de1cb9` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-727d46ed-8d0f-4e25-890f-00e184bf683b` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-d62eb36e-6fe9-461e-8ac9-fde0119b14a8` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 26 | `qa-82c693a8-fd10-4f09-bcd7-5443cc07507e` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-651da2fa-4aa8-48af-9f5e-3c4241f20ba4` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 34 | `qa-4dfbebab-a9db-4691-aa59-0e9b773333fe` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-eb3a0308-3cd0-49e2-a3d0-d1d081fd7945` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-666fc785-1c7f-4c30-bad7-e29350756b01` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-011c84df-11ff-42b4-82fa-1b72fdfa8849` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-830a6704-a607-44c4-be5e-8fbdc4121ac1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b9163de2-eaec-48e3-bbc2-f5ce07139299

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9163de2-eaec-48e3-bbc2-f5ce07139299
Content-Type: application/json

--- request body ---
{"handle":"qa-1d3169e93ea8","displayName":"QA 1d3169e93ea8","password":"****","region":"eu"}

--- response: 201 in 431 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9163de2-eaec-48e3-bbc2-f5ce07139299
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
Location: /v1/accounts/qa-1d3169e93ea8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3eb5c664-8446-458f-a666-4b20d9958d78","handle":"qa-1d3169e93ea8","displayName":"QA 1d3169e93ea8","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.449674473Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ede9d2c4-903a-4d1c-95ce-1518e6de1cb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ede9d2c4-903a-4d1c-95ce-1518e6de1cb9
Content-Type: application/json

--- request body ---
{"handle":"qa-ff9b986b92f9","displayName":"QA ff9b986b92f9","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-ede9d2c4-903a-4d1c-95ce-1518e6de1cb9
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
Location: /v1/accounts/qa-ff9b986b92f9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3f885e4e-7350-4f56-9be2-b43898a20cfa","handle":"qa-ff9b986b92f9","displayName":"QA ff9b986b92f9","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.920843713Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-727d46ed-8d0f-4e25-890f-00e184bf683b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-727d46ed-8d0f-4e25-890f-00e184bf683b
Content-Type: application/json

--- request body ---
{"handle":"qa-1d3169e93ea8","password":"****"}

--- response: 200 in 49 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-727d46ed-8d0f-4e25-890f-00e184bf683b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3eb5c664-8446-458f-a666-4b20d9958d78"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d62eb36e-6fe9-461e-8ac9-fde0119b14a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d62eb36e-6fe9-461e-8ac9-fde0119b14a8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ff9b986b92f9","subject":"Quick question","message":"Hi"}

--- response: 201 in 63 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d62eb36e-6fe9-461e-8ac9-fde0119b14a8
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
Location: /v1/conversations/cnv_6d86409d-712a-4cea-bb58-e4e46155e33d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6d86409d-712a-4cea-bb58-e4e46155e33d","subject":"Quick question","status":"open","region":"eu","participants":["qa-1d3169e93ea8","qa-ff9b986b92f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:10.088960562Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6d86409d-712a-4cea-bb58-e4e46155e33d/close
correlation: qa-82c693a8-fd10-4f09-bcd7-5443cc07507e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82c693a8-fd10-4f09-bcd7-5443cc07507e
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-82c693a8-fd10-4f09-bcd7-5443cc07507e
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

{"id":"cnv_6d86409d-712a-4cea-bb58-e4e46155e33d","subject":"Quick question","status":"closed","region":"eu","participants":["qa-1d3169e93ea8","qa-ff9b986b92f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:10.088960562Z","closedAt":"2026-12-27T08:59:10.226115041Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-651da2fa-4aa8-48af-9f5e-3c4241f20ba4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-651da2fa-4aa8-48af-9f5e-3c4241f20ba4
Content-Type: application/json

--- request body ---
{"handle":"qa-ff9b986b92f9","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-651da2fa-4aa8-48af-9f5e-3c4241f20ba4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3f885e4e-7350-4f56-9be2-b43898a20cfa"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_6d86409d-712a-4cea-bb58-e4e46155e33d/messages
correlation: qa-4dfbebab-a9db-4691-aa59-0e9b773333fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dfbebab-a9db-4691-aa59-0e9b773333fe
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4dfbebab-a9db-4691-aa59-0e9b773333fe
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_6d86409d-712a-4cea-bb58-e4e46155e33d/messages","correlationId":"qa-4dfbebab-a9db-4691-aa59-0e9b773333fe"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb3a0308-3cd0-49e2-a3d0-d1d081fd7945

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb3a0308-3cd0-49e2-a3d0-d1d081fd7945
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb3a0308-3cd0-49e2-a3d0-d1d081fd7945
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
correlation: qa-666fc785-1c7f-4c30-bad7-e29350756b01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-666fc785-1c7f-4c30-bad7-e29350756b01
Content-Type: application/json

--- request body ---
{"handle":"qa-ff9b986b92f9","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-666fc785-1c7f-4c30-bad7-e29350756b01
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-666fc785-1c7f-4c30-bad7-e29350756b01"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-011c84df-11ff-42b4-82fa-1b72fdfa8849

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-011c84df-11ff-42b4-82fa-1b72fdfa8849
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-011c84df-11ff-42b4-82fa-1b72fdfa8849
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
correlation: qa-830a6704-a607-44c4-be5e-8fbdc4121ac1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-830a6704-a607-44c4-be5e-8fbdc4121ac1
Content-Type: application/json

--- request body ---
{"handle":"qa-1d3169e93ea8","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-830a6704-a607-44c4-be5e-8fbdc4121ac1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-830a6704-a607-44c4-be5e-8fbdc4121ac1"}
```
