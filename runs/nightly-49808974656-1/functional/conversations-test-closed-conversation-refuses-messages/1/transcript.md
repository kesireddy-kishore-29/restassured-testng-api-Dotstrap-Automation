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
| 1 | `POST /v1/accounts` | 201 | 332 | `qa-90b22a38-72ae-4655-91d0-5114197205dc` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-e3b54aef-3664-4070-a642-78aaa4fabba1` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-e0da6577-da2b-40a4-bf07-b607235553a0` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-63607abc-ed99-4302-9d5e-b2d5266ca456` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 34 | `qa-a6a5a496-5b53-4283-82c6-8bb9c28fab7f` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-c4773ed1-6456-483e-9e69-7dea77e84925` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 26 | `qa-943ff2dc-c002-4550-b050-5c5f305e7ad9` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-261a275d-a9bb-4aca-b73c-555aef5c5400` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-b1d27dad-3cc0-4cdf-a764-935081930d6f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-693af7ae-f5a9-4cb0-8077-d8514b9d47d0` |
| 11 | `POST /v1/auth/token` | 401 | 3 | `qa-19f7ecae-7014-4139-891b-f62810f789ea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-90b22a38-72ae-4655-91d0-5114197205dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90b22a38-72ae-4655-91d0-5114197205dc
Content-Type: application/json

--- request body ---
{"handle":"qa-c3e643758b6b","displayName":"QA c3e643758b6b","password":"****","region":"eu"}

--- response: 201 in 332 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-90b22a38-72ae-4655-91d0-5114197205dc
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
Location: /v1/accounts/qa-c3e643758b6b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2671bdb4-d627-4392-903e-e6bdfbedfcdc","handle":"qa-c3e643758b6b","displayName":"QA c3e643758b6b","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.363589510Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e3b54aef-3664-4070-a642-78aaa4fabba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3b54aef-3664-4070-a642-78aaa4fabba1
Content-Type: application/json

--- request body ---
{"handle":"qa-90b1a776037a","displayName":"QA 90b1a776037a","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3b54aef-3664-4070-a642-78aaa4fabba1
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
Location: /v1/accounts/qa-90b1a776037a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_becf4f76-52c6-44e8-b105-11ef61573cce","handle":"qa-90b1a776037a","displayName":"QA 90b1a776037a","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.686205908Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e0da6577-da2b-40a4-bf07-b607235553a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0da6577-da2b-40a4-bf07-b607235553a0
Content-Type: application/json

--- request body ---
{"handle":"qa-c3e643758b6b","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0da6577-da2b-40a4-bf07-b607235553a0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2671bdb4-d627-4392-903e-e6bdfbedfcdc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-63607abc-ed99-4302-9d5e-b2d5266ca456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63607abc-ed99-4302-9d5e-b2d5266ca456
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-90b1a776037a","subject":"Quick question","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-63607abc-ed99-4302-9d5e-b2d5266ca456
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
Location: /v1/conversations/cnv_0b5da11d-f7a9-45b4-8398-1ab8bb7a0516
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0b5da11d-f7a9-45b4-8398-1ab8bb7a0516","subject":"Quick question","status":"open","region":"eu","participants":["qa-c3e643758b6b","qa-90b1a776037a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:42.794865513Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0b5da11d-f7a9-45b4-8398-1ab8bb7a0516/close
correlation: qa-a6a5a496-5b53-4283-82c6-8bb9c28fab7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6a5a496-5b53-4283-82c6-8bb9c28fab7f
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6a5a496-5b53-4283-82c6-8bb9c28fab7f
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

{"id":"cnv_0b5da11d-f7a9-45b4-8398-1ab8bb7a0516","subject":"Quick question","status":"closed","region":"eu","participants":["qa-c3e643758b6b","qa-90b1a776037a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:42.794865513Z","closedAt":"2026-12-16T13:34:42.879025054Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c4773ed1-6456-483e-9e69-7dea77e84925

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4773ed1-6456-483e-9e69-7dea77e84925
Content-Type: application/json

--- request body ---
{"handle":"qa-90b1a776037a","password":"****"}

--- response: 200 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4773ed1-6456-483e-9e69-7dea77e84925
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_becf4f76-52c6-44e8-b105-11ef61573cce"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_0b5da11d-f7a9-45b4-8398-1ab8bb7a0516/messages
correlation: qa-943ff2dc-c002-4550-b050-5c5f305e7ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-943ff2dc-c002-4550-b050-5c5f305e7ad9
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 26 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-943ff2dc-c002-4550-b050-5c5f305e7ad9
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_0b5da11d-f7a9-45b4-8398-1ab8bb7a0516/messages","correlationId":"qa-943ff2dc-c002-4550-b050-5c5f305e7ad9"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-261a275d-a9bb-4aca-b73c-555aef5c5400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-261a275d-a9bb-4aca-b73c-555aef5c5400
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-261a275d-a9bb-4aca-b73c-555aef5c5400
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
correlation: qa-b1d27dad-3cc0-4cdf-a764-935081930d6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d27dad-3cc0-4cdf-a764-935081930d6f
Content-Type: application/json

--- request body ---
{"handle":"qa-90b1a776037a","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1d27dad-3cc0-4cdf-a764-935081930d6f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1d27dad-3cc0-4cdf-a764-935081930d6f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-693af7ae-f5a9-4cb0-8077-d8514b9d47d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-693af7ae-f5a9-4cb0-8077-d8514b9d47d0
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-693af7ae-f5a9-4cb0-8077-d8514b9d47d0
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
correlation: qa-19f7ecae-7014-4139-891b-f62810f789ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19f7ecae-7014-4139-891b-f62810f789ea
Content-Type: application/json

--- request body ---
{"handle":"qa-c3e643758b6b","password":"****"}

--- response: 401 in 3 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19f7ecae-7014-4139-891b-f62810f789ea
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19f7ecae-7014-4139-891b-f62810f789ea"}
```
