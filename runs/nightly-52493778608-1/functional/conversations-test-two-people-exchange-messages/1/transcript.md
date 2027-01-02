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
| 1 | `POST /v1/accounts` | 201 | 380 | `qa-7df2ef63-6acc-454e-8860-497a14e77291` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-4d70b428-b698-48be-8048-5b89a36a5308` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-a05a2cf5-8c15-431d-a4bd-d37b53001df9` |
| 4 | `POST /v1/conversations` | 201 | 71 | `qa-87bfc65a-3673-4f5f-b19f-584156069d89` |
| 5 | `POST /v1/auth/token` | 200 | 21 | `qa-9ce51fda-d9aa-4ab8-a131-4622637d5f7c` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 25 | `qa-90639dab-72ac-4865-abd1-8e02d5d5135f` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 23 | `qa-fcc7bc4b-95e8-40a3-9418-3de103bfb9f3` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-085c8382-da9b-416c-a014-6e5b9701759f` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-18efcd8f-2264-4d56-bece-527a75988ea1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-35f85265-1508-4de7-ac25-ae78f063cb94` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-7c5a606c-d62a-4d12-8f8c-624504062bcf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7df2ef63-6acc-454e-8860-497a14e77291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7df2ef63-6acc-454e-8860-497a14e77291
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c3836ca2b8","displayName":"QA a7c3836ca2b8","password":"****","region":"eu"}

--- response: 201 in 380 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7df2ef63-6acc-454e-8860-497a14e77291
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
Location: /v1/accounts/qa-a7c3836ca2b8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_105e5a35-1753-4711-8f3c-27a9859ad2f4","handle":"qa-a7c3836ca2b8","displayName":"QA a7c3836ca2b8","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.451893520Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4d70b428-b698-48be-8048-5b89a36a5308

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d70b428-b698-48be-8048-5b89a36a5308
Content-Type: application/json

--- request body ---
{"handle":"qa-e361a5bdec6b","displayName":"QA e361a5bdec6b","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d70b428-b698-48be-8048-5b89a36a5308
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
Location: /v1/accounts/qa-e361a5bdec6b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c31d85c0-a3b3-4eaa-806c-f84d8ef92d8d","handle":"qa-e361a5bdec6b","displayName":"QA e361a5bdec6b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.876218638Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a05a2cf5-8c15-431d-a4bd-d37b53001df9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a05a2cf5-8c15-431d-a4bd-d37b53001df9
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c3836ca2b8","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a05a2cf5-8c15-431d-a4bd-d37b53001df9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_105e5a35-1753-4711-8f3c-27a9859ad2f4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-87bfc65a-3673-4f5f-b19f-584156069d89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87bfc65a-3673-4f5f-b19f-584156069d89
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e361a5bdec6b","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 71 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-87bfc65a-3673-4f5f-b19f-584156069d89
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
Location: /v1/conversations/cnv_0001ce02-f63e-4df7-beba-6822ab277793
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_0001ce02-f63e-4df7-beba-6822ab277793","subject":"Lunch?","status":"open","region":"eu","participants":["qa-a7c3836ca2b8","qa-e361a5bdec6b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:21.059545446Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9ce51fda-d9aa-4ab8-a131-4622637d5f7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ce51fda-d9aa-4ab8-a131-4622637d5f7c
Content-Type: application/json

--- request body ---
{"handle":"qa-e361a5bdec6b","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ce51fda-d9aa-4ab8-a131-4622637d5f7c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c31d85c0-a3b3-4eaa-806c-f84d8ef92d8d"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_0001ce02-f63e-4df7-beba-6822ab277793/messages
correlation: qa-90639dab-72ac-4865-abd1-8e02d5d5135f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90639dab-72ac-4865-abd1-8e02d5d5135f
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-90639dab-72ac-4865-abd1-8e02d5d5135f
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

{"id":"msg_ffff9d3d-4d0c-46ce-a434-e06ed33b4d74","conversationId":"cnv_0001ce02-f63e-4df7-beba-6822ab277793","sender":"qa-e361a5bdec6b","body":"Friday works","createdAt":"2026-12-29T09:44:21.174608148Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_0001ce02-f63e-4df7-beba-6822ab277793/messages
correlation: qa-fcc7bc4b-95e8-40a3-9418-3de103bfb9f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcc7bc4b-95e8-40a3-9418-3de103bfb9f3
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcc7bc4b-95e8-40a3-9418-3de103bfb9f3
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

{"items":[{"id":"msg_2baa3c99-a248-4a09-982d-af38b22d8304","conversationId":"cnv_0001ce02-f63e-4df7-beba-6822ab277793","sender":"qa-a7c3836ca2b8","body":"Free on Friday?","createdAt":"2026-12-29T09:44:21.059838233Z"},{"id":"msg_ffff9d3d-4d0c-46ce-a434-e06ed33b4d74","conversationId":"cnv_0001ce02-f63e-4df7-beba-6822ab277793","sender":"qa-e361a5bdec6b","body":"Friday works","createdAt":"2026-12-29T09:44:21.174608148Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-085c8382-da9b-416c-a014-6e5b9701759f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-085c8382-da9b-416c-a014-6e5b9701759f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-085c8382-da9b-416c-a014-6e5b9701759f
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
correlation: qa-18efcd8f-2264-4d56-bece-527a75988ea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18efcd8f-2264-4d56-bece-527a75988ea1
Content-Type: application/json

--- request body ---
{"handle":"qa-e361a5bdec6b","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18efcd8f-2264-4d56-bece-527a75988ea1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18efcd8f-2264-4d56-bece-527a75988ea1"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35f85265-1508-4de7-ac25-ae78f063cb94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35f85265-1508-4de7-ac25-ae78f063cb94
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35f85265-1508-4de7-ac25-ae78f063cb94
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
correlation: qa-7c5a606c-d62a-4d12-8f8c-624504062bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c5a606c-d62a-4d12-8f8c-624504062bcf
Content-Type: application/json

--- request body ---
{"handle":"qa-a7c3836ca2b8","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c5a606c-d62a-4d12-8f8c-624504062bcf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c5a606c-d62a-4d12-8f8c-624504062bcf"}
```
