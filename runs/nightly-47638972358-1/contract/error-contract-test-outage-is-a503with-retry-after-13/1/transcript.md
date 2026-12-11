# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-5198dbcb-526e-4355-82c0-4004e134ba73` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-c647d2cb-1920-44b2-9adb-b0979bc7ad3a` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-8128e261-6aa2-4ab0-8df0-554828a32450` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-20cff2eb-46f5-4d64-8d10-e088e75382ab` |
| 5 | `GET /v1/credits/balance` | 503 | 20 | `qa-daf4b6db-9a4e-4cd6-a7a9-a5f02907b7d1` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-1ac18373-20d1-49e8-81aa-01a7d559a328` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-d46e574e-9be4-4576-b1c4-e571d8775207` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-ceb44840-46a2-45ac-8069-72c9ac6ed333` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-8428d5cf-d07b-4469-9af3-d881f981162d` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-e85a9090-73cc-461b-8842-48538f7529b2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5198dbcb-526e-4355-82c0-4004e134ba73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5198dbcb-526e-4355-82c0-4004e134ba73
Content-Type: application/json

--- request body ---
{"handle":"qa-11e1c40bf34c","displayName":"QA 11e1c40bf34c","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-5198dbcb-526e-4355-82c0-4004e134ba73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Location: /v1/accounts/qa-11e1c40bf34c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f8b30cd-fa5d-438c-ae60-b58cfa154162","handle":"qa-11e1c40bf34c","displayName":"QA 11e1c40bf34c","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.214448590Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c647d2cb-1920-44b2-9adb-b0979bc7ad3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c647d2cb-1920-44b2-9adb-b0979bc7ad3a
Content-Type: application/json

--- request body ---
{"handle":"qa-03ae4287f804","displayName":"QA 03ae4287f804","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-c647d2cb-1920-44b2-9adb-b0979bc7ad3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Location: /v1/accounts/qa-03ae4287f804
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7758c062-fd90-4d37-920a-ca9d8e307132","handle":"qa-03ae4287f804","displayName":"QA 03ae4287f804","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.250524551Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8128e261-6aa2-4ab0-8df0-554828a32450

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8128e261-6aa2-4ab0-8df0-554828a32450
Content-Type: application/json

--- request body ---
{"handle":"qa-11e1c40bf34c","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-8128e261-6aa2-4ab0-8df0-554828a32450
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f8b30cd-fa5d-438c-ae60-b58cfa154162"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-20cff2eb-46f5-4d64-8d10-e088e75382ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20cff2eb-46f5-4d64-8d10-e088e75382ab
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-03ae4287f804","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-20cff2eb-46f5-4d64-8d10-e088e75382ab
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
Location: /v1/conversations/cnv_38a90756-4241-484c-9deb-f3080a77043b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_38a90756-4241-484c-9deb-f3080a77043b","subject":"Error contract","status":"open","region":"eu","participants":["qa-11e1c40bf34c","qa-03ae4287f804"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.323075744Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-daf4b6db-9a4e-4cd6-a7a9-a5f02907b7d1

--- request headers ---
Accept: application/json
X-Fault-Key: c2947533-aa02-4cfb-a6c8-d412329ec8dc
X-Fault: unavailable-once
X-Correlation-Id: qa-daf4b6db-9a4e-4cd6-a7a9-a5f02907b7d1
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-daf4b6db-9a4e-4cd6-a7a9-a5f02907b7d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-daf4b6db-9a4e-4cd6-a7a9-a5f02907b7d1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1ac18373-20d1-49e8-81aa-01a7d559a328

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ac18373-20d1-49e8-81aa-01a7d559a328
Content-Type: application/json

--- request body ---
{"handle":"qa-03ae4287f804","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ac18373-20d1-49e8-81aa-01a7d559a328
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7758c062-fd90-4d37-920a-ca9d8e307132"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d46e574e-9be4-4576-b1c4-e571d8775207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d46e574e-9be4-4576-b1c4-e571d8775207
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d46e574e-9be4-4576-b1c4-e571d8775207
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
correlation: qa-ceb44840-46a2-45ac-8069-72c9ac6ed333

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceb44840-46a2-45ac-8069-72c9ac6ed333
Content-Type: application/json

--- request body ---
{"handle":"qa-03ae4287f804","password":"****"}

--- response: 401 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceb44840-46a2-45ac-8069-72c9ac6ed333
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ceb44840-46a2-45ac-8069-72c9ac6ed333"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8428d5cf-d07b-4469-9af3-d881f981162d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8428d5cf-d07b-4469-9af3-d881f981162d
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8428d5cf-d07b-4469-9af3-d881f981162d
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
correlation: qa-e85a9090-73cc-461b-8842-48538f7529b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e85a9090-73cc-461b-8842-48538f7529b2
Content-Type: application/json

--- request body ---
{"handle":"qa-11e1c40bf34c","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e85a9090-73cc-461b-8842-48538f7529b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e85a9090-73cc-461b-8842-48538f7529b2"}
```
