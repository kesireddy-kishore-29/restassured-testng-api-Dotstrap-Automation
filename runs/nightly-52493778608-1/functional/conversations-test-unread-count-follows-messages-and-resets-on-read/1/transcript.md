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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-ffc39da9-7956-4d07-a6ae-d650e5081bf7` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-c015e6df-af11-4a10-88cc-212ece7e4863` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-d45169c0-c89a-4c38-a25d-70df92b8bb5e` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-511e3df0-f7a2-4019-afb5-6f868ccae41c` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-7ecd0001-2554-4e2e-808a-f71258f02f3f` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-8433ddf6-413a-4b4e-a7ca-fd0307d4fe84` |
| 7 | `GET /v1/conversations/{id}` | 200 | 19 | `qa-dcf701d8-8df3-42b5-becd-cd6ed8015286` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 12 | `qa-691304be-412a-4af4-8b8a-5c4af56d5b4c` |
| 9 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-36a91571-da11-49f2-9de7-674e6904e447` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-dc68c285-76a5-4bb6-9aaf-7c431675a4f2` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-320158e9-068e-46e3-98fb-8e55e0e8b197` |
| 12 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ed19a40a-0ee3-4729-8942-01d7d40a1120` |
| 13 | `POST /v1/auth/token` | 401 | 5 | `qa-7b00e46a-0dd5-4559-a6d2-1546fb2e77d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ffc39da9-7956-4d07-a6ae-d650e5081bf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffc39da9-7956-4d07-a6ae-d650e5081bf7
Content-Type: application/json

--- request body ---
{"handle":"qa-49a592d1a225","displayName":"QA 49a592d1a225","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffc39da9-7956-4d07-a6ae-d650e5081bf7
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
Location: /v1/accounts/qa-49a592d1a225
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6195dd8f-c82a-422c-8881-3a7c9b286a84","handle":"qa-49a592d1a225","displayName":"QA 49a592d1a225","region":"eu","role":"user","createdAt":"2026-12-29T09:44:25.206992617Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c015e6df-af11-4a10-88cc-212ece7e4863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c015e6df-af11-4a10-88cc-212ece7e4863
Content-Type: application/json

--- request body ---
{"handle":"qa-f0c0e074abca","displayName":"QA f0c0e074abca","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c015e6df-af11-4a10-88cc-212ece7e4863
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
Location: /v1/accounts/qa-f0c0e074abca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d28fc2e2-08c1-4871-86c8-eb5dfeb19085","handle":"qa-f0c0e074abca","displayName":"QA f0c0e074abca","region":"eu","role":"user","createdAt":"2026-12-29T09:44:25.233466869Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d45169c0-c89a-4c38-a25d-70df92b8bb5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d45169c0-c89a-4c38-a25d-70df92b8bb5e
Content-Type: application/json

--- request body ---
{"handle":"qa-49a592d1a225","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d45169c0-c89a-4c38-a25d-70df92b8bb5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6195dd8f-c82a-422c-8881-3a7c9b286a84"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-511e3df0-f7a2-4019-afb5-6f868ccae41c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-511e3df0-f7a2-4019-afb5-6f868ccae41c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f0c0e074abca","subject":"Updates","message":"First"}

--- response: 201 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-511e3df0-f7a2-4019-afb5-6f868ccae41c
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
Location: /v1/conversations/cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c","subject":"Updates","status":"open","region":"eu","participants":["qa-49a592d1a225","qa-f0c0e074abca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:25.289981501Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c/messages
correlation: qa-7ecd0001-2554-4e2e-808a-f71258f02f3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ecd0001-2554-4e2e-808a-f71258f02f3f
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ecd0001-2554-4e2e-808a-f71258f02f3f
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

{"id":"msg_de93c8d8-08a7-434b-8434-4f048c2c3062","conversationId":"cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c","sender":"qa-49a592d1a225","body":"Second","createdAt":"2026-12-29T09:44:25.308857586Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8433ddf6-413a-4b4e-a7ca-fd0307d4fe84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8433ddf6-413a-4b4e-a7ca-fd0307d4fe84
Content-Type: application/json

--- request body ---
{"handle":"qa-f0c0e074abca","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8433ddf6-413a-4b4e-a7ca-fd0307d4fe84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d28fc2e2-08c1-4871-86c8-eb5dfeb19085"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c
correlation: qa-dcf701d8-8df3-42b5-becd-cd6ed8015286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcf701d8-8df3-42b5-becd-cd6ed8015286
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcf701d8-8df3-42b5-becd-cd6ed8015286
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

{"id":"cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c","subject":"Updates","status":"open","region":"eu","participants":["qa-49a592d1a225","qa-f0c0e074abca"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-29T09:44:25.289981501Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c/read
correlation: qa-691304be-412a-4af4-8b8a-5c4af56d5b4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-691304be-412a-4af4-8b8a-5c4af56d5b4c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-691304be-412a-4af4-8b8a-5c4af56d5b4c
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

{"conversationId":"cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c
correlation: qa-36a91571-da11-49f2-9de7-674e6904e447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36a91571-da11-49f2-9de7-674e6904e447
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-36a91571-da11-49f2-9de7-674e6904e447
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

{"id":"cnv_a4455ebe-cd73-4588-a2ae-b9c2c3f4c13c","subject":"Updates","status":"open","region":"eu","participants":["qa-49a592d1a225","qa-f0c0e074abca"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-29T09:44:25.289981501Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dc68c285-76a5-4bb6-9aaf-7c431675a4f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc68c285-76a5-4bb6-9aaf-7c431675a4f2
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dc68c285-76a5-4bb6-9aaf-7c431675a4f2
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
correlation: qa-320158e9-068e-46e3-98fb-8e55e0e8b197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-320158e9-068e-46e3-98fb-8e55e0e8b197
Content-Type: application/json

--- request body ---
{"handle":"qa-f0c0e074abca","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-320158e9-068e-46e3-98fb-8e55e0e8b197
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-320158e9-068e-46e3-98fb-8e55e0e8b197"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed19a40a-0ee3-4729-8942-01d7d40a1120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed19a40a-0ee3-4729-8942-01d7d40a1120
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed19a40a-0ee3-4729-8942-01d7d40a1120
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
correlation: qa-7b00e46a-0dd5-4559-a6d2-1546fb2e77d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b00e46a-0dd5-4559-a6d2-1546fb2e77d4
Content-Type: application/json

--- request body ---
{"handle":"qa-49a592d1a225","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b00e46a-0dd5-4559-a6d2-1546fb2e77d4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7b00e46a-0dd5-4559-a6d2-1546fb2e77d4"}
```
