# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 358 | `qa-68c0a871-d198-423b-a3f5-4a60b321854f` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-ad7a30dc-5446-49a7-9b43-2aeea2fea705` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-db27256d-9ee1-4247-8646-f1051f39129b` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-04707d7e-0aba-43e7-a951-ddcdc415b033` |
| 5 | `POST /v1/auth/token` | 200 | 11 | `qa-12fe3c7a-f255-4d84-ab55-ea904d00a549` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 25 | `qa-e13daa05-f2b5-4af8-bb4c-224b86589675` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-cdf0df86-2191-4bdb-a7e8-f2d7cee4ea8e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-12823bbe-b139-45ed-9ed0-e2a6eba4a707` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-1997d685-f532-4e0e-a312-bcdb260a6d2c` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b68bafb0-6e84-4d22-a72d-02282fbbf553` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-0ff7e562-a4ea-430c-a17a-5698e3fa70f1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-68c0a871-d198-423b-a3f5-4a60b321854f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68c0a871-d198-423b-a3f5-4a60b321854f
Content-Type: application/json

--- request body ---
{"handle":"qa-f37d827695d8","displayName":"QA f37d827695d8","password":"****","region":"eu"}

--- response: 201 in 358 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-68c0a871-d198-423b-a3f5-4a60b321854f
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
Location: /v1/accounts/qa-f37d827695d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8819540-7c17-4b31-ab8b-abbdda92c494","handle":"qa-f37d827695d8","displayName":"QA f37d827695d8","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.871510950Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ad7a30dc-5446-49a7-9b43-2aeea2fea705

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad7a30dc-5446-49a7-9b43-2aeea2fea705
Content-Type: application/json

--- request body ---
{"handle":"qa-21f4fa7d3f1b","displayName":"QA 21f4fa7d3f1b","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad7a30dc-5446-49a7-9b43-2aeea2fea705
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
Location: /v1/accounts/qa-21f4fa7d3f1b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dbc3db94-176d-4498-a372-ac24740f0fb4","handle":"qa-21f4fa7d3f1b","displayName":"QA 21f4fa7d3f1b","region":"eu","role":"user","createdAt":"2026-12-12T17:00:06.200634746Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-db27256d-9ee1-4247-8646-f1051f39129b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db27256d-9ee1-4247-8646-f1051f39129b
Content-Type: application/json

--- request body ---
{"handle":"qa-f37d827695d8","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-db27256d-9ee1-4247-8646-f1051f39129b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8819540-7c17-4b31-ab8b-abbdda92c494"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-04707d7e-0aba-43e7-a951-ddcdc415b033

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04707d7e-0aba-43e7-a951-ddcdc415b033
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-21f4fa7d3f1b","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 59 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-04707d7e-0aba-43e7-a951-ddcdc415b033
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
Location: /v1/conversations/cnv_d1e31264-f863-4251-beab-1bda1d49dcf2
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_d1e31264-f863-4251-beab-1bda1d49dcf2","subject":"Lunch?","status":"open","region":"eu","participants":["qa-f37d827695d8","qa-21f4fa7d3f1b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:06.329508288Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-12fe3c7a-f255-4d84-ab55-ea904d00a549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12fe3c7a-f255-4d84-ab55-ea904d00a549
Content-Type: application/json

--- request body ---
{"handle":"qa-21f4fa7d3f1b","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-12fe3c7a-f255-4d84-ab55-ea904d00a549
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dbc3db94-176d-4498-a372-ac24740f0fb4"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_d1e31264-f863-4251-beab-1bda1d49dcf2/messages
correlation: qa-e13daa05-f2b5-4af8-bb4c-224b86589675

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e13daa05-f2b5-4af8-bb4c-224b86589675
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-e13daa05-f2b5-4af8-bb4c-224b86589675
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
Content-Length: 203

{"id":"msg_4957b1f5-44da-40ec-a00c-82b657ab6d8a","conversationId":"cnv_d1e31264-f863-4251-beab-1bda1d49dcf2","sender":"qa-21f4fa7d3f1b","body":"Friday works","createdAt":"2026-12-12T17:00:06.449161562Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_d1e31264-f863-4251-beab-1bda1d49dcf2/messages
correlation: qa-cdf0df86-2191-4bdb-a7e8-f2d7cee4ea8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdf0df86-2191-4bdb-a7e8-f2d7cee4ea8e
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdf0df86-2191-4bdb-a7e8-f2d7cee4ea8e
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
Content-Length: 432

{"items":[{"id":"msg_0bf66a0f-100b-4f63-a457-c9592d758ed0","conversationId":"cnv_d1e31264-f863-4251-beab-1bda1d49dcf2","sender":"qa-f37d827695d8","body":"Free on Friday?","createdAt":"2026-12-12T17:00:06.329723140Z"},{"id":"msg_4957b1f5-44da-40ec-a00c-82b657ab6d8a","conversationId":"cnv_d1e31264-f863-4251-beab-1bda1d49dcf2","sender":"qa-21f4fa7d3f1b","body":"Friday works","createdAt":"2026-12-12T17:00:06.449161562Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12823bbe-b139-45ed-9ed0-e2a6eba4a707

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12823bbe-b139-45ed-9ed0-e2a6eba4a707
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12823bbe-b139-45ed-9ed0-e2a6eba4a707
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
correlation: qa-1997d685-f532-4e0e-a312-bcdb260a6d2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1997d685-f532-4e0e-a312-bcdb260a6d2c
Content-Type: application/json

--- request body ---
{"handle":"qa-21f4fa7d3f1b","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1997d685-f532-4e0e-a312-bcdb260a6d2c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1997d685-f532-4e0e-a312-bcdb260a6d2c"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b68bafb0-6e84-4d22-a72d-02282fbbf553

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b68bafb0-6e84-4d22-a72d-02282fbbf553
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b68bafb0-6e84-4d22-a72d-02282fbbf553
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
correlation: qa-0ff7e562-a4ea-430c-a17a-5698e3fa70f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff7e562-a4ea-430c-a17a-5698e3fa70f1
Content-Type: application/json

--- request body ---
{"handle":"qa-f37d827695d8","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ff7e562-a4ea-430c-a17a-5698e3fa70f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ff7e562-a4ea-430c-a17a-5698e3fa70f1"}
```
