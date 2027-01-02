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
| 1 | `POST /v1/accounts` | 201 | 378 | `qa-fc3ac485-125a-4676-a303-b97b157b7e6f` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-80807fd4-eb92-42ed-8add-7d7f9d5df0bf` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-f8fd190f-fc55-4050-a8fa-073808451518` |
| 4 | `POST /v1/conversations` | 201 | 43 | `qa-d3ee6018-4749-4ca9-a47c-1f911c8974c8` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-8af7f064-93c8-49dc-bfdb-974d648265ce` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-59e43a03-060b-4e2c-8b21-d42d4a06161c` |
| 7 | `GET /v1/conversations/{id}` | 200 | 5 | `qa-f69f3b78-de68-4591-83f8-711a59570e7c` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 24 | `qa-bb680f65-9e45-4ab8-aee3-ff3e7abd3f9f` |
| 9 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-8421024b-2550-4c76-8044-8ecb827b83e8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-96007cc7-2b6a-42dc-b175-b1360be902fa` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-9071f509-03af-40fa-bd47-ed89beed78ca` |
| 12 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-6fa099d1-4633-46cf-8f29-47b075a40ee8` |
| 13 | `POST /v1/auth/token` | 401 | 11 | `qa-84ebd872-8fb5-4fd4-bb3b-de14c865c7f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fc3ac485-125a-4676-a303-b97b157b7e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc3ac485-125a-4676-a303-b97b157b7e6f
Content-Type: application/json

--- request body ---
{"handle":"qa-f7cdaf2f6b6a","displayName":"QA f7cdaf2f6b6a","password":"****","region":"eu"}

--- response: 201 in 378 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc3ac485-125a-4676-a303-b97b157b7e6f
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
Location: /v1/accounts/qa-f7cdaf2f6b6a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a3a7facb-75f9-4a9f-8894-dc1f2c72a32d","handle":"qa-f7cdaf2f6b6a","displayName":"QA f7cdaf2f6b6a","region":"eu","role":"user","createdAt":"2026-12-25T09:11:03.405017393Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-80807fd4-eb92-42ed-8add-7d7f9d5df0bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80807fd4-eb92-42ed-8add-7d7f9d5df0bf
Content-Type: application/json

--- request body ---
{"handle":"qa-1e7133a1f7f1","displayName":"QA 1e7133a1f7f1","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-80807fd4-eb92-42ed-8add-7d7f9d5df0bf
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
Location: /v1/accounts/qa-1e7133a1f7f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dfdde7b8-0e71-4e94-ba02-ee8e4a1e606d","handle":"qa-1e7133a1f7f1","displayName":"QA 1e7133a1f7f1","region":"eu","role":"user","createdAt":"2026-12-25T09:11:03.641351751Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f8fd190f-fc55-4050-a8fa-073808451518

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8fd190f-fc55-4050-a8fa-073808451518
Content-Type: application/json

--- request body ---
{"handle":"qa-f7cdaf2f6b6a","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8fd190f-fc55-4050-a8fa-073808451518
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a3a7facb-75f9-4a9f-8894-dc1f2c72a32d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d3ee6018-4749-4ca9-a47c-1f911c8974c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3ee6018-4749-4ca9-a47c-1f911c8974c8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1e7133a1f7f1","subject":"Updates","message":"First"}

--- response: 201 in 43 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3ee6018-4749-4ca9-a47c-1f911c8974c8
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
Location: /v1/conversations/cnv_d063ea0c-457a-474b-bc5e-fef18733217a
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_d063ea0c-457a-474b-bc5e-fef18733217a","subject":"Updates","status":"open","region":"eu","participants":["qa-f7cdaf2f6b6a","qa-1e7133a1f7f1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:03.761939551Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d063ea0c-457a-474b-bc5e-fef18733217a/messages
correlation: qa-8af7f064-93c8-49dc-bfdb-974d648265ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8af7f064-93c8-49dc-bfdb-974d648265ce
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-8af7f064-93c8-49dc-bfdb-974d648265ce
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

{"id":"msg_99478013-987c-4341-9c9c-b310bb97e389","conversationId":"cnv_d063ea0c-457a-474b-bc5e-fef18733217a","sender":"qa-f7cdaf2f6b6a","body":"Second","createdAt":"2026-12-25T09:11:03.838050416Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-59e43a03-060b-4e2c-8b21-d42d4a06161c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59e43a03-060b-4e2c-8b21-d42d4a06161c
Content-Type: application/json

--- request body ---
{"handle":"qa-1e7133a1f7f1","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-59e43a03-060b-4e2c-8b21-d42d4a06161c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dfdde7b8-0e71-4e94-ba02-ee8e4a1e606d"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_d063ea0c-457a-474b-bc5e-fef18733217a
correlation: qa-f69f3b78-de68-4591-83f8-711a59570e7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f69f3b78-de68-4591-83f8-711a59570e7c
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-f69f3b78-de68-4591-83f8-711a59570e7c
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

{"id":"cnv_d063ea0c-457a-474b-bc5e-fef18733217a","subject":"Updates","status":"open","region":"eu","participants":["qa-f7cdaf2f6b6a","qa-1e7133a1f7f1"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-25T09:11:03.761939551Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_d063ea0c-457a-474b-bc5e-fef18733217a/read
correlation: qa-bb680f65-9e45-4ab8-aee3-ff3e7abd3f9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb680f65-9e45-4ab8-aee3-ff3e7abd3f9f
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb680f65-9e45-4ab8-aee3-ff3e7abd3f9f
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

{"conversationId":"cnv_d063ea0c-457a-474b-bc5e-fef18733217a","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_d063ea0c-457a-474b-bc5e-fef18733217a
correlation: qa-8421024b-2550-4c76-8044-8ecb827b83e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8421024b-2550-4c76-8044-8ecb827b83e8
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-8421024b-2550-4c76-8044-8ecb827b83e8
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

{"id":"cnv_d063ea0c-457a-474b-bc5e-fef18733217a","subject":"Updates","status":"open","region":"eu","participants":["qa-f7cdaf2f6b6a","qa-1e7133a1f7f1"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-25T09:11:03.761939551Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-96007cc7-2b6a-42dc-b175-b1360be902fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96007cc7-2b6a-42dc-b175-b1360be902fa
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-96007cc7-2b6a-42dc-b175-b1360be902fa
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
correlation: qa-9071f509-03af-40fa-bd47-ed89beed78ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9071f509-03af-40fa-bd47-ed89beed78ca
Content-Type: application/json

--- request body ---
{"handle":"qa-1e7133a1f7f1","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9071f509-03af-40fa-bd47-ed89beed78ca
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9071f509-03af-40fa-bd47-ed89beed78ca"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fa099d1-4633-46cf-8f29-47b075a40ee8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fa099d1-4633-46cf-8f29-47b075a40ee8
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fa099d1-4633-46cf-8f29-47b075a40ee8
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
correlation: qa-84ebd872-8fb5-4fd4-bb3b-de14c865c7f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84ebd872-8fb5-4fd4-bb3b-de14c865c7f6
Content-Type: application/json

--- request body ---
{"handle":"qa-f7cdaf2f6b6a","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-84ebd872-8fb5-4fd4-bb3b-de14c865c7f6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-84ebd872-8fb5-4fd4-bb3b-de14c865c7f6"}
```
