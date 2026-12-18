# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[4]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-2b1ef3d5-8cac-4722-a996-e0d4380b601f` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-8fe15c88-3acc-45f9-85c7-aeed658a68c9` |
| 3 | `POST /v1/accounts` | 201 | 29 | `qa-10154f95-9c08-4846-9cca-0bd2410fe7b1` |
| 4 | `POST /v1/auth/token` | 200 | 24 | `qa-9b3dcb0f-68d9-416f-bf45-1c72dbb148b2` |
| 5 | `POST /v1/conversations` | 201 | 8 | `qa-ccbcb1fb-beb2-42d4-8980-c486a247b949` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-ac2a9652-a634-4ea7-b151-8b4a239f222f` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 14 | `qa-2acac70e-a93c-4596-8e3b-df3f5c78082d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-f8361ee4-fbbd-41cc-8b78-07361eeff7b3` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-c3cf426f-f0c8-4589-a00f-a3a1442bb3bf` |
| 10 | `POST /v1/auth/token` | 200 | 44 | `qa-2f1c915b-0fcd-4962-bb61-7ac532dc55b2` |
| 11 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-87439a61-dd73-42db-9a25-2516388c1ab5` |
| 12 | `POST /v1/auth/token` | 401 | 17 | `qa-62e643eb-2735-41d3-aba3-abd42a045756` |
| 13 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-1ce836b3-74e5-48ba-978b-f0d65674854e` |
| 14 | `POST /v1/auth/token` | 401 | 11 | `qa-a5662e59-f97c-4bcb-b660-d950801b972f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2b1ef3d5-8cac-4722-a996-e0d4380b601f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b1ef3d5-8cac-4722-a996-e0d4380b601f
Content-Type: application/json

--- request body ---
{"handle":"qa-513bc9a860c9","displayName":"QA 513bc9a860c9","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b1ef3d5-8cac-4722-a996-e0d4380b601f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Location: /v1/accounts/qa-513bc9a860c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ef0ffa95-ea64-44ec-8bb3-958fe6c6385f","handle":"qa-513bc9a860c9","displayName":"QA 513bc9a860c9","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.957879822Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8fe15c88-3acc-45f9-85c7-aeed658a68c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fe15c88-3acc-45f9-85c7-aeed658a68c9
Content-Type: application/json

--- request body ---
{"handle":"qa-f7bc176f079f","displayName":"QA f7bc176f079f","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fe15c88-3acc-45f9-85c7-aeed658a68c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Location: /v1/accounts/qa-f7bc176f079f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f76d2aa8-8ca7-4888-bf17-87c9489a7acc","handle":"qa-f7bc176f079f","displayName":"QA f7bc176f079f","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.000355732Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-10154f95-9c08-4846-9cca-0bd2410fe7b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10154f95-9c08-4846-9cca-0bd2410fe7b1
Content-Type: application/json

--- request body ---
{"handle":"qa-9c5e70b98400","displayName":"QA 9c5e70b98400","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-10154f95-9c08-4846-9cca-0bd2410fe7b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Location: /v1/accounts/qa-9c5e70b98400
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c0fbac7a-b081-4ed6-84d8-4e4c9981cb7c","handle":"qa-9c5e70b98400","displayName":"QA 9c5e70b98400","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.039112636Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9b3dcb0f-68d9-416f-bf45-1c72dbb148b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b3dcb0f-68d9-416f-bf45-1c72dbb148b2
Content-Type: application/json

--- request body ---
{"handle":"qa-513bc9a860c9","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b3dcb0f-68d9-416f-bf45-1c72dbb148b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ef0ffa95-ea64-44ec-8bb3-958fe6c6385f"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-ccbcb1fb-beb2-42d4-8980-c486a247b949

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccbcb1fb-beb2-42d4-8980-c486a247b949
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f7bc176f079f","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccbcb1fb-beb2-42d4-8980-c486a247b949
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
Location: /v1/conversations/cnv_d75d5c07-4bc3-47bf-bd18-26689aff68ed
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d75d5c07-4bc3-47bf-bd18-26689aff68ed","subject":"Error contract","status":"open","region":"eu","participants":["qa-513bc9a860c9","qa-f7bc176f079f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.092066689Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ac2a9652-a634-4ea7-b151-8b4a239f222f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac2a9652-a634-4ea7-b151-8b4a239f222f
Content-Type: application/json

--- request body ---
{"handle":"qa-9c5e70b98400","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac2a9652-a634-4ea7-b151-8b4a239f222f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c0fbac7a-b081-4ed6-84d8-4e4c9981cb7c"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d75d5c07-4bc3-47bf-bd18-26689aff68ed/close
correlation: qa-2acac70e-a93c-4596-8e3b-df3f5c78082d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2acac70e-a93c-4596-8e3b-df3f5c78082d
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2acac70e-a93c-4596-8e3b-df3f5c78082d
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
Content-Length: 291

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d75d5c07-4bc3-47bf-bd18-26689aff68ed/close","correlationId":"qa-2acac70e-a93c-4596-8e3b-df3f5c78082d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8361ee4-fbbd-41cc-8b78-07361eeff7b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8361ee4-fbbd-41cc-8b78-07361eeff7b3
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8361ee4-fbbd-41cc-8b78-07361eeff7b3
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
correlation: qa-c3cf426f-f0c8-4589-a00f-a3a1442bb3bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3cf426f-f0c8-4589-a00f-a3a1442bb3bf
Content-Type: application/json

--- request body ---
{"handle":"qa-9c5e70b98400","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3cf426f-f0c8-4589-a00f-a3a1442bb3bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c3cf426f-f0c8-4589-a00f-a3a1442bb3bf"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-2f1c915b-0fcd-4962-bb61-7ac532dc55b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f1c915b-0fcd-4962-bb61-7ac532dc55b2
Content-Type: application/json

--- request body ---
{"handle":"qa-f7bc176f079f","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f1c915b-0fcd-4962-bb61-7ac532dc55b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f76d2aa8-8ca7-4888-bf17-87c9489a7acc"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87439a61-dd73-42db-9a25-2516388c1ab5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87439a61-dd73-42db-9a25-2516388c1ab5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87439a61-dd73-42db-9a25-2516388c1ab5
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
correlation: qa-62e643eb-2735-41d3-aba3-abd42a045756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62e643eb-2735-41d3-aba3-abd42a045756
Content-Type: application/json

--- request body ---
{"handle":"qa-f7bc176f079f","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-62e643eb-2735-41d3-aba3-abd42a045756
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-62e643eb-2735-41d3-aba3-abd42a045756"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ce836b3-74e5-48ba-978b-f0d65674854e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ce836b3-74e5-48ba-978b-f0d65674854e
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ce836b3-74e5-48ba-978b-f0d65674854e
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-a5662e59-f97c-4bcb-b660-d950801b972f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5662e59-f97c-4bcb-b660-d950801b972f
Content-Type: application/json

--- request body ---
{"handle":"qa-513bc9a860c9","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5662e59-f97c-4bcb-b660-d950801b972f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a5662e59-f97c-4bcb-b660-d950801b972f"}
```
