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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-83ab08ef-eca8-479a-ae58-ccbf03726891` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-bbada6a5-9975-4207-9f90-8157158f0620` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-b6648577-a0ce-4d94-a860-584ea6752ec0` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-501cca9e-64d3-43e4-9f16-91408b37467a` |
| 5 | `PATCH /v1/accounts/me` | 503 | 20 | `qa-72586eb3-6218-4073-bc5a-400ab625a3c7` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-47d96a75-64df-4468-ae4c-84a9abd136d8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-ce3de96f-38b8-491f-8967-4e0300e39272` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-926ee681-fd22-4bfc-863c-ed413a326a9b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8e1f29f2-4c19-41a7-a485-7134608f17e7` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-bc1097c3-28a9-4546-8805-4e1c121f2491` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-83ab08ef-eca8-479a-ae58-ccbf03726891

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83ab08ef-eca8-479a-ae58-ccbf03726891
Content-Type: application/json

--- request body ---
{"handle":"qa-c589e5517f7c","displayName":"QA c589e5517f7c","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-83ab08ef-eca8-479a-ae58-ccbf03726891
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-c589e5517f7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_530cb872-51ce-4112-80ec-746d8b926a21","handle":"qa-c589e5517f7c","displayName":"QA c589e5517f7c","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.611252295Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bbada6a5-9975-4207-9f90-8157158f0620

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbada6a5-9975-4207-9f90-8157158f0620
Content-Type: application/json

--- request body ---
{"handle":"qa-56c8ca2c4577","displayName":"QA 56c8ca2c4577","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbada6a5-9975-4207-9f90-8157158f0620
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-56c8ca2c4577
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c3d6aae-8b8d-4200-b07c-0ba2216c17e6","handle":"qa-56c8ca2c4577","displayName":"QA 56c8ca2c4577","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.656640959Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b6648577-a0ce-4d94-a860-584ea6752ec0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6648577-a0ce-4d94-a860-584ea6752ec0
Content-Type: application/json

--- request body ---
{"handle":"qa-c589e5517f7c","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6648577-a0ce-4d94-a860-584ea6752ec0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_530cb872-51ce-4112-80ec-746d8b926a21"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-501cca9e-64d3-43e4-9f16-91408b37467a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-501cca9e-64d3-43e4-9f16-91408b37467a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-56c8ca2c4577","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-501cca9e-64d3-43e4-9f16-91408b37467a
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
Location: /v1/conversations/cnv_025acdd9-4a84-4661-8ae3-1ebf972fcbd9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_025acdd9-4a84-4661-8ae3-1ebf972fcbd9","subject":"Error contract","status":"open","region":"eu","participants":["qa-c589e5517f7c","qa-56c8ca2c4577"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.774015072Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-72586eb3-6218-4073-bc5a-400ab625a3c7

--- request headers ---
Accept: application/json
X-Fault-Key: cd5c8b37-24d6-4960-8e8a-0f2627703f79
X-Fault: unavailable-once
X-Correlation-Id: qa-72586eb3-6218-4073-bc5a-400ab625a3c7
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72586eb3-6218-4073-bc5a-400ab625a3c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-72586eb3-6218-4073-bc5a-400ab625a3c7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-47d96a75-64df-4468-ae4c-84a9abd136d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47d96a75-64df-4468-ae4c-84a9abd136d8
Content-Type: application/json

--- request body ---
{"handle":"qa-56c8ca2c4577","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-47d96a75-64df-4468-ae4c-84a9abd136d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c3d6aae-8b8d-4200-b07c-0ba2216c17e6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce3de96f-38b8-491f-8967-4e0300e39272

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce3de96f-38b8-491f-8967-4e0300e39272
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce3de96f-38b8-491f-8967-4e0300e39272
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
correlation: qa-926ee681-fd22-4bfc-863c-ed413a326a9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-926ee681-fd22-4bfc-863c-ed413a326a9b
Content-Type: application/json

--- request body ---
{"handle":"qa-56c8ca2c4577","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-926ee681-fd22-4bfc-863c-ed413a326a9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-926ee681-fd22-4bfc-863c-ed413a326a9b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e1f29f2-4c19-41a7-a485-7134608f17e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e1f29f2-4c19-41a7-a485-7134608f17e7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e1f29f2-4c19-41a7-a485-7134608f17e7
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
correlation: qa-bc1097c3-28a9-4546-8805-4e1c121f2491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc1097c3-28a9-4546-8805-4e1c121f2491
Content-Type: application/json

--- request body ---
{"handle":"qa-c589e5517f7c","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc1097c3-28a9-4546-8805-4e1c121f2491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc1097c3-28a9-4546-8805-4e1c121f2491"}
```
