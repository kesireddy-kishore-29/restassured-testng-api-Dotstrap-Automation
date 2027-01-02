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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-c7bd266e-dad1-428f-809b-9ec9a3830407` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-1ddbece3-8c41-4291-8891-a27c0d974cd0` |
| 3 | `POST /v1/accounts` | 201 | 57 | `qa-f4e1c4e2-731e-4a12-8a98-f14c4fed23af` |
| 4 | `POST /v1/auth/token` | 200 | 38 | `qa-6c0b0e4d-589b-4efd-b053-3a2f10865937` |
| 5 | `POST /v1/conversations` | 201 | 29 | `qa-baff21e7-185e-452f-8fd8-a724fca7a82e` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-a8131e99-2e0c-4b3f-9174-f9bf993ac160` |
| 7 | `POST /v1/conversations/{id}/close` | 403 | 25 | `qa-1f4c8dee-67e4-46c0-8191-c56666a5eaa1` |
| 8 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-3a059a52-2bab-405e-92e5-7d16aef46626` |
| 9 | `POST /v1/auth/token` | 401 | 14 | `qa-75efe55c-184b-4de4-8957-4a8c4db0f245` |
| 10 | `POST /v1/auth/token` | 200 | 31 | `qa-3151cb9a-8d7e-4665-8d4d-fbab4bd3af22` |
| 11 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-549a37c1-5e50-46ff-93f5-d248b00e7c71` |
| 12 | `POST /v1/auth/token` | 401 | 25 | `qa-985f2ea3-8794-4711-b8b5-09b47671820e` |
| 13 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-2fa6ff08-e2a4-427b-bf1e-3f3859ac6742` |
| 14 | `POST /v1/auth/token` | 401 | 15 | `qa-7351d69b-75aa-465b-a58a-c6c846c39c09` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7bd266e-dad1-428f-809b-9ec9a3830407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7bd266e-dad1-428f-809b-9ec9a3830407
Content-Type: application/json

--- request body ---
{"handle":"qa-bc76e76a847d","displayName":"QA bc76e76a847d","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7bd266e-dad1-428f-809b-9ec9a3830407
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Location: /v1/accounts/qa-bc76e76a847d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_130a90e1-e369-482f-a984-4aba1d8e7b59","handle":"qa-bc76e76a847d","displayName":"QA bc76e76a847d","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.681407668Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1ddbece3-8c41-4291-8891-a27c0d974cd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ddbece3-8c41-4291-8891-a27c0d974cd0
Content-Type: application/json

--- request body ---
{"handle":"qa-87f9801aece9","displayName":"QA 87f9801aece9","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ddbece3-8c41-4291-8891-a27c0d974cd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Location: /v1/accounts/qa-87f9801aece9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f0f97c01-a6b1-4c61-af30-18cb946d4abc","handle":"qa-87f9801aece9","displayName":"QA 87f9801aece9","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.731719741Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f4e1c4e2-731e-4a12-8a98-f14c4fed23af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4e1c4e2-731e-4a12-8a98-f14c4fed23af
Content-Type: application/json

--- request body ---
{"handle":"qa-5d956bdf782a","displayName":"QA 5d956bdf782a","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4e1c4e2-731e-4a12-8a98-f14c4fed23af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Location: /v1/accounts/qa-5d956bdf782a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dce76b3f-e801-49b9-a49e-a6c0fe1fc741","handle":"qa-5d956bdf782a","displayName":"QA 5d956bdf782a","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.793954247Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-6c0b0e4d-589b-4efd-b053-3a2f10865937

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c0b0e4d-589b-4efd-b053-3a2f10865937
Content-Type: application/json

--- request body ---
{"handle":"qa-bc76e76a847d","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c0b0e4d-589b-4efd-b053-3a2f10865937
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_130a90e1-e369-482f-a984-4aba1d8e7b59"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-baff21e7-185e-452f-8fd8-a724fca7a82e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baff21e7-185e-452f-8fd8-a724fca7a82e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-87f9801aece9","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-baff21e7-185e-452f-8fd8-a724fca7a82e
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
Location: /v1/conversations/cnv_f4fed75c-588b-4456-a6c8-e544f37ad97f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f4fed75c-588b-4456-a6c8-e544f37ad97f","subject":"Error contract","status":"open","region":"eu","participants":["qa-bc76e76a847d","qa-87f9801aece9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.913517359Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a8131e99-2e0c-4b3f-9174-f9bf993ac160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8131e99-2e0c-4b3f-9174-f9bf993ac160
Content-Type: application/json

--- request body ---
{"handle":"qa-5d956bdf782a","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8131e99-2e0c-4b3f-9174-f9bf993ac160
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dce76b3f-e801-49b9-a49e-a6c0fe1fc741"}
```

## 7. POST /v1/conversations/{id}/close

```text
#7 POST http://localhost:7070/v1/conversations/cnv_f4fed75c-588b-4456-a6c8-e544f37ad97f/close
correlation: qa-1f4c8dee-67e4-46c0-8191-c56666a5eaa1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f4c8dee-67e4-46c0-8191-c56666a5eaa1
Content-Type: application/json

--- response: 403 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f4c8dee-67e4-46c0-8191-c56666a5eaa1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f4fed75c-588b-4456-a6c8-e544f37ad97f/close","correlationId":"qa-1f4c8dee-67e4-46c0-8191-c56666a5eaa1"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a059a52-2bab-405e-92e5-7d16aef46626

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a059a52-2bab-405e-92e5-7d16aef46626
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a059a52-2bab-405e-92e5-7d16aef46626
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
correlation: qa-75efe55c-184b-4de4-8957-4a8c4db0f245

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75efe55c-184b-4de4-8957-4a8c4db0f245
Content-Type: application/json

--- request body ---
{"handle":"qa-5d956bdf782a","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75efe55c-184b-4de4-8957-4a8c4db0f245
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75efe55c-184b-4de4-8957-4a8c4db0f245"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-3151cb9a-8d7e-4665-8d4d-fbab4bd3af22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3151cb9a-8d7e-4665-8d4d-fbab4bd3af22
Content-Type: application/json

--- request body ---
{"handle":"qa-87f9801aece9","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3151cb9a-8d7e-4665-8d4d-fbab4bd3af22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f0f97c01-a6b1-4c61-af30-18cb946d4abc"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-549a37c1-5e50-46ff-93f5-d248b00e7c71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-549a37c1-5e50-46ff-93f5-d248b00e7c71
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-549a37c1-5e50-46ff-93f5-d248b00e7c71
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
correlation: qa-985f2ea3-8794-4711-b8b5-09b47671820e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-985f2ea3-8794-4711-b8b5-09b47671820e
Content-Type: application/json

--- request body ---
{"handle":"qa-87f9801aece9","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-985f2ea3-8794-4711-b8b5-09b47671820e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-985f2ea3-8794-4711-b8b5-09b47671820e"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fa6ff08-e2a4-427b-bf1e-3f3859ac6742

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fa6ff08-e2a4-427b-bf1e-3f3859ac6742
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fa6ff08-e2a4-427b-bf1e-3f3859ac6742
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
correlation: qa-7351d69b-75aa-465b-a58a-c6c846c39c09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7351d69b-75aa-465b-a58a-c6c846c39c09
Content-Type: application/json

--- request body ---
{"handle":"qa-bc76e76a847d","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7351d69b-75aa-465b-a58a-c6c846c39c09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7351d69b-75aa-465b-a58a-c6c846c39c09"}
```
