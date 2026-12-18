# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 482 | `qa-f1d9d01f-e725-4912-aa36-a9b0df6229ed` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-d7cf4311-f247-4f54-b818-e4143c3ffa4b` |
| 3 | `POST /v1/accounts` | 201 | 27 | `qa-f7149b84-14ac-44c0-9525-b915cc830676` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-00843f51-2dd7-441e-8b70-ea720a3bff45` |
| 5 | `POST /v1/conversations` | 201 | 75 | `qa-9334dc66-5ae8-44e2-908b-cca2a012a3e2` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-2c08544f-3446-4da2-a17b-7c5b2954d552` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 16 | `qa-75fd425d-fb58-4053-a3b1-602bd06fb7d0` |
| 8 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-aa8f68f0-49fd-4009-8fe2-91932b4de4b5` |
| 9 | `POST /v1/auth/token` | 401 | 35 | `qa-06ac2540-aa90-40e0-8d96-232e463060c5` |
| 10 | `POST /v1/auth/token` | 200 | 21 | `qa-23002d85-205e-40fb-9e86-7a7435017131` |
| 11 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-c405aa71-934a-4074-933e-93eabe653298` |
| 12 | `POST /v1/auth/token` | 401 | 29 | `qa-b00dd5a5-219d-487b-b9fa-6ea61aac4171` |
| 13 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-24addc93-cbaf-4e02-b867-296ecdf19c0a` |
| 14 | `POST /v1/auth/token` | 401 | 33 | `qa-8971cc7d-7289-4060-a555-2dcd9becad6b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f1d9d01f-e725-4912-aa36-a9b0df6229ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1d9d01f-e725-4912-aa36-a9b0df6229ed
Content-Type: application/json

--- request body ---
{"handle":"qa-d7442499dec3","displayName":"QA d7442499dec3","password":"****","region":"eu"}

--- response: 201 in 482 ms ---
Date: Fri, 18 Dec 2026 08:28:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1d9d01f-e725-4912-aa36-a9b0df6229ed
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
Location: /v1/accounts/qa-d7442499dec3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81c77768-20b6-432b-add6-404ec4a97c7a","handle":"qa-d7442499dec3","displayName":"QA d7442499dec3","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.018433099Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d7cf4311-f247-4f54-b818-e4143c3ffa4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7cf4311-f247-4f54-b818-e4143c3ffa4b
Content-Type: application/json

--- request body ---
{"handle":"qa-6eb143f05ba7","displayName":"QA 6eb143f05ba7","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7cf4311-f247-4f54-b818-e4143c3ffa4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-6eb143f05ba7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f99f4f90-a1e1-41c7-ab1f-a88877ba7eaf","handle":"qa-6eb143f05ba7","displayName":"QA 6eb143f05ba7","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.378369474Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f7149b84-14ac-44c0-9525-b915cc830676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7149b84-14ac-44c0-9525-b915cc830676
Content-Type: application/json

--- request body ---
{"handle":"qa-1dd824b4f1a0","displayName":"QA 1dd824b4f1a0","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7149b84-14ac-44c0-9525-b915cc830676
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
Location: /v1/accounts/qa-1dd824b4f1a0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_298b5c4d-b34b-460f-b1e6-918c705ac3a2","handle":"qa-1dd824b4f1a0","displayName":"QA 1dd824b4f1a0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:17.422510432Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-00843f51-2dd7-441e-8b70-ea720a3bff45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00843f51-2dd7-441e-8b70-ea720a3bff45
Content-Type: application/json

--- request body ---
{"handle":"qa-d7442499dec3","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-00843f51-2dd7-441e-8b70-ea720a3bff45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81c77768-20b6-432b-add6-404ec4a97c7a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-9334dc66-5ae8-44e2-908b-cca2a012a3e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9334dc66-5ae8-44e2-908b-cca2a012a3e2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6eb143f05ba7","subject":"Error contract","message":"Hi"}

--- response: 201 in 75 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9334dc66-5ae8-44e2-908b-cca2a012a3e2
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
Location: /v1/conversations/cnv_c7efc26d-53d3-4bbd-be33-12e15bca98c9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c7efc26d-53d3-4bbd-be33-12e15bca98c9","subject":"Error contract","status":"open","region":"eu","participants":["qa-d7442499dec3","qa-6eb143f05ba7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:17.550452970Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2c08544f-3446-4da2-a17b-7c5b2954d552

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c08544f-3446-4da2-a17b-7c5b2954d552
Content-Type: application/json

--- request body ---
{"handle":"qa-1dd824b4f1a0","password":"****"}

--- response: 200 in 65 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c08544f-3446-4da2-a17b-7c5b2954d552
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_298b5c4d-b34b-460f-b1e6-918c705ac3a2"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_c7efc26d-53d3-4bbd-be33-12e15bca98c9/read
correlation: qa-75fd425d-fb58-4053-a3b1-602bd06fb7d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75fd425d-fb58-4053-a3b1-602bd06fb7d0
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75fd425d-fb58-4053-a3b1-602bd06fb7d0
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c7efc26d-53d3-4bbd-be33-12e15bca98c9/read","correlationId":"qa-75fd425d-fb58-4053-a3b1-602bd06fb7d0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa8f68f0-49fd-4009-8fe2-91932b4de4b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa8f68f0-49fd-4009-8fe2-91932b4de4b5
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa8f68f0-49fd-4009-8fe2-91932b4de4b5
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
correlation: qa-06ac2540-aa90-40e0-8d96-232e463060c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06ac2540-aa90-40e0-8d96-232e463060c5
Content-Type: application/json

--- request body ---
{"handle":"qa-1dd824b4f1a0","password":"****"}

--- response: 401 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06ac2540-aa90-40e0-8d96-232e463060c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06ac2540-aa90-40e0-8d96-232e463060c5"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-23002d85-205e-40fb-9e86-7a7435017131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23002d85-205e-40fb-9e86-7a7435017131
Content-Type: application/json

--- request body ---
{"handle":"qa-6eb143f05ba7","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-23002d85-205e-40fb-9e86-7a7435017131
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f99f4f90-a1e1-41c7-ab1f-a88877ba7eaf"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c405aa71-934a-4074-933e-93eabe653298

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c405aa71-934a-4074-933e-93eabe653298
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c405aa71-934a-4074-933e-93eabe653298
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-b00dd5a5-219d-487b-b9fa-6ea61aac4171

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b00dd5a5-219d-487b-b9fa-6ea61aac4171
Content-Type: application/json

--- request body ---
{"handle":"qa-6eb143f05ba7","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b00dd5a5-219d-487b-b9fa-6ea61aac4171
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b00dd5a5-219d-487b-b9fa-6ea61aac4171"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24addc93-cbaf-4e02-b867-296ecdf19c0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24addc93-cbaf-4e02-b867-296ecdf19c0a
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24addc93-cbaf-4e02-b867-296ecdf19c0a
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-8971cc7d-7289-4060-a555-2dcd9becad6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8971cc7d-7289-4060-a555-2dcd9becad6b
Content-Type: application/json

--- request body ---
{"handle":"qa-d7442499dec3","password":"****"}

--- response: 401 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8971cc7d-7289-4060-a555-2dcd9becad6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8971cc7d-7289-4060-a555-2dcd9becad6b"}
```
