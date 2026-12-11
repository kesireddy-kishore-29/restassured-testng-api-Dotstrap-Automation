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
| 1 | `POST /v1/accounts` | 201 | 395 | `qa-cf450078-96af-42d6-8c5d-0551ce39474e` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-4d569206-5ac3-47a6-ae7e-58d346137d9f` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-27d239e8-036d-46ce-8a1a-7b6be1612c23` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-c26be77b-2adb-46fb-974e-5bd5bdda876e` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 38 | `qa-0c2aa1e5-72e6-4d12-85fa-7df2bb3c4bf3` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-0c5222ac-f965-4cec-8025-997b9ede4c8d` |
| 7 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-b97210ee-c11d-42d1-9b13-85e461a25dc0` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 24 | `qa-5167086e-9353-4efb-b6ea-0d2a9ed9a432` |
| 9 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-26af9e4f-a2a1-4464-adc4-fde85fe2d4f0` |
| 10 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d1f7a541-bca1-492d-95e9-6f023986b507` |
| 11 | `POST /v1/auth/token` | 401 | 22 | `qa-5a398cbd-36a0-4b3a-bbe9-8da52ca33091` |
| 12 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-39d22c45-188f-4539-850d-eeaaa33aa72c` |
| 13 | `POST /v1/auth/token` | 401 | 14 | `qa-a9cd7caf-3186-447b-b05b-be2687c4a489` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cf450078-96af-42d6-8c5d-0551ce39474e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf450078-96af-42d6-8c5d-0551ce39474e
Content-Type: application/json

--- request body ---
{"handle":"qa-575c4d448b0d","displayName":"QA 575c4d448b0d","password":"****","region":"eu"}

--- response: 201 in 395 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf450078-96af-42d6-8c5d-0551ce39474e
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
Location: /v1/accounts/qa-575c4d448b0d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_52ea9249-ba55-4018-9d47-fa756921371e","handle":"qa-575c4d448b0d","displayName":"QA 575c4d448b0d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:23.535511081Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4d569206-5ac3-47a6-ae7e-58d346137d9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d569206-5ac3-47a6-ae7e-58d346137d9f
Content-Type: application/json

--- request body ---
{"handle":"qa-54217cf13629","displayName":"QA 54217cf13629","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d569206-5ac3-47a6-ae7e-58d346137d9f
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
Location: /v1/accounts/qa-54217cf13629
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7e5ff136-3491-46ce-98ea-323a96da034e","handle":"qa-54217cf13629","displayName":"QA 54217cf13629","region":"eu","role":"user","createdAt":"2026-12-09T15:03:23.862005758Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-27d239e8-036d-46ce-8a1a-7b6be1612c23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27d239e8-036d-46ce-8a1a-7b6be1612c23
Content-Type: application/json

--- request body ---
{"handle":"qa-575c4d448b0d","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-27d239e8-036d-46ce-8a1a-7b6be1612c23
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_52ea9249-ba55-4018-9d47-fa756921371e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c26be77b-2adb-46fb-974e-5bd5bdda876e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c26be77b-2adb-46fb-974e-5bd5bdda876e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-54217cf13629","subject":"Updates","message":"First"}

--- response: 201 in 38 ms ---
Date: Wed, 09 Dec 2026 15:03:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-c26be77b-2adb-46fb-974e-5bd5bdda876e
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
Location: /v1/conversations/cnv_18149629-31a4-4515-828a-689f359014af
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_18149629-31a4-4515-828a-689f359014af","subject":"Updates","status":"open","region":"eu","participants":["qa-575c4d448b0d","qa-54217cf13629"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:23.978065473Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_18149629-31a4-4515-828a-689f359014af/messages
correlation: qa-0c2aa1e5-72e6-4d12-85fa-7df2bb3c4bf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2aa1e5-72e6-4d12-85fa-7df2bb3c4bf3
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 38 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c2aa1e5-72e6-4d12-85fa-7df2bb3c4bf3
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

{"id":"msg_0ae8c083-f952-4c14-adac-a4ad4439334d","conversationId":"cnv_18149629-31a4-4515-828a-689f359014af","sender":"qa-575c4d448b0d","body":"Second","createdAt":"2026-12-09T15:03:24.061091555Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0c5222ac-f965-4cec-8025-997b9ede4c8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c5222ac-f965-4cec-8025-997b9ede4c8d
Content-Type: application/json

--- request body ---
{"handle":"qa-54217cf13629","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c5222ac-f965-4cec-8025-997b9ede4c8d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e5ff136-3491-46ce-98ea-323a96da034e"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_18149629-31a4-4515-828a-689f359014af
correlation: qa-b97210ee-c11d-42d1-9b13-85e461a25dc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b97210ee-c11d-42d1-9b13-85e461a25dc0
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b97210ee-c11d-42d1-9b13-85e461a25dc0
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

{"id":"cnv_18149629-31a4-4515-828a-689f359014af","subject":"Updates","status":"open","region":"eu","participants":["qa-575c4d448b0d","qa-54217cf13629"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-09T15:03:23.978065473Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_18149629-31a4-4515-828a-689f359014af/read
correlation: qa-5167086e-9353-4efb-b6ea-0d2a9ed9a432

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5167086e-9353-4efb-b6ea-0d2a9ed9a432
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5167086e-9353-4efb-b6ea-0d2a9ed9a432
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

{"conversationId":"cnv_18149629-31a4-4515-828a-689f359014af","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_18149629-31a4-4515-828a-689f359014af
correlation: qa-26af9e4f-a2a1-4464-adc4-fde85fe2d4f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26af9e4f-a2a1-4464-adc4-fde85fe2d4f0
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-26af9e4f-a2a1-4464-adc4-fde85fe2d4f0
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

{"id":"cnv_18149629-31a4-4515-828a-689f359014af","subject":"Updates","status":"open","region":"eu","participants":["qa-575c4d448b0d","qa-54217cf13629"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-09T15:03:23.978065473Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1f7a541-bca1-492d-95e9-6f023986b507

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1f7a541-bca1-492d-95e9-6f023986b507
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1f7a541-bca1-492d-95e9-6f023986b507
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
correlation: qa-5a398cbd-36a0-4b3a-bbe9-8da52ca33091

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a398cbd-36a0-4b3a-bbe9-8da52ca33091
Content-Type: application/json

--- request body ---
{"handle":"qa-54217cf13629","password":"****"}

--- response: 401 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a398cbd-36a0-4b3a-bbe9-8da52ca33091
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5a398cbd-36a0-4b3a-bbe9-8da52ca33091"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-39d22c45-188f-4539-850d-eeaaa33aa72c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39d22c45-188f-4539-850d-eeaaa33aa72c
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-39d22c45-188f-4539-850d-eeaaa33aa72c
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
correlation: qa-a9cd7caf-3186-447b-b05b-be2687c4a489

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9cd7caf-3186-447b-b05b-be2687c4a489
Content-Type: application/json

--- request body ---
{"handle":"qa-575c4d448b0d","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9cd7caf-3186-447b-b05b-be2687c4a489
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a9cd7caf-3186-447b-b05b-be2687c4a489"}
```
