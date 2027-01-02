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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-5b733441-983d-448d-8478-3092e5bfc560` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-69e23aaa-540d-409d-a8f7-387a29fe902f` |
| 3 | `GET /health` | 200 | 12 | `qa-223d8abf-27c3-40e1-b2bb-3a3cfdd9d0c9` |
| 4 | `POST /v1/auth/token` | 200 | 10 | `qa-07e962fc-8346-42a9-b14d-515990c68269` |
| 5 | `GET /v1/accounts/me` | 200 | 14 | `qa-42ea0759-c6f3-4bfd-b92e-72347e566ed5` |
| 6 | `PATCH /v1/accounts/me` | 200 | 8 | `qa-4bef7c36-e97d-4594-a364-b69cda4b9e1c` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-056616c0-5860-44e4-a296-eba42c8b8f5f` |
| 8 | `POST /v1/conversations` | 201 | 7 | `qa-e315c9e4-ee54-48e9-a927-0e2ef7d34f98` |
| 9 | `GET /v1/conversations` | 200 | 45 | `qa-b6b50f6e-98a5-4438-b043-3d83be69234d` |
| 10 | `POST /v1/auth/token` | 200 | 7 | `qa-963bfe7b-9355-4790-b878-aec0fa642516` |
| 11 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-9a125fef-bbdf-4df6-b1e9-b61151d60bb3` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-2fafbe0b-66d3-4aed-b884-b4604b5c414f` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-d6de64be-b5f0-4e20-b02b-3ccff2a1cd21` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 3 | `qa-3048ca13-b432-48de-a63f-5a828b2e3733` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-54be226d-303e-44ac-a59f-a3b19cbb4fe1` |
| 16 | `GET /v1/credits/balance` | 200 | 3 | `qa-7d572204-cb67-40dd-ab8b-7236a8dd7f34` |
| 17 | `GET /v1/credits/ledger` | 200 | 6 | `qa-90f02c57-8231-4b50-af5a-cd80f1cb5e67` |
| 18 | `POST /v1/credits/purchases` | 201 | 4 | `qa-b3425240-b132-4979-ab86-7c1e5646fcdc` |
| 19 | `GET /v1/admin/stats` | 403 | 4 | `qa-a985eab8-168c-4d09-b3bd-2a34fe6c5086` |
| 20 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-722c7107-36d4-4529-bb49-0542d54e594d` |
| 21 | `POST /v1/auth/token` | 401 | 3 | `qa-5fc7dbcb-fdc9-47f7-a495-d0ed7fe9a287` |
| 22 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-33fece2a-0733-41a5-be32-ff656109fdfa` |
| 23 | `POST /v1/auth/token` | 401 | 6 | `qa-7aed825d-d900-44cb-ac11-9ed4e535ae80` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5b733441-983d-448d-8478-3092e5bfc560

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b733441-983d-448d-8478-3092e5bfc560
Content-Type: application/json

--- request body ---
{"handle":"qa-a6207bd7e365","displayName":"QA a6207bd7e365","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b733441-983d-448d-8478-3092e5bfc560
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 6
Location: /v1/accounts/qa-a6207bd7e365
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12885703-678b-409f-9716-437aab47cae8","handle":"qa-a6207bd7e365","displayName":"QA a6207bd7e365","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.927479413Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-69e23aaa-540d-409d-a8f7-387a29fe902f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69e23aaa-540d-409d-a8f7-387a29fe902f
Content-Type: application/json

--- request body ---
{"handle":"qa-fa48e3a8b541","displayName":"QA fa48e3a8b541","password":"****","region":"us"}

--- response: 201 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-69e23aaa-540d-409d-a8f7-387a29fe902f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 6
Location: /v1/accounts/qa-fa48e3a8b541
X-Served-Region: us
Content-Length: 181

{"id":"acc_c09fc3e8-e7a0-4b47-9a30-76baf28126b9","handle":"qa-fa48e3a8b541","displayName":"QA fa48e3a8b541","region":"us","role":"user","createdAt":"2026-12-24T08:59:21.954838865Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-223d8abf-27c3-40e1-b2bb-3a3cfdd9d0c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-223d8abf-27c3-40e1-b2bb-3a3cfdd9d0c9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-223d8abf-27c3-40e1-b2bb-3a3cfdd9d0c9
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
correlation: qa-07e962fc-8346-42a9-b14d-515990c68269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07e962fc-8346-42a9-b14d-515990c68269
Content-Type: application/json

--- request body ---
{"handle":"qa-a6207bd7e365","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-07e962fc-8346-42a9-b14d-515990c68269
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12885703-678b-409f-9716-437aab47cae8"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-42ea0759-c6f3-4bfd-b92e-72347e566ed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42ea0759-c6f3-4bfd-b92e-72347e566ed5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-42ea0759-c6f3-4bfd-b92e-72347e566ed5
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

{"id":"acc_12885703-678b-409f-9716-437aab47cae8","handle":"qa-a6207bd7e365","displayName":"QA a6207bd7e365","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.927479413Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-4bef7c36-e97d-4594-a364-b69cda4b9e1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bef7c36-e97d-4594-a364-b69cda4b9e1c
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bef7c36-e97d-4594-a364-b69cda4b9e1c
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

{"id":"acc_12885703-678b-409f-9716-437aab47cae8","handle":"qa-a6207bd7e365","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.927479413Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-fa48e3a8b541
correlation: qa-056616c0-5860-44e4-a296-eba42c8b8f5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-056616c0-5860-44e4-a296-eba42c8b8f5f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-056616c0-5860-44e4-a296-eba42c8b8f5f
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

{"handle":"qa-fa48e3a8b541","displayName":"QA fa48e3a8b541","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-e315c9e4-ee54-48e9-a927-0e2ef7d34f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e315c9e4-ee54-48e9-a927-0e2ef7d34f98
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fa48e3a8b541","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e315c9e4-ee54-48e9-a927-0e2ef7d34f98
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
Location: /v1/conversations/cnv_e8d9c121-5016-445b-921b-393a71f21042
X-Data-Region: us
Content-Length: 238

{"id":"cnv_e8d9c121-5016-445b-921b-393a71f21042","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a6207bd7e365","qa-fa48e3a8b541"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:22.069025577Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-b6b50f6e-98a5-4438-b043-3d83be69234d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6b50f6e-98a5-4438-b043-3d83be69234d
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6b50f6e-98a5-4438-b043-3d83be69234d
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

{"items":[{"id":"cnv_e8d9c121-5016-445b-921b-393a71f21042","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a6207bd7e365","qa-fa48e3a8b541"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:22.069025577Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-963bfe7b-9355-4790-b878-aec0fa642516

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-963bfe7b-9355-4790-b878-aec0fa642516
Content-Type: application/json

--- request body ---
{"handle":"qa-fa48e3a8b541","password":"****"}

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-963bfe7b-9355-4790-b878-aec0fa642516
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c09fc3e8-e7a0-4b47-9a30-76baf28126b9"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_e8d9c121-5016-445b-921b-393a71f21042
correlation: qa-9a125fef-bbdf-4df6-b1e9-b61151d60bb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a125fef-bbdf-4df6-b1e9-b61151d60bb3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a125fef-bbdf-4df6-b1e9-b61151d60bb3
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

{"id":"cnv_e8d9c121-5016-445b-921b-393a71f21042","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-a6207bd7e365","qa-fa48e3a8b541"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-24T08:59:22.069025577Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_e8d9c121-5016-445b-921b-393a71f21042/messages
correlation: qa-2fafbe0b-66d3-4aed-b884-b4604b5c414f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fafbe0b-66d3-4aed-b884-b4604b5c414f
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fafbe0b-66d3-4aed-b884-b4604b5c414f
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

{"items":[{"id":"msg_4e7f48c2-01c3-434a-8f0d-88bcd38fe5b2","conversationId":"cnv_e8d9c121-5016-445b-921b-393a71f21042","sender":"qa-a6207bd7e365","body":"Hi","createdAt":"2026-12-24T08:59:22.069030505Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_e8d9c121-5016-445b-921b-393a71f21042/messages
correlation: qa-d6de64be-b5f0-4e20-b02b-3ccff2a1cd21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6de64be-b5f0-4e20-b02b-3ccff2a1cd21
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6de64be-b5f0-4e20-b02b-3ccff2a1cd21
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

{"id":"msg_5bcbb6b1-0f8d-4189-9ebf-86d629ee8b91","conversationId":"cnv_e8d9c121-5016-445b-921b-393a71f21042","sender":"qa-fa48e3a8b541","body":"Reply","createdAt":"2026-12-24T08:59:22.177925753Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_e8d9c121-5016-445b-921b-393a71f21042/read
correlation: qa-3048ca13-b432-48de-a63f-5a828b2e3733

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3048ca13-b432-48de-a63f-5a828b2e3733
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3048ca13-b432-48de-a63f-5a828b2e3733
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

{"conversationId":"cnv_e8d9c121-5016-445b-921b-393a71f21042","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_e8d9c121-5016-445b-921b-393a71f21042/close
correlation: qa-54be226d-303e-44ac-a59f-a3b19cbb4fe1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54be226d-303e-44ac-a59f-a3b19cbb4fe1
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-54be226d-303e-44ac-a59f-a3b19cbb4fe1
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

{"id":"cnv_e8d9c121-5016-445b-921b-393a71f21042","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-a6207bd7e365","qa-fa48e3a8b541"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-24T08:59:22.069025577Z","closedAt":"2026-12-24T08:59:22.191589441Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-7d572204-cb67-40dd-ab8b-7236a8dd7f34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d572204-cb67-40dd-ab8b-7236a8dd7f34
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d572204-cb67-40dd-ab8b-7236a8dd7f34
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

{"balance":4,"currency":"credits","accountId":"acc_12885703-678b-409f-9716-437aab47cae8"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-90f02c57-8231-4b50-af5a-cd80f1cb5e67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90f02c57-8231-4b50-af5a-cd80f1cb5e67
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-90f02c57-8231-4b50-af5a-cd80f1cb5e67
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

{"items":[{"id":"led_61b21c0f-f422-4d81-9a9d-63c83a502203","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-24T08:59:21.927486330Z"},{"id":"led_5362c91a-35a9-47aa-8bce-4398f0af2c5b","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_e8d9c121-5016-445b-921b-393a71f21042","createdAt":"2026-12-24T08:59:22.069016737Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b3425240-b132-4979-ab86-7c1e5646fcdc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9a3eac0079db464eb709306334a4618e
X-Correlation-Id: qa-b3425240-b132-4979-ab86-7c1e5646fcdc
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3425240-b132-4979-ab86-7c1e5646fcdc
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
Location: /v1/credits/purchases/pur_b801b06b-02ff-4c8f-a707-28b00425586e
Content-Length: 144

{"id":"pur_b801b06b-02ff-4c8f-a707-28b00425586e","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-24T08:59:22.214406936Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-a985eab8-168c-4d09-b3bd-2a34fe6c5086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a985eab8-168c-4d09-b3bd-2a34fe6c5086
Content-Type: application/json

--- response: 403 in 4 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a985eab8-168c-4d09-b3bd-2a34fe6c5086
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-a985eab8-168c-4d09-b3bd-2a34fe6c5086"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-722c7107-36d4-4529-bb49-0542d54e594d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-722c7107-36d4-4529-bb49-0542d54e594d
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-722c7107-36d4-4529-bb49-0542d54e594d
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
correlation: qa-5fc7dbcb-fdc9-47f7-a495-d0ed7fe9a287

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fc7dbcb-fdc9-47f7-a495-d0ed7fe9a287
Content-Type: application/json

--- request body ---
{"handle":"qa-fa48e3a8b541","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fc7dbcb-fdc9-47f7-a495-d0ed7fe9a287
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5fc7dbcb-fdc9-47f7-a495-d0ed7fe9a287"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33fece2a-0733-41a5-be32-ff656109fdfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33fece2a-0733-41a5-be32-ff656109fdfa
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33fece2a-0733-41a5-be32-ff656109fdfa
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
correlation: qa-7aed825d-d900-44cb-ac11-9ed4e535ae80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aed825d-d900-44cb-ac11-9ed4e535ae80
Content-Type: application/json

--- request body ---
{"handle":"qa-a6207bd7e365","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7aed825d-d900-44cb-ac11-9ed4e535ae80
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7aed825d-d900-44cb-ac11-9ed4e535ae80"}
```
