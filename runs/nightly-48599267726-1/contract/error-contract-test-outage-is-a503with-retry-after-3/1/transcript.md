# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 61 | `qa-90b889a1-ddc5-4708-afec-14eda5a92f0b` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-2441efc4-c1b5-4e34-b5f9-63e6c86fa6e9` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-21f1abb0-e736-4489-b92c-6d8cdc9319b4` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-5be9aca1-60dd-43c3-8380-c1e6cc320de1` |
| 5 | `PATCH /v1/accounts/me` | 503 | 27 | `qa-aae0aa83-fabe-4635-afe3-cf895a26804f` |
| 6 | `POST /v1/auth/token` | 200 | 82 | `qa-5f35e6d3-af1e-4e03-81c9-2dbe533ca197` |
| 7 | `DELETE /v1/accounts/me` | 204 | 60 | `qa-66eb9ebe-484d-4aa8-90ae-a3e929baef9e` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-16abd639-1e87-49dc-b804-68ce56c1ccb9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-4dd18ac4-0f2d-4e34-acac-2ba04b29e39f` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-c60bbb80-ad56-4ba0-81e1-813c6976a84f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-90b889a1-ddc5-4708-afec-14eda5a92f0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90b889a1-ddc5-4708-afec-14eda5a92f0b
Content-Type: application/json

--- request body ---
{"handle":"qa-f5acd3af11e2","displayName":"QA f5acd3af11e2","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-90b889a1-ddc5-4708-afec-14eda5a92f0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-f5acd3af11e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a08b7d62-3487-4369-97e7-6567cab2450a","handle":"qa-f5acd3af11e2","displayName":"QA f5acd3af11e2","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.682956958Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2441efc4-c1b5-4e34-b5f9-63e6c86fa6e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2441efc4-c1b5-4e34-b5f9-63e6c86fa6e9
Content-Type: application/json

--- request body ---
{"handle":"qa-b38451799575","displayName":"QA b38451799575","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2441efc4-c1b5-4e34-b5f9-63e6c86fa6e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Location: /v1/accounts/qa-b38451799575
X-Served-Region: eu
Content-Length: 181

{"id":"acc_797933bf-7a57-4061-80df-6e55c096b511","handle":"qa-b38451799575","displayName":"QA b38451799575","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.793801829Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-21f1abb0-e736-4489-b92c-6d8cdc9319b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21f1abb0-e736-4489-b92c-6d8cdc9319b4
Content-Type: application/json

--- request body ---
{"handle":"qa-f5acd3af11e2","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-21f1abb0-e736-4489-b92c-6d8cdc9319b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a08b7d62-3487-4369-97e7-6567cab2450a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5be9aca1-60dd-43c3-8380-c1e6cc320de1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5be9aca1-60dd-43c3-8380-c1e6cc320de1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b38451799575","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5be9aca1-60dd-43c3-8380-c1e6cc320de1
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
Location: /v1/conversations/cnv_84b00c53-f7dc-4d78-bdde-50132d98055d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_84b00c53-f7dc-4d78-bdde-50132d98055d","subject":"Error contract","status":"open","region":"eu","participants":["qa-f5acd3af11e2","qa-b38451799575"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.896893372Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-aae0aa83-fabe-4635-afe3-cf895a26804f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: a23dfe79-60bb-40db-ac90-0d1c7c33ab25
X-Correlation-Id: qa-aae0aa83-fabe-4635-afe3-cf895a26804f
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aae0aa83-fabe-4635-afe3-cf895a26804f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-aae0aa83-fabe-4635-afe3-cf895a26804f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5f35e6d3-af1e-4e03-81c9-2dbe533ca197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f35e6d3-af1e-4e03-81c9-2dbe533ca197
Content-Type: application/json

--- request body ---
{"handle":"qa-b38451799575","password":"****"}

--- response: 200 in 82 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f35e6d3-af1e-4e03-81c9-2dbe533ca197
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_797933bf-7a57-4061-80df-6e55c096b511"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-66eb9ebe-484d-4aa8-90ae-a3e929baef9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66eb9ebe-484d-4aa8-90ae-a3e929baef9e
Content-Type: application/json

--- response: 204 in 60 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-66eb9ebe-484d-4aa8-90ae-a3e929baef9e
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
correlation: qa-16abd639-1e87-49dc-b804-68ce56c1ccb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16abd639-1e87-49dc-b804-68ce56c1ccb9
Content-Type: application/json

--- request body ---
{"handle":"qa-b38451799575","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16abd639-1e87-49dc-b804-68ce56c1ccb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16abd639-1e87-49dc-b804-68ce56c1ccb9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4dd18ac4-0f2d-4e34-acac-2ba04b29e39f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dd18ac4-0f2d-4e34-acac-2ba04b29e39f
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4dd18ac4-0f2d-4e34-acac-2ba04b29e39f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c60bbb80-ad56-4ba0-81e1-813c6976a84f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c60bbb80-ad56-4ba0-81e1-813c6976a84f
Content-Type: application/json

--- request body ---
{"handle":"qa-f5acd3af11e2","password":"****"}

--- response: 401 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c60bbb80-ad56-4ba0-81e1-813c6976a84f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c60bbb80-ad56-4ba0-81e1-813c6976a84f"}
```
