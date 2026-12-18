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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-07ac91db-36ef-4a28-9b24-bf87fc989fd2` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-55e22013-daad-40d6-a0b5-4820775dffa9` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-4c9b33ac-6f29-4410-ad44-60ec603855a5` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-2c4bea02-0028-447e-84f3-eb11bbd238ba` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-7ad8036a-d0ec-4e00-be0a-0634a8f05f32` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-24a6dc02-caae-4639-9241-9aa310ecb041` |
| 7 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-f1bce72b-853c-407f-a9c3-faed29cc900d` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 5 | `qa-e121879e-60ab-4180-a431-5e63a2cfb739` |
| 9 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-cb083db6-095f-4c77-8cb3-ca927a97cc3f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-66a1a24b-94e5-47e4-8da1-f1d81f67f3bf` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-15633056-8716-4acf-b358-9e4d1a2090d4` |
| 12 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-560b0786-22fd-4320-8437-e0e2d73cd52e` |
| 13 | `POST /v1/auth/token` | 401 | 12 | `qa-720ef10c-705a-4372-995c-321f804f4ed1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-07ac91db-36ef-4a28-9b24-bf87fc989fd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ac91db-36ef-4a28-9b24-bf87fc989fd2
Content-Type: application/json

--- request body ---
{"handle":"qa-a5734669bc40","displayName":"QA a5734669bc40","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-07ac91db-36ef-4a28-9b24-bf87fc989fd2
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
Location: /v1/accounts/qa-a5734669bc40
X-Served-Region: eu
Content-Length: 181

{"id":"acc_340266db-1705-4a41-9aec-3cb8c1c34474","handle":"qa-a5734669bc40","displayName":"QA a5734669bc40","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.285515611Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-55e22013-daad-40d6-a0b5-4820775dffa9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55e22013-daad-40d6-a0b5-4820775dffa9
Content-Type: application/json

--- request body ---
{"handle":"qa-e88cb30c02d1","displayName":"QA e88cb30c02d1","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-55e22013-daad-40d6-a0b5-4820775dffa9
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
Location: /v1/accounts/qa-e88cb30c02d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3e6c0ae-9778-401f-8a21-e67b4977566f","handle":"qa-e88cb30c02d1","displayName":"QA e88cb30c02d1","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.308641611Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4c9b33ac-6f29-4410-ad44-60ec603855a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c9b33ac-6f29-4410-ad44-60ec603855a5
Content-Type: application/json

--- request body ---
{"handle":"qa-a5734669bc40","password":"****"}

--- response: 200 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c9b33ac-6f29-4410-ad44-60ec603855a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_340266db-1705-4a41-9aec-3cb8c1c34474"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2c4bea02-0028-447e-84f3-eb11bbd238ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c4bea02-0028-447e-84f3-eb11bbd238ba
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e88cb30c02d1","subject":"Updates","message":"First"}

--- response: 201 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c4bea02-0028-447e-84f3-eb11bbd238ba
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
Location: /v1/conversations/cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a","subject":"Updates","status":"open","region":"eu","participants":["qa-a5734669bc40","qa-e88cb30c02d1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:33.334311473Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a/messages
correlation: qa-7ad8036a-d0ec-4e00-be0a-0634a8f05f32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ad8036a-d0ec-4e00-be0a-0634a8f05f32
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ad8036a-d0ec-4e00-be0a-0634a8f05f32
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

{"id":"msg_08d24309-d7b6-4be6-89a9-5256ad91c404","conversationId":"cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a","sender":"qa-a5734669bc40","body":"Second","createdAt":"2026-12-15T21:50:33.351901742Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-24a6dc02-caae-4639-9241-9aa310ecb041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24a6dc02-caae-4639-9241-9aa310ecb041
Content-Type: application/json

--- request body ---
{"handle":"qa-e88cb30c02d1","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-24a6dc02-caae-4639-9241-9aa310ecb041
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3e6c0ae-9778-401f-8a21-e67b4977566f"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a
correlation: qa-f1bce72b-853c-407f-a9c3-faed29cc900d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1bce72b-853c-407f-a9c3-faed29cc900d
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1bce72b-853c-407f-a9c3-faed29cc900d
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

{"id":"cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a","subject":"Updates","status":"open","region":"eu","participants":["qa-a5734669bc40","qa-e88cb30c02d1"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-15T21:50:33.334311473Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a/read
correlation: qa-e121879e-60ab-4180-a431-5e63a2cfb739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e121879e-60ab-4180-a431-5e63a2cfb739
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e121879e-60ab-4180-a431-5e63a2cfb739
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

{"conversationId":"cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a
correlation: qa-cb083db6-095f-4c77-8cb3-ca927a97cc3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb083db6-095f-4c77-8cb3-ca927a97cc3f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb083db6-095f-4c77-8cb3-ca927a97cc3f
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

{"id":"cnv_1479f0fc-2dbd-46b9-bdef-a831a721b09a","subject":"Updates","status":"open","region":"eu","participants":["qa-a5734669bc40","qa-e88cb30c02d1"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-15T21:50:33.334311473Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-66a1a24b-94e5-47e4-8da1-f1d81f67f3bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66a1a24b-94e5-47e4-8da1-f1d81f67f3bf
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-66a1a24b-94e5-47e4-8da1-f1d81f67f3bf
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
correlation: qa-15633056-8716-4acf-b358-9e4d1a2090d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15633056-8716-4acf-b358-9e4d1a2090d4
Content-Type: application/json

--- request body ---
{"handle":"qa-e88cb30c02d1","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15633056-8716-4acf-b358-9e4d1a2090d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15633056-8716-4acf-b358-9e4d1a2090d4"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-560b0786-22fd-4320-8437-e0e2d73cd52e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560b0786-22fd-4320-8437-e0e2d73cd52e
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-560b0786-22fd-4320-8437-e0e2d73cd52e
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
correlation: qa-720ef10c-705a-4372-995c-321f804f4ed1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-720ef10c-705a-4372-995c-321f804f4ed1
Content-Type: application/json

--- request body ---
{"handle":"qa-a5734669bc40","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-720ef10c-705a-4372-995c-321f804f4ed1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-720ef10c-705a-4372-995c-321f804f4ed1"}
```
