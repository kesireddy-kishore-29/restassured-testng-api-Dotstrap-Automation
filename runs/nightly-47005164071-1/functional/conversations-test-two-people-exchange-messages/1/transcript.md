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
| 1 | `POST /v1/accounts` | 201 | 226 | `qa-6228b1a3-5744-415c-aef9-001b03f12eaa` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-91dd9b4b-7cc7-4c6a-a728-045eb0299a5c` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-b4059517-3e90-48fe-95c6-f3b5f2273711` |
| 4 | `POST /v1/conversations` | 201 | 44 | `qa-a36ce8ce-3b11-46ae-8f24-2974558631b5` |
| 5 | `POST /v1/auth/token` | 200 | 15 | `qa-0cfa6cda-ffaf-4582-a7b3-f2af76177975` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-3c0fd946-e694-4795-bea1-d32bcf6e505e` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 11 | `qa-da91914f-3143-4985-9cfa-8eff4a94941f` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-2b267bbc-318a-41b2-830b-1f98197ffeb9` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-e015b9ad-1167-4d60-b429-d7fbe8da14bf` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-28823cec-eb9c-49ef-be96-b88e3ee7c95a` |
| 11 | `POST /v1/auth/token` | 401 | 3 | `qa-46b66cb9-3f26-45a7-95bb-5255bd2b67df` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6228b1a3-5744-415c-aef9-001b03f12eaa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6228b1a3-5744-415c-aef9-001b03f12eaa
Content-Type: application/json

--- request body ---
{"handle":"qa-c6ac720b33ec","displayName":"QA c6ac720b33ec","password":"****","region":"eu"}

--- response: 201 in 226 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-6228b1a3-5744-415c-aef9-001b03f12eaa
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
Location: /v1/accounts/qa-c6ac720b33ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa951b37-1e63-4503-b40c-d2d794594acb","handle":"qa-c6ac720b33ec","displayName":"QA c6ac720b33ec","region":"eu","role":"user","createdAt":"2026-12-03T00:40:33.334564706Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91dd9b4b-7cc7-4c6a-a728-045eb0299a5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91dd9b4b-7cc7-4c6a-a728-045eb0299a5c
Content-Type: application/json

--- request body ---
{"handle":"qa-2f6e5832d3fc","displayName":"QA 2f6e5832d3fc","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-91dd9b4b-7cc7-4c6a-a728-045eb0299a5c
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
Location: /v1/accounts/qa-2f6e5832d3fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_15653ad3-eb22-4bdb-8c7c-f53f7827675c","handle":"qa-2f6e5832d3fc","displayName":"QA 2f6e5832d3fc","region":"eu","role":"user","createdAt":"2026-12-03T00:40:33.647200819Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b4059517-3e90-48fe-95c6-f3b5f2273711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4059517-3e90-48fe-95c6-f3b5f2273711
Content-Type: application/json

--- request body ---
{"handle":"qa-c6ac720b33ec","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4059517-3e90-48fe-95c6-f3b5f2273711
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa951b37-1e63-4503-b40c-d2d794594acb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a36ce8ce-3b11-46ae-8f24-2974558631b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a36ce8ce-3b11-46ae-8f24-2974558631b5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2f6e5832d3fc","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 44 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-a36ce8ce-3b11-46ae-8f24-2974558631b5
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
Location: /v1/conversations/cnv_bf2b846f-202a-40f1-a3a0-1f11169825e5
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_bf2b846f-202a-40f1-a3a0-1f11169825e5","subject":"Lunch?","status":"open","region":"eu","participants":["qa-c6ac720b33ec","qa-2f6e5832d3fc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:33.755022270Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0cfa6cda-ffaf-4582-a7b3-f2af76177975

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cfa6cda-ffaf-4582-a7b3-f2af76177975
Content-Type: application/json

--- request body ---
{"handle":"qa-2f6e5832d3fc","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cfa6cda-ffaf-4582-a7b3-f2af76177975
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15653ad3-eb22-4bdb-8c7c-f53f7827675c"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_bf2b846f-202a-40f1-a3a0-1f11169825e5/messages
correlation: qa-3c0fd946-e694-4795-bea1-d32bcf6e505e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c0fd946-e694-4795-bea1-d32bcf6e505e
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c0fd946-e694-4795-bea1-d32bcf6e505e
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

{"id":"msg_975dd92f-1a93-4ea5-9f0d-7b8919474b8a","conversationId":"cnv_bf2b846f-202a-40f1-a3a0-1f11169825e5","sender":"qa-2f6e5832d3fc","body":"Friday works","createdAt":"2026-12-03T00:40:33.858305067Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_bf2b846f-202a-40f1-a3a0-1f11169825e5/messages
correlation: qa-da91914f-3143-4985-9cfa-8eff4a94941f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da91914f-3143-4985-9cfa-8eff4a94941f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-da91914f-3143-4985-9cfa-8eff4a94941f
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

{"items":[{"id":"msg_5ce8562a-dc28-4aee-8179-e99b71c5fb88","conversationId":"cnv_bf2b846f-202a-40f1-a3a0-1f11169825e5","sender":"qa-c6ac720b33ec","body":"Free on Friday?","createdAt":"2026-12-03T00:40:33.755166027Z"},{"id":"msg_975dd92f-1a93-4ea5-9f0d-7b8919474b8a","conversationId":"cnv_bf2b846f-202a-40f1-a3a0-1f11169825e5","sender":"qa-2f6e5832d3fc","body":"Friday works","createdAt":"2026-12-03T00:40:33.858305067Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b267bbc-318a-41b2-830b-1f98197ffeb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b267bbc-318a-41b2-830b-1f98197ffeb9
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b267bbc-318a-41b2-830b-1f98197ffeb9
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
correlation: qa-e015b9ad-1167-4d60-b429-d7fbe8da14bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e015b9ad-1167-4d60-b429-d7fbe8da14bf
Content-Type: application/json

--- request body ---
{"handle":"qa-2f6e5832d3fc","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e015b9ad-1167-4d60-b429-d7fbe8da14bf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e015b9ad-1167-4d60-b429-d7fbe8da14bf"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28823cec-eb9c-49ef-be96-b88e3ee7c95a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28823cec-eb9c-49ef-be96-b88e3ee7c95a
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28823cec-eb9c-49ef-be96-b88e3ee7c95a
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
correlation: qa-46b66cb9-3f26-45a7-95bb-5255bd2b67df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46b66cb9-3f26-45a7-95bb-5255bd2b67df
Content-Type: application/json

--- request body ---
{"handle":"qa-c6ac720b33ec","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-46b66cb9-3f26-45a7-95bb-5255bd2b67df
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-46b66cb9-3f26-45a7-95bb-5255bd2b67df"}
```
