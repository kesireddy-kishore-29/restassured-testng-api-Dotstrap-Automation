# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 485 | `qa-54fce8fd-227b-4ec4-9a56-f3c8c070b04e` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-05d64e1f-b315-433d-87bb-5e9ef5c98bbd` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-37d48360-e64c-4c98-9999-0ae6da4fc9e2` |
| 4 | `POST /v1/conversations` | 201 | 79 | `qa-b21b67cf-e3ea-4369-95ae-4b85a6e9cf24` |
| 5 | `GET /v1/conversations` | 200 | 25 | `qa-4027462f-de6f-4fa7-a027-6e04ba584804` |
| 6 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-b6fb8e7b-7073-4665-9b3e-d9ef23b8a0de` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 25 | `qa-3a44705f-3f3d-4b31-8139-2bb627702b81` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-813692cf-3224-4bff-b131-8eca5544acd9` |
| 9 | `POST /v1/auth/token` | 200 | 27 | `qa-004a7b89-7c63-4d19-a7f1-e494725d57fb` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-e63d0880-c07b-4862-8d92-83a14994dfb2` |
| 11 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-94e58928-f8d4-48fb-9e43-906d1c1098b8` |
| 12 | `POST /v1/auth/token` | 401 | 12 | `qa-d7faa35a-606e-435a-9d07-4aca70c5ff06` |
| 13 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-3741159d-2d8f-4683-b6c3-276fc09c052d` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-bcfde6e2-6c7c-4212-9f00-06e8a62684cc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-54fce8fd-227b-4ec4-9a56-f3c8c070b04e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54fce8fd-227b-4ec4-9a56-f3c8c070b04e
Content-Type: application/json

--- request body ---
{"handle":"qa-726298d10385","displayName":"QA 726298d10385","password":"****","region":"eu"}

--- response: 201 in 485 ms ---
Date: Fri, 11 Dec 2026 18:22:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-54fce8fd-227b-4ec4-9a56-f3c8c070b04e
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
Location: /v1/accounts/qa-726298d10385
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d4111a53-a083-460a-9114-8ba189c248a4","handle":"qa-726298d10385","displayName":"QA 726298d10385","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.576799107Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-05d64e1f-b315-433d-87bb-5e9ef5c98bbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05d64e1f-b315-433d-87bb-5e9ef5c98bbd
Content-Type: application/json

--- request body ---
{"handle":"qa-c228f3a4d0e0","displayName":"QA c228f3a4d0e0","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-05d64e1f-b315-433d-87bb-5e9ef5c98bbd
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
Location: /v1/accounts/qa-c228f3a4d0e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a3968542-8fd4-4ef0-9eb1-fe916112ec9a","handle":"qa-c228f3a4d0e0","displayName":"QA c228f3a4d0e0","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.057482246Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-37d48360-e64c-4c98-9999-0ae6da4fc9e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37d48360-e64c-4c98-9999-0ae6da4fc9e2
Content-Type: application/json

--- request body ---
{"handle":"qa-726298d10385","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-37d48360-e64c-4c98-9999-0ae6da4fc9e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d4111a53-a083-460a-9114-8ba189c248a4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b21b67cf-e3ea-4369-95ae-4b85a6e9cf24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b21b67cf-e3ea-4369-95ae-4b85a6e9cf24
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c228f3a4d0e0","subject":"Contract check","message":"Hello"}

--- response: 201 in 79 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b21b67cf-e3ea-4369-95ae-4b85a6e9cf24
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
Location: /v1/conversations/cnv_5d038f98-138c-4869-be6d-8a48c5ef8887
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5d038f98-138c-4869-be6d-8a48c5ef8887","subject":"Contract check","status":"open","region":"eu","participants":["qa-726298d10385","qa-c228f3a4d0e0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.221482908Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-4027462f-de6f-4fa7-a027-6e04ba584804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4027462f-de6f-4fa7-a027-6e04ba584804
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4027462f-de6f-4fa7-a027-6e04ba584804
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
Content-Length: 259

{"items":[{"id":"cnv_5d038f98-138c-4869-be6d-8a48c5ef8887","subject":"Contract check","status":"open","region":"eu","participants":["qa-726298d10385","qa-c228f3a4d0e0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.221482908Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_5d038f98-138c-4869-be6d-8a48c5ef8887
correlation: qa-b6fb8e7b-7073-4665-9b3e-d9ef23b8a0de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6fb8e7b-7073-4665-9b3e-d9ef23b8a0de
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6fb8e7b-7073-4665-9b3e-d9ef23b8a0de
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
Content-Length: 237

{"id":"cnv_5d038f98-138c-4869-be6d-8a48c5ef8887","subject":"Contract check","status":"open","region":"eu","participants":["qa-726298d10385","qa-c228f3a4d0e0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:15.221482908Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5d038f98-138c-4869-be6d-8a48c5ef8887/messages
correlation: qa-3a44705f-3f3d-4b31-8139-2bb627702b81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a44705f-3f3d-4b31-8139-2bb627702b81
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a44705f-3f3d-4b31-8139-2bb627702b81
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
Content-Length: 197

{"id":"msg_2ca532dd-027a-4148-bee2-3c3199cb0367","conversationId":"cnv_5d038f98-138c-4869-be6d-8a48c5ef8887","sender":"qa-726298d10385","body":"Second","createdAt":"2026-12-11T18:22:15.392255080Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_5d038f98-138c-4869-be6d-8a48c5ef8887/messages
correlation: qa-813692cf-3224-4bff-b131-8eca5544acd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-813692cf-3224-4bff-b131-8eca5544acd9
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-813692cf-3224-4bff-b131-8eca5544acd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_9859ce4c-7cd5-4677-b62a-c5bebd186be4","conversationId":"cnv_5d038f98-138c-4869-be6d-8a48c5ef8887","sender":"qa-726298d10385","body":"Hello","createdAt":"2026-12-11T18:22:15.221741478Z"},{"id":"msg_2ca532dd-027a-4148-bee2-3c3199cb0367","conversationId":"cnv_5d038f98-138c-4869-be6d-8a48c5ef8887","sender":"qa-726298d10385","body":"Second","createdAt":"2026-12-11T18:22:15.392255080Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-004a7b89-7c63-4d19-a7f1-e494725d57fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-004a7b89-7c63-4d19-a7f1-e494725d57fb
Content-Type: application/json

--- request body ---
{"handle":"qa-c228f3a4d0e0","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-004a7b89-7c63-4d19-a7f1-e494725d57fb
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a3968542-8fd4-4ef0-9eb1-fe916112ec9a"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_5d038f98-138c-4869-be6d-8a48c5ef8887/read
correlation: qa-e63d0880-c07b-4862-8d92-83a14994dfb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e63d0880-c07b-4862-8d92-83a14994dfb2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e63d0880-c07b-4862-8d92-83a14994dfb2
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
Content-Length: 77

{"conversationId":"cnv_5d038f98-138c-4869-be6d-8a48c5ef8887","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-94e58928-f8d4-48fb-9e43-906d1c1098b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94e58928-f8d4-48fb-9e43-906d1c1098b8
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-94e58928-f8d4-48fb-9e43-906d1c1098b8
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-d7faa35a-606e-435a-9d07-4aca70c5ff06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7faa35a-606e-435a-9d07-4aca70c5ff06
Content-Type: application/json

--- request body ---
{"handle":"qa-c228f3a4d0e0","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7faa35a-606e-435a-9d07-4aca70c5ff06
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d7faa35a-606e-435a-9d07-4aca70c5ff06"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3741159d-2d8f-4683-b6c3-276fc09c052d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3741159d-2d8f-4683-b6c3-276fc09c052d
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3741159d-2d8f-4683-b6c3-276fc09c052d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-bcfde6e2-6c7c-4212-9f00-06e8a62684cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcfde6e2-6c7c-4212-9f00-06e8a62684cc
Content-Type: application/json

--- request body ---
{"handle":"qa-726298d10385","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcfde6e2-6c7c-4212-9f00-06e8a62684cc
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcfde6e2-6c7c-4212-9f00-06e8a62684cc"}
```
