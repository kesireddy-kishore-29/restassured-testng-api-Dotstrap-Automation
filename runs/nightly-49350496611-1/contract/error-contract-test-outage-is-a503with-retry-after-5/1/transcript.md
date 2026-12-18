# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-dc57385c-db54-4d07-877e-6a3651fbce5b` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-37c5e6ec-114c-45b4-a6f6-f335b7dc3c45` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-287e6c7d-ecc1-4a75-bd79-6abd7df30d93` |
| 4 | `POST /v1/conversations` | 201 | 46 | `qa-32100751-c274-4999-9016-29fca58aeb22` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 8 | `qa-17da0d0c-87fa-45fa-9945-1c839ac80804` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-870b0b65-4f96-46f2-a8f8-9f1b240df7db` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-093684c2-8d68-49fb-abf7-b663ab4b14bc` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-47bd3849-c6f9-434a-8dea-96c7d0f6a4d2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-31d8bb47-b21f-42e8-9928-88cc26b1c039` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-2a0868cb-5800-45cd-bc8f-fc8b8a85eb18` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc57385c-db54-4d07-877e-6a3651fbce5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc57385c-db54-4d07-877e-6a3651fbce5b
Content-Type: application/json

--- request body ---
{"handle":"qa-419a4eef1b41","displayName":"QA 419a4eef1b41","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc57385c-db54-4d07-877e-6a3651fbce5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 9
Location: /v1/accounts/qa-419a4eef1b41
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63564c15-fd6b-4404-ab94-1e627faaf845","handle":"qa-419a4eef1b41","displayName":"QA 419a4eef1b41","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.952169049Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-37c5e6ec-114c-45b4-a6f6-f335b7dc3c45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37c5e6ec-114c-45b4-a6f6-f335b7dc3c45
Content-Type: application/json

--- request body ---
{"handle":"qa-64aecd347c39","displayName":"QA 64aecd347c39","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-37c5e6ec-114c-45b4-a6f6-f335b7dc3c45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 9
Location: /v1/accounts/qa-64aecd347c39
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d14b6325-1b2d-42b1-b44d-b3ecc1ee3879","handle":"qa-64aecd347c39","displayName":"QA 64aecd347c39","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.973580914Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-287e6c7d-ecc1-4a75-bd79-6abd7df30d93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-287e6c7d-ecc1-4a75-bd79-6abd7df30d93
Content-Type: application/json

--- request body ---
{"handle":"qa-419a4eef1b41","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-287e6c7d-ecc1-4a75-bd79-6abd7df30d93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63564c15-fd6b-4404-ab94-1e627faaf845"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-32100751-c274-4999-9016-29fca58aeb22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32100751-c274-4999-9016-29fca58aeb22
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-64aecd347c39","subject":"Error contract","message":"Hi"}

--- response: 201 in 46 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-32100751-c274-4999-9016-29fca58aeb22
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
Location: /v1/conversations/cnv_3ca42f88-86b5-4f94-a2f8-e24fd17c5ab1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3ca42f88-86b5-4f94-a2f8-e24fd17c5ab1","subject":"Error contract","status":"open","region":"eu","participants":["qa-419a4eef1b41","qa-64aecd347c39"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.062923354Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-419a4eef1b41
correlation: qa-17da0d0c-87fa-45fa-9945-1c839ac80804

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: e9e92ada-27e2-4efe-b23b-001fa968efa4
X-Correlation-Id: qa-17da0d0c-87fa-45fa-9945-1c839ac80804
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17da0d0c-87fa-45fa-9945-1c839ac80804
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-419a4eef1b41","correlationId":"qa-17da0d0c-87fa-45fa-9945-1c839ac80804"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-870b0b65-4f96-46f2-a8f8-9f1b240df7db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-870b0b65-4f96-46f2-a8f8-9f1b240df7db
Content-Type: application/json

--- request body ---
{"handle":"qa-64aecd347c39","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-870b0b65-4f96-46f2-a8f8-9f1b240df7db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d14b6325-1b2d-42b1-b44d-b3ecc1ee3879"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-093684c2-8d68-49fb-abf7-b663ab4b14bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-093684c2-8d68-49fb-abf7-b663ab4b14bc
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-093684c2-8d68-49fb-abf7-b663ab4b14bc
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
correlation: qa-47bd3849-c6f9-434a-8dea-96c7d0f6a4d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47bd3849-c6f9-434a-8dea-96c7d0f6a4d2
Content-Type: application/json

--- request body ---
{"handle":"qa-64aecd347c39","password":"****"}

--- response: 401 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47bd3849-c6f9-434a-8dea-96c7d0f6a4d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-47bd3849-c6f9-434a-8dea-96c7d0f6a4d2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31d8bb47-b21f-42e8-9928-88cc26b1c039

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31d8bb47-b21f-42e8-9928-88cc26b1c039
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31d8bb47-b21f-42e8-9928-88cc26b1c039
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
correlation: qa-2a0868cb-5800-45cd-bc8f-fc8b8a85eb18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a0868cb-5800-45cd-bc8f-fc8b8a85eb18
Content-Type: application/json

--- request body ---
{"handle":"qa-419a4eef1b41","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a0868cb-5800-45cd-bc8f-fc8b8a85eb18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a0868cb-5800-45cd-bc8f-fc8b8a85eb18"}
```
