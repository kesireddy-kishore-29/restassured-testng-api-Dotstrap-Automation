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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-6522362b-a4e8-4d1f-9ed4-0bfab46ce985` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-4b16abd3-948f-4bc1-a9b5-6c82f5894159` |
| 3 | `POST /v1/accounts` | 201 | 26 | `qa-6d8517bd-029e-4f18-a1c0-705451788668` |
| 4 | `POST /v1/auth/token` | 200 | 12 | `qa-b9fef5d8-6582-4a79-876b-3c376ac247fc` |
| 5 | `POST /v1/conversations` | 201 | 15 | `qa-50c71175-b53b-4ba3-94e1-46589eac26bf` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-66323704-e22b-40fb-b984-ff30d9b50831` |
| 7 | `GET /v1/conversations/{id}/messages` | 403 | 11 | `qa-4a0f3e30-0632-41cf-9a74-bc649bca5ab0` |
| 8 | `DELETE /v1/accounts/me` | 204 | 57 | `qa-fdcd2584-59db-45ad-b7f8-52b23f18758e` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-d2999f14-9644-4198-a0b7-b3fa94221d80` |
| 10 | `POST /v1/auth/token` | 200 | 47 | `qa-7963f1ae-df1a-4ef7-8689-6bd5c9ee882b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-c1d138ee-50db-4c70-98bb-007a3fd9e7f1` |
| 12 | `POST /v1/auth/token` | 401 | 26 | `qa-21685457-9504-44a2-8178-a4282b1777f5` |
| 13 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-72437d21-3e0a-47f5-ad56-aeb70ac442d1` |
| 14 | `POST /v1/auth/token` | 401 | 24 | `qa-c61473ac-3a95-497d-b2d6-0fcb7b346876` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6522362b-a4e8-4d1f-9ed4-0bfab46ce985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6522362b-a4e8-4d1f-9ed4-0bfab46ce985
Content-Type: application/json

--- request body ---
{"handle":"qa-0a7efa00840f","displayName":"QA 0a7efa00840f","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6522362b-a4e8-4d1f-9ed4-0bfab46ce985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Location: /v1/accounts/qa-0a7efa00840f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3681dd9b-fd49-4e1e-af61-2684ea345d00","handle":"qa-0a7efa00840f","displayName":"QA 0a7efa00840f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.018040613Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4b16abd3-948f-4bc1-a9b5-6c82f5894159

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b16abd3-948f-4bc1-a9b5-6c82f5894159
Content-Type: application/json

--- request body ---
{"handle":"qa-0afdbaabaab0","displayName":"QA 0afdbaabaab0","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b16abd3-948f-4bc1-a9b5-6c82f5894159
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 10
Location: /v1/accounts/qa-0afdbaabaab0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84b49dee-5419-4057-8447-bc962ea714d9","handle":"qa-0afdbaabaab0","displayName":"QA 0afdbaabaab0","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.056719517Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-6d8517bd-029e-4f18-a1c0-705451788668

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d8517bd-029e-4f18-a1c0-705451788668
Content-Type: application/json

--- request body ---
{"handle":"qa-25d7fc472990","displayName":"QA 25d7fc472990","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d8517bd-029e-4f18-a1c0-705451788668
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Location: /v1/accounts/qa-25d7fc472990
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5eed46e2-a70f-4c17-a0df-9e632694aeec","handle":"qa-25d7fc472990","displayName":"QA 25d7fc472990","region":"eu","role":"user","createdAt":"2026-12-03T00:40:40.092234320Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-b9fef5d8-6582-4a79-876b-3c376ac247fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9fef5d8-6582-4a79-876b-3c376ac247fc
Content-Type: application/json

--- request body ---
{"handle":"qa-0a7efa00840f","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9fef5d8-6582-4a79-876b-3c376ac247fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3681dd9b-fd49-4e1e-af61-2684ea345d00"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-50c71175-b53b-4ba3-94e1-46589eac26bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50c71175-b53b-4ba3-94e1-46589eac26bf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0afdbaabaab0","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-50c71175-b53b-4ba3-94e1-46589eac26bf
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
Location: /v1/conversations/cnv_32116fd0-f868-4ecc-b03a-5a384246293e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_32116fd0-f868-4ecc-b03a-5a384246293e","subject":"Error contract","status":"open","region":"eu","participants":["qa-0a7efa00840f","qa-0afdbaabaab0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.135667337Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-66323704-e22b-40fb-b984-ff30d9b50831

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66323704-e22b-40fb-b984-ff30d9b50831
Content-Type: application/json

--- request body ---
{"handle":"qa-25d7fc472990","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-66323704-e22b-40fb-b984-ff30d9b50831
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5eed46e2-a70f-4c17-a0df-9e632694aeec"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_32116fd0-f868-4ecc-b03a-5a384246293e/messages
correlation: qa-4a0f3e30-0632-41cf-9a74-bc649bca5ab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a0f3e30-0632-41cf-9a74-bc649bca5ab0
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a0f3e30-0632-41cf-9a74-bc649bca5ab0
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_32116fd0-f868-4ecc-b03a-5a384246293e/messages","correlationId":"qa-4a0f3e30-0632-41cf-9a74-bc649bca5ab0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fdcd2584-59db-45ad-b7f8-52b23f18758e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdcd2584-59db-45ad-b7f8-52b23f18758e
Content-Type: application/json

--- response: 204 in 57 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fdcd2584-59db-45ad-b7f8-52b23f18758e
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
correlation: qa-d2999f14-9644-4198-a0b7-b3fa94221d80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2999f14-9644-4198-a0b7-b3fa94221d80
Content-Type: application/json

--- request body ---
{"handle":"qa-25d7fc472990","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2999f14-9644-4198-a0b7-b3fa94221d80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d2999f14-9644-4198-a0b7-b3fa94221d80"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7963f1ae-df1a-4ef7-8689-6bd5c9ee882b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7963f1ae-df1a-4ef7-8689-6bd5c9ee882b
Content-Type: application/json

--- request body ---
{"handle":"qa-0afdbaabaab0","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-7963f1ae-df1a-4ef7-8689-6bd5c9ee882b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84b49dee-5419-4057-8447-bc962ea714d9"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1d138ee-50db-4c70-98bb-007a3fd9e7f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1d138ee-50db-4c70-98bb-007a3fd9e7f1
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1d138ee-50db-4c70-98bb-007a3fd9e7f1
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
correlation: qa-21685457-9504-44a2-8178-a4282b1777f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21685457-9504-44a2-8178-a4282b1777f5
Content-Type: application/json

--- request body ---
{"handle":"qa-0afdbaabaab0","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21685457-9504-44a2-8178-a4282b1777f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21685457-9504-44a2-8178-a4282b1777f5"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72437d21-3e0a-47f5-ad56-aeb70ac442d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72437d21-3e0a-47f5-ad56-aeb70ac442d1
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72437d21-3e0a-47f5-ad56-aeb70ac442d1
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
correlation: qa-c61473ac-3a95-497d-b2d6-0fcb7b346876

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c61473ac-3a95-497d-b2d6-0fcb7b346876
Content-Type: application/json

--- request body ---
{"handle":"qa-0a7efa00840f","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c61473ac-3a95-497d-b2d6-0fcb7b346876
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c61473ac-3a95-497d-b2d6-0fcb7b346876"}
```
