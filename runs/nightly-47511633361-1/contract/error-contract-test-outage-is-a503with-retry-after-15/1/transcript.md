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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-53c7618b-17e8-4a9f-a10f-98caace65fc2` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-ac72fe57-9279-462b-afbb-1d355feceb1c` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-ca108f5c-63c8-40ab-ad2a-28f861425d18` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-64a80053-0f9b-4171-b8c9-0030eefc6826` |
| 5 | `POST /v1/credits/purchases` | 503 | 21 | `qa-cfc00fe9-be10-4ade-b57e-54dd3f32309c` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-b6dd57c9-04f2-4fc2-9360-0fe191ad8409` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-cd749084-a74d-492b-bf4f-c0b8bf8f39f3` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-4e365d1d-ae10-4c11-a3f4-68a9259f009f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-11569ef7-8af0-4cbf-8311-9a559d29c6f6` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-db4dcd78-447d-4028-be65-0c899e29676d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53c7618b-17e8-4a9f-a10f-98caace65fc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53c7618b-17e8-4a9f-a10f-98caace65fc2
Content-Type: application/json

--- request body ---
{"handle":"qa-16ab8130e587","displayName":"QA 16ab8130e587","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-53c7618b-17e8-4a9f-a10f-98caace65fc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Location: /v1/accounts/qa-16ab8130e587
X-Served-Region: eu
Content-Length: 181

{"id":"acc_602df95c-1b8d-4e94-a7c2-91a7cda1c3ea","handle":"qa-16ab8130e587","displayName":"QA 16ab8130e587","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.448790809Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ac72fe57-9279-462b-afbb-1d355feceb1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac72fe57-9279-462b-afbb-1d355feceb1c
Content-Type: application/json

--- request body ---
{"handle":"qa-47f56cea0efa","displayName":"QA 47f56cea0efa","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac72fe57-9279-462b-afbb-1d355feceb1c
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
Location: /v1/accounts/qa-47f56cea0efa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_67a3d0f1-53d9-4594-892d-c033bf10a9e4","handle":"qa-47f56cea0efa","displayName":"QA 47f56cea0efa","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.515554356Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ca108f5c-63c8-40ab-ad2a-28f861425d18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca108f5c-63c8-40ab-ad2a-28f861425d18
Content-Type: application/json

--- request body ---
{"handle":"qa-16ab8130e587","password":"****"}

--- response: 200 in 43 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca108f5c-63c8-40ab-ad2a-28f861425d18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_602df95c-1b8d-4e94-a7c2-91a7cda1c3ea"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-64a80053-0f9b-4171-b8c9-0030eefc6826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64a80053-0f9b-4171-b8c9-0030eefc6826
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-47f56cea0efa","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-64a80053-0f9b-4171-b8c9-0030eefc6826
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
Location: /v1/conversations/cnv_727f6ae7-30dc-4984-bd85-195a81495798
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_727f6ae7-30dc-4984-bd85-195a81495798","subject":"Error contract","status":"open","region":"eu","participants":["qa-16ab8130e587","qa-47f56cea0efa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.585565574Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cfc00fe9-be10-4ade-b57e-54dd3f32309c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
Idempotency-Key: qa-68229217c7204b56a45b58f9ab838a7a
X-Fault-Key: e272741a-29a4-433f-8565-7da1d1efeed3
X-Correlation-Id: qa-cfc00fe9-be10-4ade-b57e-54dd3f32309c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfc00fe9-be10-4ade-b57e-54dd3f32309c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-cfc00fe9-be10-4ade-b57e-54dd3f32309c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b6dd57c9-04f2-4fc2-9360-0fe191ad8409

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6dd57c9-04f2-4fc2-9360-0fe191ad8409
Content-Type: application/json

--- request body ---
{"handle":"qa-47f56cea0efa","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6dd57c9-04f2-4fc2-9360-0fe191ad8409
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67a3d0f1-53d9-4594-892d-c033bf10a9e4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cd749084-a74d-492b-bf4f-c0b8bf8f39f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd749084-a74d-492b-bf4f-c0b8bf8f39f3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cd749084-a74d-492b-bf4f-c0b8bf8f39f3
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
correlation: qa-4e365d1d-ae10-4c11-a3f4-68a9259f009f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e365d1d-ae10-4c11-a3f4-68a9259f009f
Content-Type: application/json

--- request body ---
{"handle":"qa-47f56cea0efa","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e365d1d-ae10-4c11-a3f4-68a9259f009f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e365d1d-ae10-4c11-a3f4-68a9259f009f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11569ef7-8af0-4cbf-8311-9a559d29c6f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11569ef7-8af0-4cbf-8311-9a559d29c6f6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11569ef7-8af0-4cbf-8311-9a559d29c6f6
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
correlation: qa-db4dcd78-447d-4028-be65-0c899e29676d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db4dcd78-447d-4028-be65-0c899e29676d
Content-Type: application/json

--- request body ---
{"handle":"qa-16ab8130e587","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db4dcd78-447d-4028-be65-0c899e29676d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db4dcd78-447d-4028-be65-0c899e29676d"}
```
