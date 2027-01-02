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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-2f8bf2a9-dbca-43e0-a714-ca746ab1e026` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-a4835f7e-6c9a-444a-aa7b-03d924124330` |
| 3 | `POST /v1/accounts` | 201 | 6 | `qa-658bf0ea-3965-498a-ab68-9ac39f4a6093` |
| 4 | `POST /v1/auth/token` | 200 | 12 | `qa-08db97f9-74f5-49eb-8adb-b8f0c70dc552` |
| 5 | `POST /v1/conversations` | 201 | 3 | `qa-6c70dd5f-5424-4864-a8c7-239105eacdcc` |
| 6 | `POST /v1/auth/token` | 200 | 5 | `qa-d3243ef7-c422-451a-b15a-9681fa00c58f` |
| 7 | `GET /v1/conversations/{id}` | 403 | 4 | `qa-f93050c4-b400-47af-b90b-2882e22edfab` |
| 8 | `GET /v1/conversations/{id}/messages` | 403 | 4 | `qa-1821dc68-15e6-4aad-9cd2-9c0a0e80d3da` |
| 9 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-0a8023b4-85f6-4dd1-9ee5-89ab8ea4d699` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6e252e46-f014-4879-b9de-3c2696455225` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-e72c6470-ddae-48aa-b486-ea34ab3c1644` |
| 12 | `POST /v1/auth/token` | 200 | 5 | `qa-e0d137b5-3427-46d2-80d8-a38535b3f180` |
| 13 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-24f02a67-8ceb-4c3d-a4df-3a379dc862b0` |
| 14 | `POST /v1/auth/token` | 401 | 4 | `qa-6b43235b-c93c-401e-94de-df34f60a5824` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-26942e7b-1701-48ac-b733-ff2e4ac71d53` |
| 16 | `POST /v1/auth/token` | 401 | 5 | `qa-a0b189b9-34d0-4ce5-ac17-2844c561e609` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2f8bf2a9-dbca-43e0-a714-ca746ab1e026

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f8bf2a9-dbca-43e0-a714-ca746ab1e026
Content-Type: application/json

--- request body ---
{"handle":"qa-211ad65883e0","displayName":"QA 211ad65883e0","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f8bf2a9-dbca-43e0-a714-ca746ab1e026
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-211ad65883e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df05bb31-82a5-43cd-b3c3-72bc6fea0608","handle":"qa-211ad65883e0","displayName":"QA 211ad65883e0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:36.067801558Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a4835f7e-6c9a-444a-aa7b-03d924124330

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4835f7e-6c9a-444a-aa7b-03d924124330
Content-Type: application/json

--- request body ---
{"handle":"qa-2f0ab05923c6","displayName":"QA 2f0ab05923c6","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4835f7e-6c9a-444a-aa7b-03d924124330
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
Location: /v1/accounts/qa-2f0ab05923c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3a5a649-074e-4af7-9e18-c82af844f053","handle":"qa-2f0ab05923c6","displayName":"QA 2f0ab05923c6","region":"eu","role":"user","createdAt":"2026-12-31T09:35:36.083624001Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-658bf0ea-3965-498a-ab68-9ac39f4a6093

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-658bf0ea-3965-498a-ab68-9ac39f4a6093
Content-Type: application/json

--- request body ---
{"handle":"qa-af5e38a16987","displayName":"QA af5e38a16987","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-658bf0ea-3965-498a-ab68-9ac39f4a6093
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-af5e38a16987
X-Served-Region: eu
Content-Length: 181

{"id":"acc_899e8143-f163-4666-aaa2-8463540184da","handle":"qa-af5e38a16987","displayName":"QA af5e38a16987","region":"eu","role":"user","createdAt":"2026-12-31T09:35:36.100273850Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-08db97f9-74f5-49eb-8adb-b8f0c70dc552

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08db97f9-74f5-49eb-8adb-b8f0c70dc552
Content-Type: application/json

--- request body ---
{"handle":"qa-211ad65883e0","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-08db97f9-74f5-49eb-8adb-b8f0c70dc552
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df05bb31-82a5-43cd-b3c3-72bc6fea0608"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-6c70dd5f-5424-4864-a8c7-239105eacdcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c70dd5f-5424-4864-a8c7-239105eacdcc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2f0ab05923c6","subject":"Private","message":"Just us"}

--- response: 201 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c70dd5f-5424-4864-a8c7-239105eacdcc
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
Location: /v1/conversations/cnv_ce826e75-db87-44af-87fa-7839a483698c
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_ce826e75-db87-44af-87fa-7839a483698c","subject":"Private","status":"open","region":"eu","participants":["qa-211ad65883e0","qa-2f0ab05923c6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:36.125851785Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d3243ef7-c422-451a-b15a-9681fa00c58f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3243ef7-c422-451a-b15a-9681fa00c58f
Content-Type: application/json

--- request body ---
{"handle":"qa-af5e38a16987","password":"****"}

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3243ef7-c422-451a-b15a-9681fa00c58f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_899e8143-f163-4666-aaa2-8463540184da"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_ce826e75-db87-44af-87fa-7839a483698c
correlation: qa-f93050c4-b400-47af-b90b-2882e22edfab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93050c4-b400-47af-b90b-2882e22edfab
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f93050c4-b400-47af-b90b-2882e22edfab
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ce826e75-db87-44af-87fa-7839a483698c","correlationId":"qa-f93050c4-b400-47af-b90b-2882e22edfab"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_ce826e75-db87-44af-87fa-7839a483698c/messages
correlation: qa-1821dc68-15e6-4aad-9cd2-9c0a0e80d3da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1821dc68-15e6-4aad-9cd2-9c0a0e80d3da
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1821dc68-15e6-4aad-9cd2-9c0a0e80d3da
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ce826e75-db87-44af-87fa-7839a483698c/messages","correlationId":"qa-1821dc68-15e6-4aad-9cd2-9c0a0e80d3da"}
```

## 9. POST /v1/conversations/{id}/messages

```text
#9 POST http://localhost:7070/v1/conversations/cnv_ce826e75-db87-44af-87fa-7839a483698c/messages
correlation: qa-0a8023b4-85f6-4dd1-9ee5-89ab8ea4d699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a8023b4-85f6-4dd1-9ee5-89ab8ea4d699
Content-Type: application/json

--- request body ---
{"body":"Let me in"}

--- response: 403 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a8023b4-85f6-4dd1-9ee5-89ab8ea4d699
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ce826e75-db87-44af-87fa-7839a483698c/messages","correlationId":"qa-0a8023b4-85f6-4dd1-9ee5-89ab8ea4d699"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e252e46-f014-4879-b9de-3c2696455225

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e252e46-f014-4879-b9de-3c2696455225
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e252e46-f014-4879-b9de-3c2696455225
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
correlation: qa-e72c6470-ddae-48aa-b486-ea34ab3c1644

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e72c6470-ddae-48aa-b486-ea34ab3c1644
Content-Type: application/json

--- request body ---
{"handle":"qa-af5e38a16987","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e72c6470-ddae-48aa-b486-ea34ab3c1644
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e72c6470-ddae-48aa-b486-ea34ab3c1644"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-e0d137b5-3427-46d2-80d8-a38535b3f180

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0d137b5-3427-46d2-80d8-a38535b3f180
Content-Type: application/json

--- request body ---
{"handle":"qa-2f0ab05923c6","password":"****"}

--- response: 200 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0d137b5-3427-46d2-80d8-a38535b3f180
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3a5a649-074e-4af7-9e18-c82af844f053"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24f02a67-8ceb-4c3d-a4df-3a379dc862b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24f02a67-8ceb-4c3d-a4df-3a379dc862b0
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24f02a67-8ceb-4c3d-a4df-3a379dc862b0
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
correlation: qa-6b43235b-c93c-401e-94de-df34f60a5824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b43235b-c93c-401e-94de-df34f60a5824
Content-Type: application/json

--- request body ---
{"handle":"qa-2f0ab05923c6","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b43235b-c93c-401e-94de-df34f60a5824
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b43235b-c93c-401e-94de-df34f60a5824"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26942e7b-1701-48ac-b733-ff2e4ac71d53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26942e7b-1701-48ac-b733-ff2e4ac71d53
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26942e7b-1701-48ac-b733-ff2e4ac71d53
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
correlation: qa-a0b189b9-34d0-4ce5-ac17-2844c561e609

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0b189b9-34d0-4ce5-ac17-2844c561e609
Content-Type: application/json

--- request body ---
{"handle":"qa-211ad65883e0","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0b189b9-34d0-4ce5-ac17-2844c561e609
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0b189b9-34d0-4ce5-ac17-2844c561e609"}
```
