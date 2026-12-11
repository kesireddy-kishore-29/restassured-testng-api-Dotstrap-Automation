# Transcript: Every conversation operation answers an outsider with a 403 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[1]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-a04e3450-4b87-4156-a140-3dddc7851879` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-903ff126-a01c-4a3a-b871-519ece0d9829` |
| 3 | `POST /v1/accounts` | 201 | 18 | `qa-c452e3f1-0fde-4f39-ba5a-2ae0dac153bf` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-e9e4f942-f646-44e2-8133-be7a1582b78c` |
| 5 | `POST /v1/conversations` | 201 | 15 | `qa-cde809d4-2efe-4431-b7de-333a80924c40` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-4f07ce10-30dd-48a3-b695-64a3d023b76e` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 10 | `qa-97511be3-aaa0-44f8-a34e-8dd45777c81a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-245f97e5-3fa5-418a-8ea8-bc906a114aa4` |
| 9 | `POST /v1/auth/token` | 401 | 19 | `qa-75658eda-5470-46a0-a2ec-c6db0d41e754` |
| 10 | `POST /v1/auth/token` | 200 | 35 | `qa-7bcfe42c-b5a9-46a7-8259-cb43e5339ba2` |
| 11 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-662d6821-e1c8-4773-a970-a5fff9b53ff7` |
| 12 | `POST /v1/auth/token` | 401 | 23 | `qa-4fb46e6f-c79a-4631-94f7-b522387af00c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-706d90b5-c614-4d08-aa38-ff9f8b6a6c3a` |
| 14 | `POST /v1/auth/token` | 401 | 38 | `qa-82bc9dc6-c605-4632-9b10-35f7a6f4f9b6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a04e3450-4b87-4156-a140-3dddc7851879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a04e3450-4b87-4156-a140-3dddc7851879
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1fa3d0a41d","displayName":"QA 4e1fa3d0a41d","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a04e3450-4b87-4156-a140-3dddc7851879
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Location: /v1/accounts/qa-4e1fa3d0a41d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8dc8742a-6e3b-42b3-bfcb-de41da7a1b93","handle":"qa-4e1fa3d0a41d","displayName":"QA 4e1fa3d0a41d","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.451922635Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-903ff126-a01c-4a3a-b871-519ece0d9829

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-903ff126-a01c-4a3a-b871-519ece0d9829
Content-Type: application/json

--- request body ---
{"handle":"qa-3d43b4a613d4","displayName":"QA 3d43b4a613d4","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-903ff126-a01c-4a3a-b871-519ece0d9829
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Location: /v1/accounts/qa-3d43b4a613d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30bc2822-c3f6-4393-a045-d0eb977daf8f","handle":"qa-3d43b4a613d4","displayName":"QA 3d43b4a613d4","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.482394775Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-c452e3f1-0fde-4f39-ba5a-2ae0dac153bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c452e3f1-0fde-4f39-ba5a-2ae0dac153bf
Content-Type: application/json

--- request body ---
{"handle":"qa-84bf183a1ae3","displayName":"QA 84bf183a1ae3","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-c452e3f1-0fde-4f39-ba5a-2ae0dac153bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Location: /v1/accounts/qa-84bf183a1ae3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b7580232-f0b1-44b8-8357-2d54f69a5989","handle":"qa-84bf183a1ae3","displayName":"QA 84bf183a1ae3","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.517463333Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e9e4f942-f646-44e2-8133-be7a1582b78c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9e4f942-f646-44e2-8133-be7a1582b78c
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1fa3d0a41d","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9e4f942-f646-44e2-8133-be7a1582b78c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8dc8742a-6e3b-42b3-bfcb-de41da7a1b93"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-cde809d4-2efe-4431-b7de-333a80924c40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cde809d4-2efe-4431-b7de-333a80924c40
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3d43b4a613d4","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-cde809d4-2efe-4431-b7de-333a80924c40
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
Location: /v1/conversations/cnv_517debb8-6d02-4d52-883e-08a10141c3fc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_517debb8-6d02-4d52-883e-08a10141c3fc","subject":"Error contract","status":"open","region":"eu","participants":["qa-4e1fa3d0a41d","qa-3d43b4a613d4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.565746758Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4f07ce10-30dd-48a3-b695-64a3d023b76e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f07ce10-30dd-48a3-b695-64a3d023b76e
Content-Type: application/json

--- request body ---
{"handle":"qa-84bf183a1ae3","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f07ce10-30dd-48a3-b695-64a3d023b76e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b7580232-f0b1-44b8-8357-2d54f69a5989"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_517debb8-6d02-4d52-883e-08a10141c3fc/messages
correlation: qa-97511be3-aaa0-44f8-a34e-8dd45777c81a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97511be3-aaa0-44f8-a34e-8dd45777c81a
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97511be3-aaa0-44f8-a34e-8dd45777c81a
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
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_517debb8-6d02-4d52-883e-08a10141c3fc/messages","correlationId":"qa-97511be3-aaa0-44f8-a34e-8dd45777c81a"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-245f97e5-3fa5-418a-8ea8-bc906a114aa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-245f97e5-3fa5-418a-8ea8-bc906a114aa4
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-245f97e5-3fa5-418a-8ea8-bc906a114aa4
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
correlation: qa-75658eda-5470-46a0-a2ec-c6db0d41e754

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75658eda-5470-46a0-a2ec-c6db0d41e754
Content-Type: application/json

--- request body ---
{"handle":"qa-84bf183a1ae3","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75658eda-5470-46a0-a2ec-c6db0d41e754
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75658eda-5470-46a0-a2ec-c6db0d41e754"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7bcfe42c-b5a9-46a7-8259-cb43e5339ba2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bcfe42c-b5a9-46a7-8259-cb43e5339ba2
Content-Type: application/json

--- request body ---
{"handle":"qa-3d43b4a613d4","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bcfe42c-b5a9-46a7-8259-cb43e5339ba2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30bc2822-c3f6-4393-a045-d0eb977daf8f"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-662d6821-e1c8-4773-a970-a5fff9b53ff7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-662d6821-e1c8-4773-a970-a5fff9b53ff7
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-662d6821-e1c8-4773-a970-a5fff9b53ff7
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-4fb46e6f-c79a-4631-94f7-b522387af00c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fb46e6f-c79a-4631-94f7-b522387af00c
Content-Type: application/json

--- request body ---
{"handle":"qa-3d43b4a613d4","password":"****"}

--- response: 401 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4fb46e6f-c79a-4631-94f7-b522387af00c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4fb46e6f-c79a-4631-94f7-b522387af00c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-706d90b5-c614-4d08-aa38-ff9f8b6a6c3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-706d90b5-c614-4d08-aa38-ff9f8b6a6c3a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-706d90b5-c614-4d08-aa38-ff9f8b6a6c3a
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-82bc9dc6-c605-4632-9b10-35f7a6f4f9b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82bc9dc6-c605-4632-9b10-35f7a6f4f9b6
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1fa3d0a41d","password":"****"}

--- response: 401 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82bc9dc6-c605-4632-9b10-35f7a6f4f9b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82bc9dc6-c605-4632-9b10-35f7a6f4f9b6"}
```
