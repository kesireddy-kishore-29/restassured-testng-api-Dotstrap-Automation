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
| 1 | `POST /v1/accounts` | 201 | 405 | `qa-55000de2-56ab-4a26-870a-7025686efbfa` |
| 2 | `POST /v1/accounts` | 201 | 76 | `qa-be9912a2-f818-45df-9ee0-4739fbc885a9` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-b2218e5a-3fc3-408f-aa84-b6a802027367` |
| 4 | `POST /v1/conversations` | 201 | 62 | `qa-a27e3b13-5398-44ba-aab1-a317a57a2679` |
| 5 | `POST /v1/auth/token` | 200 | 35 | `qa-93c35584-5314-43ac-9e23-bef0c00fec3c` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 48 | `qa-98e7ed51-b6b9-400e-9a20-860cf5db56ae` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 18 | `qa-f2d5d91b-973e-4c7c-900f-994a47aa82ad` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b7cbeb45-7b6e-44df-ae05-a8f69b441bec` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-a6f11915-50a9-4872-8bfb-0ac1d8be42b8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-35e8859d-7ac1-4b57-982f-1ecb7b30705e` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-8c54045a-5fe7-4346-9aad-d35e6b171d4b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-55000de2-56ab-4a26-870a-7025686efbfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55000de2-56ab-4a26-870a-7025686efbfa
Content-Type: application/json

--- request body ---
{"handle":"qa-71a66aa7026c","displayName":"QA 71a66aa7026c","password":"****","region":"eu"}

--- response: 201 in 405 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-55000de2-56ab-4a26-870a-7025686efbfa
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
Location: /v1/accounts/qa-71a66aa7026c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e54efa5-5fd5-4ab5-97fb-52a0a9dfeccf","handle":"qa-71a66aa7026c","displayName":"QA 71a66aa7026c","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.474865175Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-be9912a2-f818-45df-9ee0-4739fbc885a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be9912a2-f818-45df-9ee0-4739fbc885a9
Content-Type: application/json

--- request body ---
{"handle":"qa-c01e355130fe","displayName":"QA c01e355130fe","password":"****","region":"eu"}

--- response: 201 in 76 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-be9912a2-f818-45df-9ee0-4739fbc885a9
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
Location: /v1/accounts/qa-c01e355130fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f34153c7-6031-40a6-83a8-c36764b2d019","handle":"qa-c01e355130fe","displayName":"QA c01e355130fe","region":"eu","role":"user","createdAt":"2026-12-01T19:31:38.889683070Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b2218e5a-3fc3-408f-aa84-b6a802027367

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2218e5a-3fc3-408f-aa84-b6a802027367
Content-Type: application/json

--- request body ---
{"handle":"qa-71a66aa7026c","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2218e5a-3fc3-408f-aa84-b6a802027367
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e54efa5-5fd5-4ab5-97fb-52a0a9dfeccf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a27e3b13-5398-44ba-aab1-a317a57a2679

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a27e3b13-5398-44ba-aab1-a317a57a2679
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c01e355130fe","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 62 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a27e3b13-5398-44ba-aab1-a317a57a2679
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
Location: /v1/conversations/cnv_a7d60df8-0597-49d1-8127-8c1f7be63244
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_a7d60df8-0597-49d1-8127-8c1f7be63244","subject":"Lunch?","status":"open","region":"eu","participants":["qa-71a66aa7026c","qa-c01e355130fe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:39.042952752Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-93c35584-5314-43ac-9e23-bef0c00fec3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c35584-5314-43ac-9e23-bef0c00fec3c
Content-Type: application/json

--- request body ---
{"handle":"qa-c01e355130fe","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-93c35584-5314-43ac-9e23-bef0c00fec3c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f34153c7-6031-40a6-83a8-c36764b2d019"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_a7d60df8-0597-49d1-8127-8c1f7be63244/messages
correlation: qa-98e7ed51-b6b9-400e-9a20-860cf5db56ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98e7ed51-b6b9-400e-9a20-860cf5db56ae
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-98e7ed51-b6b9-400e-9a20-860cf5db56ae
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

{"id":"msg_bf1e190e-6480-4783-ab04-4c047bab529c","conversationId":"cnv_a7d60df8-0597-49d1-8127-8c1f7be63244","sender":"qa-c01e355130fe","body":"Friday works","createdAt":"2026-12-01T19:31:39.238808455Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_a7d60df8-0597-49d1-8127-8c1f7be63244/messages
correlation: qa-f2d5d91b-973e-4c7c-900f-994a47aa82ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2d5d91b-973e-4c7c-900f-994a47aa82ad
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2d5d91b-973e-4c7c-900f-994a47aa82ad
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

{"items":[{"id":"msg_28b2d6fa-704b-4b76-8b01-b584cee60642","conversationId":"cnv_a7d60df8-0597-49d1-8127-8c1f7be63244","sender":"qa-71a66aa7026c","body":"Free on Friday?","createdAt":"2026-12-01T19:31:39.043233719Z"},{"id":"msg_bf1e190e-6480-4783-ab04-4c047bab529c","conversationId":"cnv_a7d60df8-0597-49d1-8127-8c1f7be63244","sender":"qa-c01e355130fe","body":"Friday works","createdAt":"2026-12-01T19:31:39.238808455Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b7cbeb45-7b6e-44df-ae05-a8f69b441bec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7cbeb45-7b6e-44df-ae05-a8f69b441bec
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b7cbeb45-7b6e-44df-ae05-a8f69b441bec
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
correlation: qa-a6f11915-50a9-4872-8bfb-0ac1d8be42b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6f11915-50a9-4872-8bfb-0ac1d8be42b8
Content-Type: application/json

--- request body ---
{"handle":"qa-c01e355130fe","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6f11915-50a9-4872-8bfb-0ac1d8be42b8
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a6f11915-50a9-4872-8bfb-0ac1d8be42b8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35e8859d-7ac1-4b57-982f-1ecb7b30705e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35e8859d-7ac1-4b57-982f-1ecb7b30705e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35e8859d-7ac1-4b57-982f-1ecb7b30705e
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
correlation: qa-8c54045a-5fe7-4346-9aad-d35e6b171d4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c54045a-5fe7-4346-9aad-d35e6b171d4b
Content-Type: application/json

--- request body ---
{"handle":"qa-71a66aa7026c","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c54045a-5fe7-4346-9aad-d35e6b171d4b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8c54045a-5fe7-4346-9aad-d35e6b171d4b"}
```
