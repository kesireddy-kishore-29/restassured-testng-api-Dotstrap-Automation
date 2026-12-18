# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-a551ceda-8d21-4d69-b191-ee8e14f732db` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-cb707b34-1310-4aea-9cc2-3c179fb54700` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-26e2786a-4259-48d4-92c0-39755b6f889d` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-a8f42fb1-8e2a-4c56-99d5-734cf9080549` |
| 5 | `GET /v1/conversations` | 503 | 22 | `qa-42d86223-1151-4cc1-82c0-db007dd523a2` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-1258c58a-e217-4fa7-8686-c7cf44b16503` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-79a0d254-94ee-46e5-ae7f-2eb005cd84e1` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-d34330df-661c-4047-9e83-ff4cad9df53a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-6288da99-3162-458a-a8c1-5bd1b39bd4a1` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-b8c70f27-4e8b-4809-b29b-50bb9a4c3a8b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a551ceda-8d21-4d69-b191-ee8e14f732db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a551ceda-8d21-4d69-b191-ee8e14f732db
Content-Type: application/json

--- request body ---
{"handle":"qa-1e51bee4c84d","displayName":"QA 1e51bee4c84d","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a551ceda-8d21-4d69-b191-ee8e14f732db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 7
Location: /v1/accounts/qa-1e51bee4c84d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bdfd4a7f-49d1-4dfc-94e7-42872bb27f45","handle":"qa-1e51bee4c84d","displayName":"QA 1e51bee4c84d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.605149309Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cb707b34-1310-4aea-9cc2-3c179fb54700

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb707b34-1310-4aea-9cc2-3c179fb54700
Content-Type: application/json

--- request body ---
{"handle":"qa-3cc995988654","displayName":"QA 3cc995988654","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb707b34-1310-4aea-9cc2-3c179fb54700
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 7
Location: /v1/accounts/qa-3cc995988654
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b6d8706f-6656-4567-9049-00b397ce2a05","handle":"qa-3cc995988654","displayName":"QA 3cc995988654","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.672742081Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-26e2786a-4259-48d4-92c0-39755b6f889d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26e2786a-4259-48d4-92c0-39755b6f889d
Content-Type: application/json

--- request body ---
{"handle":"qa-1e51bee4c84d","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-26e2786a-4259-48d4-92c0-39755b6f889d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bdfd4a7f-49d1-4dfc-94e7-42872bb27f45"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a8f42fb1-8e2a-4c56-99d5-734cf9080549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8f42fb1-8e2a-4c56-99d5-734cf9080549
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3cc995988654","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8f42fb1-8e2a-4c56-99d5-734cf9080549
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
Location: /v1/conversations/cnv_24a97289-6eab-483d-99f3-6c3d6990877e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_24a97289-6eab-483d-99f3-6c3d6990877e","subject":"Error contract","status":"open","region":"eu","participants":["qa-1e51bee4c84d","qa-3cc995988654"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.753358766Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-42d86223-1151-4cc1-82c0-db007dd523a2

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 6adac904-09b9-44de-8205-67e9298adef7
X-Correlation-Id: qa-42d86223-1151-4cc1-82c0-db007dd523a2
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42d86223-1151-4cc1-82c0-db007dd523a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-42d86223-1151-4cc1-82c0-db007dd523a2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1258c58a-e217-4fa7-8686-c7cf44b16503

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1258c58a-e217-4fa7-8686-c7cf44b16503
Content-Type: application/json

--- request body ---
{"handle":"qa-3cc995988654","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1258c58a-e217-4fa7-8686-c7cf44b16503
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b6d8706f-6656-4567-9049-00b397ce2a05"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79a0d254-94ee-46e5-ae7f-2eb005cd84e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79a0d254-94ee-46e5-ae7f-2eb005cd84e1
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79a0d254-94ee-46e5-ae7f-2eb005cd84e1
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
correlation: qa-d34330df-661c-4047-9e83-ff4cad9df53a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d34330df-661c-4047-9e83-ff4cad9df53a
Content-Type: application/json

--- request body ---
{"handle":"qa-3cc995988654","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d34330df-661c-4047-9e83-ff4cad9df53a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d34330df-661c-4047-9e83-ff4cad9df53a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6288da99-3162-458a-a8c1-5bd1b39bd4a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6288da99-3162-458a-a8c1-5bd1b39bd4a1
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6288da99-3162-458a-a8c1-5bd1b39bd4a1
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
correlation: qa-b8c70f27-4e8b-4809-b29b-50bb9a4c3a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8c70f27-4e8b-4809-b29b-50bb9a4c3a8b
Content-Type: application/json

--- request body ---
{"handle":"qa-1e51bee4c84d","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8c70f27-4e8b-4809-b29b-50bb9a4c3a8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8c70f27-4e8b-4809-b29b-50bb9a4c3a8b"}
```
