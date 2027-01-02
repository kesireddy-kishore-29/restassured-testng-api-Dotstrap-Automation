# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-7cab7a0a-fdc8-4f66-86c4-28f7a533312a` |
| 2 | `POST /v1/accounts` | 201 | 69 | `qa-7b06380b-67a7-4ada-9bcb-536d3d696ad0` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-64d74a30-1983-4746-b876-e644ddbabe23` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-fdcd9e4a-e945-4d40-b3df-96cf8bfdf75e` |
| 5 | `GET /v1/admin/stats` | 503 | 12 | `qa-f101d524-cdad-4760-b082-e651a7a1d139` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-c3d7a41c-fa87-4d8f-8aab-fade9ef2e095` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c899d260-ee00-45fb-948c-ca36980256f1` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-691e57d4-5b63-482a-aa82-24fdb02c886d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-9cb7c729-fcff-4c7e-9c40-2c4bcb65b3f2` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-620a2ef2-7637-4c11-b5b8-d780639db09a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7cab7a0a-fdc8-4f66-86c4-28f7a533312a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cab7a0a-fdc8-4f66-86c4-28f7a533312a
Content-Type: application/json

--- request body ---
{"handle":"qa-e67fdbdc2bba","displayName":"QA e67fdbdc2bba","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cab7a0a-fdc8-4f66-86c4-28f7a533312a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Location: /v1/accounts/qa-e67fdbdc2bba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_869d67df-c04e-42ae-827e-e7453314f0c3","handle":"qa-e67fdbdc2bba","displayName":"QA e67fdbdc2bba","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.604589017Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7b06380b-67a7-4ada-9bcb-536d3d696ad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b06380b-67a7-4ada-9bcb-536d3d696ad0
Content-Type: application/json

--- request body ---
{"handle":"qa-cf51db7e3592","displayName":"QA cf51db7e3592","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b06380b-67a7-4ada-9bcb-536d3d696ad0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Location: /v1/accounts/qa-cf51db7e3592
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f4dd884d-5c68-487c-af60-60837ac2d975","handle":"qa-cf51db7e3592","displayName":"QA cf51db7e3592","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.676230724Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-64d74a30-1983-4746-b876-e644ddbabe23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64d74a30-1983-4746-b876-e644ddbabe23
Content-Type: application/json

--- request body ---
{"handle":"qa-e67fdbdc2bba","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-64d74a30-1983-4746-b876-e644ddbabe23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_869d67df-c04e-42ae-827e-e7453314f0c3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fdcd9e4a-e945-4d40-b3df-96cf8bfdf75e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdcd9e4a-e945-4d40-b3df-96cf8bfdf75e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cf51db7e3592","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdcd9e4a-e945-4d40-b3df-96cf8bfdf75e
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
Location: /v1/conversations/cnv_fc1150ef-5883-44b8-b252-c88bdd7828b8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fc1150ef-5883-44b8-b252-c88bdd7828b8","subject":"Error contract","status":"open","region":"eu","participants":["qa-e67fdbdc2bba","qa-cf51db7e3592"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.772325870Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-f101d524-cdad-4760-b082-e651a7a1d139

--- request headers ---
Accept: application/json
X-Fault-Key: eeb425b5-1493-48b4-9ac2-1f68ee46964f
X-Fault: unavailable-once
X-Correlation-Id: qa-f101d524-cdad-4760-b082-e651a7a1d139
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f101d524-cdad-4760-b082-e651a7a1d139
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-f101d524-cdad-4760-b082-e651a7a1d139"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c3d7a41c-fa87-4d8f-8aab-fade9ef2e095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3d7a41c-fa87-4d8f-8aab-fade9ef2e095
Content-Type: application/json

--- request body ---
{"handle":"qa-cf51db7e3592","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3d7a41c-fa87-4d8f-8aab-fade9ef2e095
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f4dd884d-5c68-487c-af60-60837ac2d975"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c899d260-ee00-45fb-948c-ca36980256f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c899d260-ee00-45fb-948c-ca36980256f1
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c899d260-ee00-45fb-948c-ca36980256f1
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
correlation: qa-691e57d4-5b63-482a-aa82-24fdb02c886d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-691e57d4-5b63-482a-aa82-24fdb02c886d
Content-Type: application/json

--- request body ---
{"handle":"qa-cf51db7e3592","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-691e57d4-5b63-482a-aa82-24fdb02c886d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-691e57d4-5b63-482a-aa82-24fdb02c886d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9cb7c729-fcff-4c7e-9c40-2c4bcb65b3f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cb7c729-fcff-4c7e-9c40-2c4bcb65b3f2
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9cb7c729-fcff-4c7e-9c40-2c4bcb65b3f2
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
correlation: qa-620a2ef2-7637-4c11-b5b8-d780639db09a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-620a2ef2-7637-4c11-b5b8-d780639db09a
Content-Type: application/json

--- request body ---
{"handle":"qa-e67fdbdc2bba","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-620a2ef2-7637-4c11-b5b8-d780639db09a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-620a2ef2-7637-4c11-b5b8-d780639db09a"}
```
