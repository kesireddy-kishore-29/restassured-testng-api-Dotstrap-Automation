# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-d620ac98-ecd0-460c-81da-1b65fbd2fdb1` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-6257175f-278e-4463-9e64-f5482415cdd5` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-e095db6c-46b3-4544-8198-b07b896659e2` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-77c53306-3062-4714-a2cc-de843ee11e9f` |
| 5 | `GET /v1/credits/ledger` | 503 | 8 | `qa-f0dcadaf-988c-4752-b384-dd38f9ef3569` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-e362fdd1-db23-4f9e-887a-5c4364219f45` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-10ebf8df-f05e-4b8b-9daf-0e5641958463` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-0cefb53f-1962-4af6-8a43-c3bdf7df776a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-1e0e8779-bb30-45e4-88ce-763c36b0f62c` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-7e885412-1450-4cd5-aaa8-21f7225a0f15` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d620ac98-ecd0-460c-81da-1b65fbd2fdb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d620ac98-ecd0-460c-81da-1b65fbd2fdb1
Content-Type: application/json

--- request body ---
{"handle":"qa-1ef2135b5874","displayName":"QA 1ef2135b5874","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d620ac98-ecd0-460c-81da-1b65fbd2fdb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 8
Location: /v1/accounts/qa-1ef2135b5874
X-Served-Region: eu
Content-Length: 181

{"id":"acc_89b26849-ef71-40e5-89b9-ed29ca5b24f5","handle":"qa-1ef2135b5874","displayName":"QA 1ef2135b5874","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.733832263Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6257175f-278e-4463-9e64-f5482415cdd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6257175f-278e-4463-9e64-f5482415cdd5
Content-Type: application/json

--- request body ---
{"handle":"qa-fc5d8408e672","displayName":"QA fc5d8408e672","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6257175f-278e-4463-9e64-f5482415cdd5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 8
Location: /v1/accounts/qa-fc5d8408e672
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4078a7b3-d3f8-41da-b762-ca7c09b3bad3","handle":"qa-fc5d8408e672","displayName":"QA fc5d8408e672","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.760772516Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e095db6c-46b3-4544-8198-b07b896659e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e095db6c-46b3-4544-8198-b07b896659e2
Content-Type: application/json

--- request body ---
{"handle":"qa-1ef2135b5874","password":"****"}

--- response: 200 in 54 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e095db6c-46b3-4544-8198-b07b896659e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_89b26849-ef71-40e5-89b9-ed29ca5b24f5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-77c53306-3062-4714-a2cc-de843ee11e9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77c53306-3062-4714-a2cc-de843ee11e9f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fc5d8408e672","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-77c53306-3062-4714-a2cc-de843ee11e9f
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
Location: /v1/conversations/cnv_39977116-329c-451a-9092-330b19361a93
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_39977116-329c-451a-9092-330b19361a93","subject":"Error contract","status":"open","region":"eu","participants":["qa-1ef2135b5874","qa-fc5d8408e672"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.860511931Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f0dcadaf-988c-4752-b384-dd38f9ef3569

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 32d14d3d-d54e-47c2-94ce-d775f7c814dc
X-Correlation-Id: qa-f0dcadaf-988c-4752-b384-dd38f9ef3569
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0dcadaf-988c-4752-b384-dd38f9ef3569
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-f0dcadaf-988c-4752-b384-dd38f9ef3569"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e362fdd1-db23-4f9e-887a-5c4364219f45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e362fdd1-db23-4f9e-887a-5c4364219f45
Content-Type: application/json

--- request body ---
{"handle":"qa-fc5d8408e672","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e362fdd1-db23-4f9e-887a-5c4364219f45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4078a7b3-d3f8-41da-b762-ca7c09b3bad3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10ebf8df-f05e-4b8b-9daf-0e5641958463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10ebf8df-f05e-4b8b-9daf-0e5641958463
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10ebf8df-f05e-4b8b-9daf-0e5641958463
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-0cefb53f-1962-4af6-8a43-c3bdf7df776a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cefb53f-1962-4af6-8a43-c3bdf7df776a
Content-Type: application/json

--- request body ---
{"handle":"qa-fc5d8408e672","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0cefb53f-1962-4af6-8a43-c3bdf7df776a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0cefb53f-1962-4af6-8a43-c3bdf7df776a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e0e8779-bb30-45e4-88ce-763c36b0f62c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e0e8779-bb30-45e4-88ce-763c36b0f62c
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e0e8779-bb30-45e4-88ce-763c36b0f62c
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-7e885412-1450-4cd5-aaa8-21f7225a0f15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e885412-1450-4cd5-aaa8-21f7225a0f15
Content-Type: application/json

--- request body ---
{"handle":"qa-1ef2135b5874","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e885412-1450-4cd5-aaa8-21f7225a0f15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7e885412-1450-4cd5-aaa8-21f7225a0f15"}
```
