# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[2]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 550 | `qa-a7123f75-d3e5-45f8-b71d-a72b0c50f114` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-b2d5f0a6-ad48-405d-9e80-e9f6c1c7bbb1` |
| 3 | `POST /v1/accounts` | 201 | 76 | `qa-39127ca5-32b4-43fe-adc3-437abf3c759e` |
| 4 | `POST /v1/auth/token` | 200 | 29 | `qa-474a51bd-c26b-431e-bb9f-a3768c080113` |
| 5 | `POST /v1/conversations` | 201 | 53 | `qa-252e67c4-9cf1-49f9-9807-0fec28be0bb3` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-7d6ae571-cda8-4d98-bb41-1cde26b0e1a9` |
| 7 | `POST /v1/conversations/{id}/messages` | 403 | 18 | `qa-1710cdc5-4cd3-4c0b-abbb-632c8e35655d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-f4c06f74-f56c-48e7-afcd-e4c4af25744d` |
| 9 | `POST /v1/auth/token` | 401 | 27 | `qa-fa8568f4-35f3-4219-af70-71c8cf690995` |
| 10 | `POST /v1/auth/token` | 200 | 93 | `qa-667e54ea-4470-45f6-9459-df7f928053f8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-a8215e01-2adb-45e7-850b-c9d0200047de` |
| 12 | `POST /v1/auth/token` | 401 | 36 | `qa-825ccad7-88f4-48f0-94c3-f60b8d39d493` |
| 13 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-5d5ea9ee-1dda-4e9f-a9c4-90764d5c15e4` |
| 14 | `POST /v1/auth/token` | 401 | 58 | `qa-f8517754-0573-4e56-9edd-620608fa53c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a7123f75-d3e5-45f8-b71d-a72b0c50f114

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7123f75-d3e5-45f8-b71d-a72b0c50f114
Content-Type: application/json

--- request body ---
{"handle":"qa-d934c7ba3397","displayName":"QA d934c7ba3397","password":"****","region":"eu"}

--- response: 201 in 550 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7123f75-d3e5-45f8-b71d-a72b0c50f114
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
Location: /v1/accounts/qa-d934c7ba3397
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8e93c22f-a5b1-4804-aced-8e43a72cc671","handle":"qa-d934c7ba3397","displayName":"QA d934c7ba3397","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.103419126Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b2d5f0a6-ad48-405d-9e80-e9f6c1c7bbb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d5f0a6-ad48-405d-9e80-e9f6c1c7bbb1
Content-Type: application/json

--- request body ---
{"handle":"qa-b7e2ecf7c527","displayName":"QA b7e2ecf7c527","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d5f0a6-ad48-405d-9e80-e9f6c1c7bbb1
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
Location: /v1/accounts/qa-b7e2ecf7c527
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c46f78c2-f551-4395-845c-cb33a30efe2a","handle":"qa-b7e2ecf7c527","displayName":"QA b7e2ecf7c527","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.751635795Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-39127ca5-32b4-43fe-adc3-437abf3c759e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39127ca5-32b4-43fe-adc3-437abf3c759e
Content-Type: application/json

--- request body ---
{"handle":"qa-d1b9e6f9866f","displayName":"QA d1b9e6f9866f","password":"****","region":"eu"}

--- response: 201 in 76 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-39127ca5-32b4-43fe-adc3-437abf3c759e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-d1b9e6f9866f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_319afd85-fd3a-4751-a2a6-8f0212b08ec4","handle":"qa-d1b9e6f9866f","displayName":"QA d1b9e6f9866f","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.871108384Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-474a51bd-c26b-431e-bb9f-a3768c080113

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-474a51bd-c26b-431e-bb9f-a3768c080113
Content-Type: application/json

--- request body ---
{"handle":"qa-d934c7ba3397","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-474a51bd-c26b-431e-bb9f-a3768c080113
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8e93c22f-a5b1-4804-aced-8e43a72cc671"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-252e67c4-9cf1-49f9-9807-0fec28be0bb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-252e67c4-9cf1-49f9-9807-0fec28be0bb3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b7e2ecf7c527","subject":"Error contract","message":"Hi"}

--- response: 201 in 53 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-252e67c4-9cf1-49f9-9807-0fec28be0bb3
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
Location: /v1/conversations/cnv_fa85df96-cfe8-4024-a14b-caf30938acdb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fa85df96-cfe8-4024-a14b-caf30938acdb","subject":"Error contract","status":"open","region":"eu","participants":["qa-d934c7ba3397","qa-b7e2ecf7c527"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.053068525Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7d6ae571-cda8-4d98-bb41-1cde26b0e1a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d6ae571-cda8-4d98-bb41-1cde26b0e1a9
Content-Type: application/json

--- request body ---
{"handle":"qa-d1b9e6f9866f","password":"****"}

--- response: 200 in 52 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d6ae571-cda8-4d98-bb41-1cde26b0e1a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_319afd85-fd3a-4751-a2a6-8f0212b08ec4"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_fa85df96-cfe8-4024-a14b-caf30938acdb/messages
correlation: qa-1710cdc5-4cd3-4c0b-abbb-632c8e35655d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1710cdc5-4cd3-4c0b-abbb-632c8e35655d
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 403 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1710cdc5-4cd3-4c0b-abbb-632c8e35655d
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fa85df96-cfe8-4024-a14b-caf30938acdb/messages","correlationId":"qa-1710cdc5-4cd3-4c0b-abbb-632c8e35655d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4c06f74-f56c-48e7-afcd-e4c4af25744d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4c06f74-f56c-48e7-afcd-e4c4af25744d
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4c06f74-f56c-48e7-afcd-e4c4af25744d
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
correlation: qa-fa8568f4-35f3-4219-af70-71c8cf690995

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa8568f4-35f3-4219-af70-71c8cf690995
Content-Type: application/json

--- request body ---
{"handle":"qa-d1b9e6f9866f","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa8568f4-35f3-4219-af70-71c8cf690995
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa8568f4-35f3-4219-af70-71c8cf690995"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-667e54ea-4470-45f6-9459-df7f928053f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-667e54ea-4470-45f6-9459-df7f928053f8
Content-Type: application/json

--- request body ---
{"handle":"qa-b7e2ecf7c527","password":"****"}

--- response: 200 in 93 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-667e54ea-4470-45f6-9459-df7f928053f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c46f78c2-f551-4395-845c-cb33a30efe2a"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a8215e01-2adb-45e7-850b-c9d0200047de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8215e01-2adb-45e7-850b-c9d0200047de
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a8215e01-2adb-45e7-850b-c9d0200047de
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
correlation: qa-825ccad7-88f4-48f0-94c3-f60b8d39d493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-825ccad7-88f4-48f0-94c3-f60b8d39d493
Content-Type: application/json

--- request body ---
{"handle":"qa-b7e2ecf7c527","password":"****"}

--- response: 401 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-825ccad7-88f4-48f0-94c3-f60b8d39d493
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-825ccad7-88f4-48f0-94c3-f60b8d39d493"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5d5ea9ee-1dda-4e9f-a9c4-90764d5c15e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d5ea9ee-1dda-4e9f-a9c4-90764d5c15e4
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5d5ea9ee-1dda-4e9f-a9c4-90764d5c15e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-f8517754-0573-4e56-9edd-620608fa53c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8517754-0573-4e56-9edd-620608fa53c4
Content-Type: application/json

--- request body ---
{"handle":"qa-d934c7ba3397","password":"****"}

--- response: 401 in 58 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8517754-0573-4e56-9edd-620608fa53c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8517754-0573-4e56-9edd-620608fa53c4"}
```
