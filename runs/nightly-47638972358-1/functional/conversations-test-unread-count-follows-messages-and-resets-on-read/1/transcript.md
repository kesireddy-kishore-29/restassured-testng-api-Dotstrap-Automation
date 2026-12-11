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
| 1 | `POST /v1/accounts` | 201 | 474 | `qa-d4e5da20-3a75-4b06-aaa2-d2da3251089d` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-cb6abfa9-07e7-4383-9df6-2ad1bcd146c6` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-f6db405c-7005-446e-9a44-71415171f299` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-53fca294-dc11-4c33-82d7-54da6a37dac8` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-185b2d6d-4aff-4936-99ca-3e15f6a2efd4` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-8950f607-1288-4a58-8cce-85868fb5efab` |
| 7 | `GET /v1/conversations/{id}` | 200 | 18 | `qa-78b34a1f-25a8-4526-aaf9-e3108f8749be` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-69dd07fa-d4c9-4bbf-be73-4ce30f4bd6b6` |
| 9 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-449d1129-ab58-4d4a-b158-3c02cb23010d` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f93d9f74-bad1-4c2e-8dee-8d082a2fddb1` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-4db99a8a-f008-48c9-b1c2-70496664589a` |
| 12 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-76312cf5-d232-4682-9b6a-348f9caf1ddd` |
| 13 | `POST /v1/auth/token` | 401 | 9 | `qa-e994ddc9-f779-4339-856c-e7e25faeb261` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d4e5da20-3a75-4b06-aaa2-d2da3251089d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4e5da20-3a75-4b06-aaa2-d2da3251089d
Content-Type: application/json

--- request body ---
{"handle":"qa-91c92b56f86b","displayName":"QA 91c92b56f86b","password":"****","region":"eu"}

--- response: 201 in 474 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4e5da20-3a75-4b06-aaa2-d2da3251089d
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
Location: /v1/accounts/qa-91c92b56f86b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae858098-e0e7-4f04-b9e4-7bc270fb3fe6","handle":"qa-91c92b56f86b","displayName":"QA 91c92b56f86b","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.603951519Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cb6abfa9-07e7-4383-9df6-2ad1bcd146c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb6abfa9-07e7-4383-9df6-2ad1bcd146c6
Content-Type: application/json

--- request body ---
{"handle":"qa-f1720d2374d5","displayName":"QA f1720d2374d5","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb6abfa9-07e7-4383-9df6-2ad1bcd146c6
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
Location: /v1/accounts/qa-f1720d2374d5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd8fbd87-785e-46e6-ad23-7ad8c4684bd1","handle":"qa-f1720d2374d5","displayName":"QA f1720d2374d5","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.988897244Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f6db405c-7005-446e-9a44-71415171f299

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6db405c-7005-446e-9a44-71415171f299
Content-Type: application/json

--- request body ---
{"handle":"qa-91c92b56f86b","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6db405c-7005-446e-9a44-71415171f299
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae858098-e0e7-4f04-b9e4-7bc270fb3fe6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-53fca294-dc11-4c33-82d7-54da6a37dac8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53fca294-dc11-4c33-82d7-54da6a37dac8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f1720d2374d5","subject":"Updates","message":"First"}

--- response: 201 in 53 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-53fca294-dc11-4c33-82d7-54da6a37dac8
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
Location: /v1/conversations/cnv_35c47e1e-2863-41c8-8c70-88902e0136c8
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_35c47e1e-2863-41c8-8c70-88902e0136c8","subject":"Updates","status":"open","region":"eu","participants":["qa-91c92b56f86b","qa-f1720d2374d5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:55.126213191Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_35c47e1e-2863-41c8-8c70-88902e0136c8/messages
correlation: qa-185b2d6d-4aff-4936-99ca-3e15f6a2efd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-185b2d6d-4aff-4936-99ca-3e15f6a2efd4
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 30 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-185b2d6d-4aff-4936-99ca-3e15f6a2efd4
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

{"id":"msg_538126c4-6c8c-40d1-862d-6364a558ff14","conversationId":"cnv_35c47e1e-2863-41c8-8c70-88902e0136c8","sender":"qa-91c92b56f86b","body":"Second","createdAt":"2026-12-06T10:32:55.256109811Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8950f607-1288-4a58-8cce-85868fb5efab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8950f607-1288-4a58-8cce-85868fb5efab
Content-Type: application/json

--- request body ---
{"handle":"qa-f1720d2374d5","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8950f607-1288-4a58-8cce-85868fb5efab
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd8fbd87-785e-46e6-ad23-7ad8c4684bd1"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_35c47e1e-2863-41c8-8c70-88902e0136c8
correlation: qa-78b34a1f-25a8-4526-aaf9-e3108f8749be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78b34a1f-25a8-4526-aaf9-e3108f8749be
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-78b34a1f-25a8-4526-aaf9-e3108f8749be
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

{"id":"cnv_35c47e1e-2863-41c8-8c70-88902e0136c8","subject":"Updates","status":"open","region":"eu","participants":["qa-91c92b56f86b","qa-f1720d2374d5"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-06T10:32:55.126213191Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_35c47e1e-2863-41c8-8c70-88902e0136c8/read
correlation: qa-69dd07fa-d4c9-4bbf-be73-4ce30f4bd6b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69dd07fa-d4c9-4bbf-be73-4ce30f4bd6b6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-69dd07fa-d4c9-4bbf-be73-4ce30f4bd6b6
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

{"conversationId":"cnv_35c47e1e-2863-41c8-8c70-88902e0136c8","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_35c47e1e-2863-41c8-8c70-88902e0136c8
correlation: qa-449d1129-ab58-4d4a-b158-3c02cb23010d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-449d1129-ab58-4d4a-b158-3c02cb23010d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-449d1129-ab58-4d4a-b158-3c02cb23010d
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

{"id":"cnv_35c47e1e-2863-41c8-8c70-88902e0136c8","subject":"Updates","status":"open","region":"eu","participants":["qa-91c92b56f86b","qa-f1720d2374d5"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-06T10:32:55.126213191Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f93d9f74-bad1-4c2e-8dee-8d082a2fddb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93d9f74-bad1-4c2e-8dee-8d082a2fddb1
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f93d9f74-bad1-4c2e-8dee-8d082a2fddb1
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
correlation: qa-4db99a8a-f008-48c9-b1c2-70496664589a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db99a8a-f008-48c9-b1c2-70496664589a
Content-Type: application/json

--- request body ---
{"handle":"qa-f1720d2374d5","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4db99a8a-f008-48c9-b1c2-70496664589a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4db99a8a-f008-48c9-b1c2-70496664589a"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-76312cf5-d232-4682-9b6a-348f9caf1ddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76312cf5-d232-4682-9b6a-348f9caf1ddd
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-76312cf5-d232-4682-9b6a-348f9caf1ddd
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
correlation: qa-e994ddc9-f779-4339-856c-e7e25faeb261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e994ddc9-f779-4339-856c-e7e25faeb261
Content-Type: application/json

--- request body ---
{"handle":"qa-91c92b56f86b","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e994ddc9-f779-4339-856c-e7e25faeb261
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e994ddc9-f779-4339-856c-e7e25faeb261"}
```
