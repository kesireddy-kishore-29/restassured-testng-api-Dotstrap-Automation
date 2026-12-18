# Transcript: Every operation in the OpenAPI document answers as documented (checked per response)

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#everyOperationConformsToTheOpenApiDocument` |
| Features | FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 23 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-52a5099d-87c3-4854-b25a-14b1a25135fb` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-1fdcc3d7-71a0-4fd1-85d2-0e9694e72349` |
| 3 | `GET /health` | 200 | 10 | `qa-2d8bd073-f36a-4370-8d86-009be979f882` |
| 4 | `POST /v1/auth/token` | 200 | 10 | `qa-cf3b150a-a1ef-4345-9439-dbec0fd00cba` |
| 5 | `GET /v1/accounts/me` | 200 | 6 | `qa-7e999f20-963b-4a06-8d91-4183f6b7db45` |
| 6 | `PATCH /v1/accounts/me` | 200 | 4 | `qa-0ec4403b-4bb2-4471-851f-458e843f6aa3` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-2ea499e9-5d62-4f7c-ac07-2af05a15cfea` |
| 8 | `POST /v1/conversations` | 201 | 10 | `qa-772d5500-e522-4254-811a-c4f3f13d7eea` |
| 9 | `GET /v1/conversations` | 200 | 5 | `qa-1dd6adb5-9c50-4cc3-ac80-26d5a6bc7f39` |
| 10 | `POST /v1/auth/token` | 200 | 9 | `qa-d4d2468a-06d0-4d82-aec5-39eafcf265b9` |
| 11 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-60073e26-2da2-4fbb-bd35-bb605f70a66f` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-14bbeaf0-1947-4419-babb-20f2e25a51a6` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 6 | `qa-6288619e-5515-4d56-8c92-de88283dfbe5` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-d1e4a1bd-3f4d-405e-b640-d6bb94f33ded` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 3 | `qa-83e2642f-6ff5-4918-8ed4-7bf86027be07` |
| 16 | `GET /v1/credits/balance` | 200 | 2 | `qa-3e0a84c3-4e74-4f39-9757-9b71113b8bdd` |
| 17 | `GET /v1/credits/ledger` | 200 | 2 | `qa-87f1b29b-1b25-45bb-b1cf-c7d9a3b7bc7b` |
| 18 | `POST /v1/credits/purchases` | 201 | 7 | `qa-291c67d7-a5c8-45fb-8b57-171ec07aa672` |
| 19 | `GET /v1/admin/stats` | 403 | 2 | `qa-23a65fdf-c48a-4e10-af42-d67e7b3ca685` |
| 20 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-f09b2a26-a73b-4ead-8eb5-7448261d1044` |
| 21 | `POST /v1/auth/token` | 401 | 2 | `qa-4c246dad-a037-4930-bb67-32eedb8a252d` |
| 22 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-7468ceda-6b6b-4f0e-804c-50c82891aab9` |
| 23 | `POST /v1/auth/token` | 401 | 5 | `qa-8cc5cbf0-9e82-4123-98fa-7d4e12676dab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-52a5099d-87c3-4854-b25a-14b1a25135fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52a5099d-87c3-4854-b25a-14b1a25135fb
Content-Type: application/json

--- request body ---
{"handle":"qa-19227a7771b4","displayName":"QA 19227a7771b4","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-52a5099d-87c3-4854-b25a-14b1a25135fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Location: /v1/accounts/qa-19227a7771b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f2b38925-7cdd-4511-be5f-5e720a56fe9b","handle":"qa-19227a7771b4","displayName":"QA 19227a7771b4","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.471500005Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1fdcc3d7-71a0-4fd1-85d2-0e9694e72349

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fdcc3d7-71a0-4fd1-85d2-0e9694e72349
Content-Type: application/json

--- request body ---
{"handle":"qa-a22e950649a8","displayName":"QA a22e950649a8","password":"****","region":"us"}

--- response: 201 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fdcc3d7-71a0-4fd1-85d2-0e9694e72349
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Location: /v1/accounts/qa-a22e950649a8
X-Served-Region: us
Content-Length: 181

{"id":"acc_bae385cb-fc62-426c-9350-60344cc9e599","handle":"qa-a22e950649a8","displayName":"QA a22e950649a8","region":"us","role":"user","createdAt":"2026-12-18T08:28:20.492916151Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-2d8bd073-f36a-4370-8d86-009be979f882

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d8bd073-f36a-4370-8d86-009be979f882
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d8bd073-f36a-4370-8d86-009be979f882
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-cf3b150a-a1ef-4345-9439-dbec0fd00cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf3b150a-a1ef-4345-9439-dbec0fd00cba
Content-Type: application/json

--- request body ---
{"handle":"qa-19227a7771b4","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf3b150a-a1ef-4345-9439-dbec0fd00cba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f2b38925-7cdd-4511-be5f-5e720a56fe9b"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-7e999f20-963b-4a06-8d91-4183f6b7db45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e999f20-963b-4a06-8d91-4183f6b7db45
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e999f20-963b-4a06-8d91-4183f6b7db45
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
Content-Length: 181

{"id":"acc_f2b38925-7cdd-4511-be5f-5e720a56fe9b","handle":"qa-19227a7771b4","displayName":"QA 19227a7771b4","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.471500005Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-0ec4403b-4bb2-4471-851f-458e843f6aa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ec4403b-4bb2-4471-851f-458e843f6aa3
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ec4403b-4bb2-4471-851f-458e843f6aa3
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
Content-Length: 178

{"id":"acc_f2b38925-7cdd-4511-be5f-5e720a56fe9b","handle":"qa-19227a7771b4","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.471500005Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-a22e950649a8
correlation: qa-2ea499e9-5d62-4f7c-ac07-2af05a15cfea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ea499e9-5d62-4f7c-ac07-2af05a15cfea
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ea499e9-5d62-4f7c-ac07-2af05a15cfea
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
Content-Length: 74

{"handle":"qa-a22e950649a8","displayName":"QA a22e950649a8","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-772d5500-e522-4254-811a-c4f3f13d7eea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-772d5500-e522-4254-811a-c4f3f13d7eea
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a22e950649a8","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-772d5500-e522-4254-811a-c4f3f13d7eea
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
Location: /v1/conversations/cnv_42823499-4929-4bb3-a35f-fb9e35854fa1
X-Data-Region: us
Content-Length: 238

{"id":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-19227a7771b4","qa-a22e950649a8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.574651627Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-1dd6adb5-9c50-4cc3-ac80-26d5a6bc7f39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1dd6adb5-9c50-4cc3-ac80-26d5a6bc7f39
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1dd6adb5-9c50-4cc3-ac80-26d5a6bc7f39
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
Content-Length: 260

{"items":[{"id":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-19227a7771b4","qa-a22e950649a8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.574651627Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d4d2468a-06d0-4d82-aec5-39eafcf265b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4d2468a-06d0-4d82-aec5-39eafcf265b9
Content-Type: application/json

--- request body ---
{"handle":"qa-a22e950649a8","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4d2468a-06d0-4d82-aec5-39eafcf265b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bae385cb-fc62-426c-9350-60344cc9e599"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_42823499-4929-4bb3-a35f-fb9e35854fa1
correlation: qa-60073e26-2da2-4fbb-bd35-bb605f70a66f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60073e26-2da2-4fbb-bd35-bb605f70a66f
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-60073e26-2da2-4fbb-bd35-bb605f70a66f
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-19227a7771b4","qa-a22e950649a8"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-18T08:28:20.574651627Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_42823499-4929-4bb3-a35f-fb9e35854fa1/messages
correlation: qa-14bbeaf0-1947-4419-babb-20f2e25a51a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14bbeaf0-1947-4419-babb-20f2e25a51a6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-14bbeaf0-1947-4419-babb-20f2e25a51a6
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
X-Served-Region: us
Content-Length: 215

{"items":[{"id":"msg_0e5a8090-8a31-41f7-8a58-1fdbd59e2edf","conversationId":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","sender":"qa-19227a7771b4","body":"Hi","createdAt":"2026-12-18T08:28:20.574656441Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_42823499-4929-4bb3-a35f-fb9e35854fa1/messages
correlation: qa-6288619e-5515-4d56-8c92-de88283dfbe5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6288619e-5515-4d56-8c92-de88283dfbe5
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6288619e-5515-4d56-8c92-de88283dfbe5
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
X-Served-Region: us
Content-Length: 196

{"id":"msg_d877045c-6443-427f-87d4-54eacbf8594c","conversationId":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","sender":"qa-a22e950649a8","body":"Reply","createdAt":"2026-12-18T08:28:20.636971293Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_42823499-4929-4bb3-a35f-fb9e35854fa1/read
correlation: qa-d1e4a1bd-3f4d-405e-b640-d6bb94f33ded

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1e4a1bd-3f4d-405e-b640-d6bb94f33ded
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1e4a1bd-3f4d-405e-b640-d6bb94f33ded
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
Content-Length: 77

{"conversationId":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_42823499-4929-4bb3-a35f-fb9e35854fa1/close
correlation: qa-83e2642f-6ff5-4918-8ed4-7bf86027be07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83e2642f-6ff5-4918-8ed4-7bf86027be07
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-83e2642f-6ff5-4918-8ed4-7bf86027be07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-19227a7771b4","qa-a22e950649a8"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.574651627Z","closedAt":"2026-12-18T08:28:20.658272268Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-3e0a84c3-4e74-4f39-9757-9b71113b8bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e0a84c3-4e74-4f39-9757-9b71113b8bdd
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e0a84c3-4e74-4f39-9757-9b71113b8bdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_f2b38925-7cdd-4511-be5f-5e720a56fe9b"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-87f1b29b-1b25-45bb-b1cf-c7d9a3b7bc7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87f1b29b-1b25-45bb-b1cf-c7d9a3b7bc7b
Content-Type: application/json

--- response: 200 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-87f1b29b-1b25-45bb-b1cf-c7d9a3b7bc7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 393

{"items":[{"id":"led_00f10566-bd2c-41c3-ab2d-b6a2141a8af4","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-18T08:28:20.471510289Z"},{"id":"led_c1c84f06-4dbf-4750-8435-1e496f4aa8f9","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_42823499-4929-4bb3-a35f-fb9e35854fa1","createdAt":"2026-12-18T08:28:20.574642426Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-291c67d7-a5c8-45fb-8b57-171ec07aa672

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ec054c5b0fdd435ab85b545e9dc07c7a
X-Correlation-Id: qa-291c67d7-a5c8-45fb-8b57-171ec07aa672
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-291c67d7-a5c8-45fb-8b57-171ec07aa672
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_0216d73a-b20a-4eef-aab4-2546948b45d8
Content-Length: 144

{"id":"pur_0216d73a-b20a-4eef-aab4-2546948b45d8","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-18T08:28:20.678855931Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-23a65fdf-c48a-4e10-af42-d67e7b3ca685

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23a65fdf-c48a-4e10-af42-d67e7b3ca685
Content-Type: application/json

--- response: 403 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23a65fdf-c48a-4e10-af42-d67e7b3ca685
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-23a65fdf-c48a-4e10-af42-d67e7b3ca685"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f09b2a26-a73b-4ead-8eb5-7448261d1044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f09b2a26-a73b-4ead-8eb5-7448261d1044
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f09b2a26-a73b-4ead-8eb5-7448261d1044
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
X-Served-Region: us
```

## 21. POST /v1/auth/token

```text
#21 POST http://localhost:7070/v1/auth/token
correlation: qa-4c246dad-a037-4930-bb67-32eedb8a252d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c246dad-a037-4930-bb67-32eedb8a252d
Content-Type: application/json

--- request body ---
{"handle":"qa-a22e950649a8","password":"****"}

--- response: 401 in 2 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c246dad-a037-4930-bb67-32eedb8a252d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c246dad-a037-4930-bb67-32eedb8a252d"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7468ceda-6b6b-4f0e-804c-50c82891aab9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7468ceda-6b6b-4f0e-804c-50c82891aab9
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7468ceda-6b6b-4f0e-804c-50c82891aab9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
```

## 23. POST /v1/auth/token

```text
#23 POST http://localhost:7070/v1/auth/token
correlation: qa-8cc5cbf0-9e82-4123-98fa-7d4e12676dab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cc5cbf0-9e82-4123-98fa-7d4e12676dab
Content-Type: application/json

--- request body ---
{"handle":"qa-19227a7771b4","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8cc5cbf0-9e82-4123-98fa-7d4e12676dab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8cc5cbf0-9e82-4123-98fa-7d4e12676dab"}
```
