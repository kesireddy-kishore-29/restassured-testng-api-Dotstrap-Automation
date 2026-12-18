# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 483 | `qa-486abcf5-8876-45f9-a48b-5cbd4792a40e` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-f871f8b8-17fb-4db3-86c6-1e31256e8774` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-71a05192-9d6c-499b-a692-28244d951e24` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-b1e1ad0f-a179-4501-b31d-12eba112bb7d` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 64 | `qa-cb9fda98-440f-4474-8cd6-0e5d01a46e7d` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-7ed1a02a-19a3-4843-aad9-10c0ee5c4c9f` |
| 7 | `GET /v1/conversations/{id}` | 200 | 20 | `qa-210baf78-ef03-4793-bed7-d721f6146bc9` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-8affdfc7-1c7b-4752-b933-512fbc53bb75` |
| 9 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-7fdd17e7-deb8-46a5-8815-1e23a25b402f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-26d8dc5d-5236-4cc8-a3c6-7a6fa1ff3c27` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-4f26d698-d74e-4407-8663-b8679c56c2dc` |
| 12 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-92848341-e7ad-4204-b22b-32262fcf3323` |
| 13 | `POST /v1/auth/token` | 401 | 11 | `qa-7a4f9c2a-41f8-4ed4-b93b-a8ddc09757f5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-486abcf5-8876-45f9-a48b-5cbd4792a40e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-486abcf5-8876-45f9-a48b-5cbd4792a40e
Content-Type: application/json

--- request body ---
{"handle":"qa-629f1af33db0","displayName":"QA 629f1af33db0","password":"****","region":"eu"}

--- response: 201 in 483 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-486abcf5-8876-45f9-a48b-5cbd4792a40e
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
Location: /v1/accounts/qa-629f1af33db0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_367d8a52-289f-4860-b6eb-197bcc5a5562","handle":"qa-629f1af33db0","displayName":"QA 629f1af33db0","region":"eu","role":"user","createdAt":"2026-12-12T17:00:14.291912254Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f871f8b8-17fb-4db3-86c6-1e31256e8774

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f871f8b8-17fb-4db3-86c6-1e31256e8774
Content-Type: application/json

--- request body ---
{"handle":"qa-8d9e6f78c8a4","displayName":"QA 8d9e6f78c8a4","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f871f8b8-17fb-4db3-86c6-1e31256e8774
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
Location: /v1/accounts/qa-8d9e6f78c8a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a62beeb-46ae-456e-858e-139f46c3a6d5","handle":"qa-8d9e6f78c8a4","displayName":"QA 8d9e6f78c8a4","region":"eu","role":"user","createdAt":"2026-12-12T17:00:14.741011228Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-71a05192-9d6c-499b-a692-28244d951e24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71a05192-9d6c-499b-a692-28244d951e24
Content-Type: application/json

--- request body ---
{"handle":"qa-629f1af33db0","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-71a05192-9d6c-499b-a692-28244d951e24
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_367d8a52-289f-4860-b6eb-197bcc5a5562"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b1e1ad0f-a179-4501-b31d-12eba112bb7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1e1ad0f-a179-4501-b31d-12eba112bb7d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8d9e6f78c8a4","subject":"Updates","message":"First"}

--- response: 201 in 59 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1e1ad0f-a179-4501-b31d-12eba112bb7d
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
Location: /v1/conversations/cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa","subject":"Updates","status":"open","region":"eu","participants":["qa-629f1af33db0","qa-8d9e6f78c8a4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:14.897390239Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa/messages
correlation: qa-cb9fda98-440f-4474-8cd6-0e5d01a46e7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb9fda98-440f-4474-8cd6-0e5d01a46e7d
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 64 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb9fda98-440f-4474-8cd6-0e5d01a46e7d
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
Content-Length: 197

{"id":"msg_531d45e4-2c24-4e7d-b0da-837813b6e178","conversationId":"cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa","sender":"qa-629f1af33db0","body":"Second","createdAt":"2026-12-12T17:00:15.043884756Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7ed1a02a-19a3-4843-aad9-10c0ee5c4c9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed1a02a-19a3-4843-aad9-10c0ee5c4c9f
Content-Type: application/json

--- request body ---
{"handle":"qa-8d9e6f78c8a4","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ed1a02a-19a3-4843-aad9-10c0ee5c4c9f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a62beeb-46ae-456e-858e-139f46c3a6d5"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa
correlation: qa-210baf78-ef03-4793-bed7-d721f6146bc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-210baf78-ef03-4793-bed7-d721f6146bc9
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-210baf78-ef03-4793-bed7-d721f6146bc9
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa","subject":"Updates","status":"open","region":"eu","participants":["qa-629f1af33db0","qa-8d9e6f78c8a4"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-12T17:00:14.897390239Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa/read
correlation: qa-8affdfc7-1c7b-4752-b933-512fbc53bb75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8affdfc7-1c7b-4752-b933-512fbc53bb75
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8affdfc7-1c7b-4752-b933-512fbc53bb75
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
Content-Length: 77

{"conversationId":"cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa
correlation: qa-7fdd17e7-deb8-46a5-8815-1e23a25b402f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fdd17e7-deb8-46a5-8815-1e23a25b402f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fdd17e7-deb8-46a5-8815-1e23a25b402f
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_164daf63-7e77-4e64-b365-93bb1e8cd2aa","subject":"Updates","status":"open","region":"eu","participants":["qa-629f1af33db0","qa-8d9e6f78c8a4"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-12T17:00:14.897390239Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26d8dc5d-5236-4cc8-a3c6-7a6fa1ff3c27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d8dc5d-5236-4cc8-a3c6-7a6fa1ff3c27
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26d8dc5d-5236-4cc8-a3c6-7a6fa1ff3c27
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
correlation: qa-4f26d698-d74e-4407-8663-b8679c56c2dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f26d698-d74e-4407-8663-b8679c56c2dc
Content-Type: application/json

--- request body ---
{"handle":"qa-8d9e6f78c8a4","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f26d698-d74e-4407-8663-b8679c56c2dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f26d698-d74e-4407-8663-b8679c56c2dc"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-92848341-e7ad-4204-b22b-32262fcf3323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92848341-e7ad-4204-b22b-32262fcf3323
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-92848341-e7ad-4204-b22b-32262fcf3323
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-7a4f9c2a-41f8-4ed4-b93b-a8ddc09757f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a4f9c2a-41f8-4ed4-b93b-a8ddc09757f5
Content-Type: application/json

--- request body ---
{"handle":"qa-629f1af33db0","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a4f9c2a-41f8-4ed4-b93b-a8ddc09757f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a4f9c2a-41f8-4ed4-b93b-a8ddc09757f5"}
```
