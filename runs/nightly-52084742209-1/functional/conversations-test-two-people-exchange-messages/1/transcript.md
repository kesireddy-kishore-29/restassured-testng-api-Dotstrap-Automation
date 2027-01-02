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
| 1 | `POST /v1/accounts` | 201 | 400 | `qa-b85cc828-c0e5-44ad-af65-21e64dd8bba2` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-7d1b47d9-b227-4d4e-8247-26f875230068` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-62feb1d9-85b7-4c5f-9678-3e1915efedcb` |
| 4 | `POST /v1/conversations` | 201 | 73 | `qa-1d6ad722-6f92-4634-8de4-36a4af7abf5f` |
| 5 | `POST /v1/auth/token` | 200 | 17 | `qa-0e9f8fc8-aa4d-4c52-98ba-937b6e24a295` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 39 | `qa-1792ab5f-1514-40d7-b116-e0db5e892da9` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 27 | `qa-26b035db-1f9c-4d14-aeb1-2e465d07309c` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-b9682820-7aa5-4e91-8723-6c1b417dd0a0` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-41aa6b57-51cc-455a-8434-f342761f1782` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0c14fba3-d9bc-4c66-91c4-214d654c5ae4` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-7423a1a3-b4f5-4ad6-aedf-b64928d50db0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b85cc828-c0e5-44ad-af65-21e64dd8bba2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b85cc828-c0e5-44ad-af65-21e64dd8bba2
Content-Type: application/json

--- request body ---
{"handle":"qa-78a2e4c638b0","displayName":"QA 78a2e4c638b0","password":"****","region":"eu"}

--- response: 201 in 400 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-b85cc828-c0e5-44ad-af65-21e64dd8bba2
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
Location: /v1/accounts/qa-78a2e4c638b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2734f8d1-b20b-4138-9cad-4ea943d7eb44","handle":"qa-78a2e4c638b0","displayName":"QA 78a2e4c638b0","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.448478831Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7d1b47d9-b227-4d4e-8247-26f875230068

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d1b47d9-b227-4d4e-8247-26f875230068
Content-Type: application/json

--- request body ---
{"handle":"qa-4c21ff385a62","displayName":"QA 4c21ff385a62","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d1b47d9-b227-4d4e-8247-26f875230068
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
Location: /v1/accounts/qa-4c21ff385a62
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a82da7f6-492f-4ccb-a152-99626d867b78","handle":"qa-4c21ff385a62","displayName":"QA 4c21ff385a62","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.848179270Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-62feb1d9-85b7-4c5f-9678-3e1915efedcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62feb1d9-85b7-4c5f-9678-3e1915efedcb
Content-Type: application/json

--- request body ---
{"handle":"qa-78a2e4c638b0","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-62feb1d9-85b7-4c5f-9678-3e1915efedcb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2734f8d1-b20b-4138-9cad-4ea943d7eb44"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1d6ad722-6f92-4634-8de4-36a4af7abf5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d6ad722-6f92-4634-8de4-36a4af7abf5f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4c21ff385a62","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 73 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d6ad722-6f92-4634-8de4-36a4af7abf5f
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
Location: /v1/conversations/cnv_934c91c3-ea8a-4567-a043-418be90d2620
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_934c91c3-ea8a-4567-a043-418be90d2620","subject":"Lunch?","status":"open","region":"eu","participants":["qa-78a2e4c638b0","qa-4c21ff385a62"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:09.982479642Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0e9f8fc8-aa4d-4c52-98ba-937b6e24a295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e9f8fc8-aa4d-4c52-98ba-937b6e24a295
Content-Type: application/json

--- request body ---
{"handle":"qa-4c21ff385a62","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e9f8fc8-aa4d-4c52-98ba-937b6e24a295
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a82da7f6-492f-4ccb-a152-99626d867b78"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_934c91c3-ea8a-4567-a043-418be90d2620/messages
correlation: qa-1792ab5f-1514-40d7-b116-e0db5e892da9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1792ab5f-1514-40d7-b116-e0db5e892da9
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 39 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1792ab5f-1514-40d7-b116-e0db5e892da9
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

{"id":"msg_944e5542-6715-4ae7-bdad-a96c48bcda75","conversationId":"cnv_934c91c3-ea8a-4567-a043-418be90d2620","sender":"qa-4c21ff385a62","body":"Friday works","createdAt":"2026-12-27T08:59:10.148526708Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_934c91c3-ea8a-4567-a043-418be90d2620/messages
correlation: qa-26b035db-1f9c-4d14-aeb1-2e465d07309c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b035db-1f9c-4d14-aeb1-2e465d07309c
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-26b035db-1f9c-4d14-aeb1-2e465d07309c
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

{"items":[{"id":"msg_9d920c25-d483-46f0-99c0-56a802064251","conversationId":"cnv_934c91c3-ea8a-4567-a043-418be90d2620","sender":"qa-78a2e4c638b0","body":"Free on Friday?","createdAt":"2026-12-27T08:59:09.983013328Z"},{"id":"msg_944e5542-6715-4ae7-bdad-a96c48bcda75","conversationId":"cnv_934c91c3-ea8a-4567-a043-418be90d2620","sender":"qa-4c21ff385a62","body":"Friday works","createdAt":"2026-12-27T08:59:10.148526708Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9682820-7aa5-4e91-8723-6c1b417dd0a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9682820-7aa5-4e91-8723-6c1b417dd0a0
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9682820-7aa5-4e91-8723-6c1b417dd0a0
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
correlation: qa-41aa6b57-51cc-455a-8434-f342761f1782

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41aa6b57-51cc-455a-8434-f342761f1782
Content-Type: application/json

--- request body ---
{"handle":"qa-4c21ff385a62","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41aa6b57-51cc-455a-8434-f342761f1782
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-41aa6b57-51cc-455a-8434-f342761f1782"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c14fba3-d9bc-4c66-91c4-214d654c5ae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c14fba3-d9bc-4c66-91c4-214d654c5ae4
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c14fba3-d9bc-4c66-91c4-214d654c5ae4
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
correlation: qa-7423a1a3-b4f5-4ad6-aedf-b64928d50db0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7423a1a3-b4f5-4ad6-aedf-b64928d50db0
Content-Type: application/json

--- request body ---
{"handle":"qa-78a2e4c638b0","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7423a1a3-b4f5-4ad6-aedf-b64928d50db0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7423a1a3-b4f5-4ad6-aedf-b64928d50db0"}
```
