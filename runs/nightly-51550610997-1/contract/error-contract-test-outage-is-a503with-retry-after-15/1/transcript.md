# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-3eb93276-f6ae-4f3e-9893-c1e65a8e6b01` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-de052ec2-4d68-494e-b3b0-608e87130880` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-4d2ac9c3-8995-4571-81de-3f5701223ba1` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-f74dd413-4322-4615-b676-3a487d77cd9b` |
| 5 | `POST /v1/credits/purchases` | 503 | 11 | `qa-e8ddf0ac-89f2-4ef5-9a58-86ee191796a3` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-a9b1ed44-0076-4583-bc3f-36539d641770` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-39a2d404-b023-4031-8103-fcd2fd8413d0` |
| 8 | `POST /v1/auth/token` | 401 | 82 | `qa-9466f3c6-47b2-40b2-9c89-ee32f6331132` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-1279ad07-2fe2-4491-967e-e2a0bce3e99a` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-82585abd-504b-4509-b79f-8d3ad286c1b5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3eb93276-f6ae-4f3e-9893-c1e65a8e6b01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eb93276-f6ae-4f3e-9893-c1e65a8e6b01
Content-Type: application/json

--- request body ---
{"handle":"qa-d7f886d6cf90","displayName":"QA d7f886d6cf90","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3eb93276-f6ae-4f3e-9893-c1e65a8e6b01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Location: /v1/accounts/qa-d7f886d6cf90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a97c900-1d77-46fd-a533-34b1c2464ce7","handle":"qa-d7f886d6cf90","displayName":"QA d7f886d6cf90","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.807104471Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-de052ec2-4d68-494e-b3b0-608e87130880

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de052ec2-4d68-494e-b3b0-608e87130880
Content-Type: application/json

--- request body ---
{"handle":"qa-11752e7897d2","displayName":"QA 11752e7897d2","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-de052ec2-4d68-494e-b3b0-608e87130880
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Location: /v1/accounts/qa-11752e7897d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe7389f6-f89e-484f-8a8e-16df44cc47ed","handle":"qa-11752e7897d2","displayName":"QA 11752e7897d2","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.840531829Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4d2ac9c3-8995-4571-81de-3f5701223ba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d2ac9c3-8995-4571-81de-3f5701223ba1
Content-Type: application/json

--- request body ---
{"handle":"qa-d7f886d6cf90","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d2ac9c3-8995-4571-81de-3f5701223ba1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a97c900-1d77-46fd-a533-34b1c2464ce7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f74dd413-4322-4615-b676-3a487d77cd9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f74dd413-4322-4615-b676-3a487d77cd9b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-11752e7897d2","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f74dd413-4322-4615-b676-3a487d77cd9b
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
Location: /v1/conversations/cnv_41cc4725-ba92-42e2-b03f-dc5407151c63
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_41cc4725-ba92-42e2-b03f-dc5407151c63","subject":"Error contract","status":"open","region":"eu","participants":["qa-d7f886d6cf90","qa-11752e7897d2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.889124865Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e8ddf0ac-89f2-4ef5-9a58-86ee191796a3

--- request headers ---
Accept: application/json
X-Fault-Key: cedda69a-2582-4f1c-8125-4adaeb0f25cf
Idempotency-Key: qa-8a05adae26ae4da69dae1d0f14bdb1c2
X-Fault: unavailable-once
X-Correlation-Id: qa-e8ddf0ac-89f2-4ef5-9a58-86ee191796a3
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8ddf0ac-89f2-4ef5-9a58-86ee191796a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-e8ddf0ac-89f2-4ef5-9a58-86ee191796a3"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a9b1ed44-0076-4583-bc3f-36539d641770

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9b1ed44-0076-4583-bc3f-36539d641770
Content-Type: application/json

--- request body ---
{"handle":"qa-11752e7897d2","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9b1ed44-0076-4583-bc3f-36539d641770
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe7389f6-f89e-484f-8a8e-16df44cc47ed"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-39a2d404-b023-4031-8103-fcd2fd8413d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39a2d404-b023-4031-8103-fcd2fd8413d0
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-39a2d404-b023-4031-8103-fcd2fd8413d0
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
correlation: qa-9466f3c6-47b2-40b2-9c89-ee32f6331132

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9466f3c6-47b2-40b2-9c89-ee32f6331132
Content-Type: application/json

--- request body ---
{"handle":"qa-11752e7897d2","password":"****"}

--- response: 401 in 82 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9466f3c6-47b2-40b2-9c89-ee32f6331132
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9466f3c6-47b2-40b2-9c89-ee32f6331132"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1279ad07-2fe2-4491-967e-e2a0bce3e99a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1279ad07-2fe2-4491-967e-e2a0bce3e99a
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1279ad07-2fe2-4491-967e-e2a0bce3e99a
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
correlation: qa-82585abd-504b-4509-b79f-8d3ad286c1b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82585abd-504b-4509-b79f-8d3ad286c1b5
Content-Type: application/json

--- request body ---
{"handle":"qa-d7f886d6cf90","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82585abd-504b-4509-b79f-8d3ad286c1b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82585abd-504b-4509-b79f-8d3ad286c1b5"}
```
