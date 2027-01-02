# Transcript: Someone outside a conversation gets 403, not its content

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.AuthBoundaryTest#outsiderCannotReadOrWriteAConversation` |
| Features | FEAT-AUTHZ-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-ba24f5de-1f22-470c-a7e3-18fe71c23f31` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-f8d625e1-afcf-447c-939c-cb01ea32ce4b` |
| 3 | `POST /v1/accounts` | 201 | 20 | `qa-9a22ad66-5f2a-443f-a8ad-289c88b0ae32` |
| 4 | `POST /v1/auth/token` | 200 | 11 | `qa-4b8f14a7-42ed-41f4-b21d-75db55153cb3` |
| 5 | `POST /v1/conversations` | 201 | 14 | `qa-027c57fe-5ba2-4ac7-b0fc-b7700aba7a93` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-b4705922-2fcd-4981-87c4-14c1a12e92e5` |
| 7 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-af1c691c-cabc-4765-bfb0-143149dc755f` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 6 | `qa-55531202-8b2a-4cf4-88c3-51bf130c3e6f` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-7194d928-8faf-4130-85ab-17ea82904917` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-441c4730-9c8c-4e04-b12f-7ee329b37db8` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-851708b3-ee28-4b97-82b1-4879ef3c0816` |
| 12 | `POST /v1/auth/token` | 200 | 14 | `qa-1cb1fad9-5958-454a-b1d0-b0e7aee9a4b9` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-751681ca-d55b-4c25-af78-1d43dce106aa` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-5b9abd98-8b45-4d12-a803-a50000507f92` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-7b072339-e105-49e5-81dc-1d5da0182085` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-3c122221-2ca4-4739-9f7f-f415ed124007` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ba24f5de-1f22-470c-a7e3-18fe71c23f31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba24f5de-1f22-470c-a7e3-18fe71c23f31
Content-Type: application/json

--- request body ---
{"handle":"qa-808c1953bed7","displayName":"QA 808c1953bed7","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba24f5de-1f22-470c-a7e3-18fe71c23f31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Location: /v1/accounts/qa-808c1953bed7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3c9a59e-034f-423c-b7bc-fe548b5fcd24","handle":"qa-808c1953bed7","displayName":"QA 808c1953bed7","region":"eu","role":"user","createdAt":"2026-12-30T09:31:24.703015759Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f8d625e1-afcf-447c-939c-cb01ea32ce4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8d625e1-afcf-447c-939c-cb01ea32ce4b
Content-Type: application/json

--- request body ---
{"handle":"qa-7940dfdd610c","displayName":"QA 7940dfdd610c","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8d625e1-afcf-447c-939c-cb01ea32ce4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-7940dfdd610c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_72c3b054-720f-4dcc-a2c9-baca72426abf","handle":"qa-7940dfdd610c","displayName":"QA 7940dfdd610c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:24.747457188Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-9a22ad66-5f2a-443f-a8ad-289c88b0ae32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a22ad66-5f2a-443f-a8ad-289c88b0ae32
Content-Type: application/json

--- request body ---
{"handle":"qa-cf0be9f0f7a6","displayName":"QA cf0be9f0f7a6","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a22ad66-5f2a-443f-a8ad-289c88b0ae32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-cf0be9f0f7a6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cfe4e06a-4cc6-411a-be14-397db80c7356","handle":"qa-cf0be9f0f7a6","displayName":"QA cf0be9f0f7a6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:24.798063696Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-4b8f14a7-42ed-41f4-b21d-75db55153cb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b8f14a7-42ed-41f4-b21d-75db55153cb3
Content-Type: application/json

--- request body ---
{"handle":"qa-808c1953bed7","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b8f14a7-42ed-41f4-b21d-75db55153cb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3c9a59e-034f-423c-b7bc-fe548b5fcd24"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-027c57fe-5ba2-4ac7-b0fc-b7700aba7a93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-027c57fe-5ba2-4ac7-b0fc-b7700aba7a93
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7940dfdd610c","subject":"Private","message":"Just us"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-027c57fe-5ba2-4ac7-b0fc-b7700aba7a93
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
Location: /v1/conversations/cnv_e5155310-a14e-4382-a01f-68cd36629055
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_e5155310-a14e-4382-a01f-68cd36629055","subject":"Private","status":"open","region":"eu","participants":["qa-808c1953bed7","qa-7940dfdd610c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:24.839717636Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b4705922-2fcd-4981-87c4-14c1a12e92e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4705922-2fcd-4981-87c4-14c1a12e92e5
Content-Type: application/json

--- request body ---
{"handle":"qa-cf0be9f0f7a6","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4705922-2fcd-4981-87c4-14c1a12e92e5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfe4e06a-4cc6-411a-be14-397db80c7356"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_e5155310-a14e-4382-a01f-68cd36629055
correlation: qa-af1c691c-cabc-4765-bfb0-143149dc755f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af1c691c-cabc-4765-bfb0-143149dc755f
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af1c691c-cabc-4765-bfb0-143149dc755f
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
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e5155310-a14e-4382-a01f-68cd36629055","correlationId":"qa-af1c691c-cabc-4765-bfb0-143149dc755f"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_e5155310-a14e-4382-a01f-68cd36629055/messages
correlation: qa-55531202-8b2a-4cf4-88c3-51bf130c3e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55531202-8b2a-4cf4-88c3-51bf130c3e6f
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55531202-8b2a-4cf4-88c3-51bf130c3e6f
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e5155310-a14e-4382-a01f-68cd36629055/messages","correlationId":"qa-55531202-8b2a-4cf4-88c3-51bf130c3e6f"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_e5155310-a14e-4382-a01f-68cd36629055/messages
correlation: qa-7194d928-8faf-4130-85ab-17ea82904917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7194d928-8faf-4130-85ab-17ea82904917
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7194d928-8faf-4130-85ab-17ea82904917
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_e5155310-a14e-4382-a01f-68cd36629055/messages","correlationId":"qa-7194d928-8faf-4130-85ab-17ea82904917"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-441c4730-9c8c-4e04-b12f-7ee329b37db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-441c4730-9c8c-4e04-b12f-7ee329b37db8
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-441c4730-9c8c-4e04-b12f-7ee329b37db8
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-851708b3-ee28-4b97-82b1-4879ef3c0816

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-851708b3-ee28-4b97-82b1-4879ef3c0816
Content-Type: application/json

--- request body ---
{"handle":"qa-cf0be9f0f7a6","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-851708b3-ee28-4b97-82b1-4879ef3c0816
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-851708b3-ee28-4b97-82b1-4879ef3c0816"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-1cb1fad9-5958-454a-b1d0-b0e7aee9a4b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cb1fad9-5958-454a-b1d0-b0e7aee9a4b9
Content-Type: application/json

--- request body ---
{"handle":"qa-7940dfdd610c","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cb1fad9-5958-454a-b1d0-b0e7aee9a4b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_72c3b054-720f-4dcc-a2c9-baca72426abf"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-751681ca-d55b-4c25-af78-1d43dce106aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-751681ca-d55b-4c25-af78-1d43dce106aa
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-751681ca-d55b-4c25-af78-1d43dce106aa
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
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-5b9abd98-8b45-4d12-a803-a50000507f92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b9abd98-8b45-4d12-a803-a50000507f92
Content-Type: application/json

--- request body ---
{"handle":"qa-7940dfdd610c","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b9abd98-8b45-4d12-a803-a50000507f92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5b9abd98-8b45-4d12-a803-a50000507f92"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7b072339-e105-49e5-81dc-1d5da0182085

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b072339-e105-49e5-81dc-1d5da0182085
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7b072339-e105-49e5-81dc-1d5da0182085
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

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-3c122221-2ca4-4739-9f7f-f415ed124007

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c122221-2ca4-4739-9f7f-f415ed124007
Content-Type: application/json

--- request body ---
{"handle":"qa-808c1953bed7","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c122221-2ca4-4739-9f7f-f415ed124007
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c122221-2ca4-4739-9f7f-f415ed124007"}
```
