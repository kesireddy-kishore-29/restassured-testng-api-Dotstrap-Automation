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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-9add243e-7887-41b0-ba5c-c11c16c43156` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-544a53ac-5855-4603-973a-09cf6f536588` |
| 3 | `POST /v1/accounts` | 201 | 17 | `qa-3cec5ca8-512e-472a-b708-abdd42a83594` |
| 4 | `POST /v1/auth/token` | 200 | 29 | `qa-91040e1e-79db-48a6-8648-daedae1285ac` |
| 5 | `POST /v1/conversations` | 201 | 9 | `qa-4e546f54-5182-4d3c-8015-5c1d9fd2e72a` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-f60bef68-7469-4dfe-97de-f5a19e6f9637` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 9 | `qa-ec17dc34-5065-481a-92a3-dcadc23351af` |
| 8 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-2b68e14b-acf3-40c5-a00d-0afcf72db32a` |
| 9 | `POST /v1/auth/token` | 401 | 21 | `qa-9ea6c82c-b0fc-4562-a6f3-171dace68b6f` |
| 10 | `POST /v1/auth/token` | 200 | 18 | `qa-ee70330b-8b19-42de-b1ab-ac5726e2572d` |
| 11 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-0c381eb7-e841-439d-9b0e-680b90935e18` |
| 12 | `POST /v1/auth/token` | 401 | 19 | `qa-050760d6-6c0d-4cb2-8e82-947e655c7347` |
| 13 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-8ce450ff-4fa3-480c-bae2-60c89878413f` |
| 14 | `POST /v1/auth/token` | 401 | 24 | `qa-24efed4d-053e-468f-8604-02c704b41b12` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9add243e-7887-41b0-ba5c-c11c16c43156

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9add243e-7887-41b0-ba5c-c11c16c43156
Content-Type: application/json

--- request body ---
{"handle":"qa-5e29765e6f18","displayName":"QA 5e29765e6f18","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9add243e-7887-41b0-ba5c-c11c16c43156
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Location: /v1/accounts/qa-5e29765e6f18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd47f005-e64f-4305-8c8c-769dd3b0ef5b","handle":"qa-5e29765e6f18","displayName":"QA 5e29765e6f18","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.016449572Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-544a53ac-5855-4603-973a-09cf6f536588

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-544a53ac-5855-4603-973a-09cf6f536588
Content-Type: application/json

--- request body ---
{"handle":"qa-7547ac594ba0","displayName":"QA 7547ac594ba0","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-544a53ac-5855-4603-973a-09cf6f536588
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Location: /v1/accounts/qa-7547ac594ba0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_777c0f90-399f-45c2-a977-2a331893fbf6","handle":"qa-7547ac594ba0","displayName":"QA 7547ac594ba0","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.073023342Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3cec5ca8-512e-472a-b708-abdd42a83594

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cec5ca8-512e-472a-b708-abdd42a83594
Content-Type: application/json

--- request body ---
{"handle":"qa-f06078bc418c","displayName":"QA f06078bc418c","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cec5ca8-512e-472a-b708-abdd42a83594
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-f06078bc418c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6800df3d-2224-4575-940a-fe4979bba1f1","handle":"qa-f06078bc418c","displayName":"QA f06078bc418c","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.106436185Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-91040e1e-79db-48a6-8648-daedae1285ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91040e1e-79db-48a6-8648-daedae1285ac
Content-Type: application/json

--- request body ---
{"handle":"qa-5e29765e6f18","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-91040e1e-79db-48a6-8648-daedae1285ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd47f005-e64f-4305-8c8c-769dd3b0ef5b"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4e546f54-5182-4d3c-8015-5c1d9fd2e72a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e546f54-5182-4d3c-8015-5c1d9fd2e72a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7547ac594ba0","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e546f54-5182-4d3c-8015-5c1d9fd2e72a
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
Location: /v1/conversations/cnv_fe50cbfc-adf6-423e-866e-9f2b05bb31e4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fe50cbfc-adf6-423e-866e-9f2b05bb31e4","subject":"Error contract","status":"open","region":"eu","participants":["qa-5e29765e6f18","qa-7547ac594ba0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:19.170559491Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f60bef68-7469-4dfe-97de-f5a19e6f9637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f60bef68-7469-4dfe-97de-f5a19e6f9637
Content-Type: application/json

--- request body ---
{"handle":"qa-f06078bc418c","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f60bef68-7469-4dfe-97de-f5a19e6f9637
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6800df3d-2224-4575-940a-fe4979bba1f1"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_fe50cbfc-adf6-423e-866e-9f2b05bb31e4/read
correlation: qa-ec17dc34-5065-481a-92a3-dcadc23351af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec17dc34-5065-481a-92a3-dcadc23351af
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec17dc34-5065-481a-92a3-dcadc23351af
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_fe50cbfc-adf6-423e-866e-9f2b05bb31e4/read","correlationId":"qa-ec17dc34-5065-481a-92a3-dcadc23351af"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b68e14b-acf3-40c5-a00d-0afcf72db32a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b68e14b-acf3-40c5-a00d-0afcf72db32a
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b68e14b-acf3-40c5-a00d-0afcf72db32a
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
correlation: qa-9ea6c82c-b0fc-4562-a6f3-171dace68b6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ea6c82c-b0fc-4562-a6f3-171dace68b6f
Content-Type: application/json

--- request body ---
{"handle":"qa-f06078bc418c","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ea6c82c-b0fc-4562-a6f3-171dace68b6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9ea6c82c-b0fc-4562-a6f3-171dace68b6f"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ee70330b-8b19-42de-b1ab-ac5726e2572d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee70330b-8b19-42de-b1ab-ac5726e2572d
Content-Type: application/json

--- request body ---
{"handle":"qa-7547ac594ba0","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee70330b-8b19-42de-b1ab-ac5726e2572d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_777c0f90-399f-45c2-a977-2a331893fbf6"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c381eb7-e841-439d-9b0e-680b90935e18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c381eb7-e841-439d-9b0e-680b90935e18
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c381eb7-e841-439d-9b0e-680b90935e18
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
correlation: qa-050760d6-6c0d-4cb2-8e82-947e655c7347

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-050760d6-6c0d-4cb2-8e82-947e655c7347
Content-Type: application/json

--- request body ---
{"handle":"qa-7547ac594ba0","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-050760d6-6c0d-4cb2-8e82-947e655c7347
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-050760d6-6c0d-4cb2-8e82-947e655c7347"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ce450ff-4fa3-480c-bae2-60c89878413f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ce450ff-4fa3-480c-bae2-60c89878413f
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ce450ff-4fa3-480c-bae2-60c89878413f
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
correlation: qa-24efed4d-053e-468f-8604-02c704b41b12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24efed4d-053e-468f-8604-02c704b41b12
Content-Type: application/json

--- request body ---
{"handle":"qa-5e29765e6f18","password":"****"}

--- response: 401 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24efed4d-053e-468f-8604-02c704b41b12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-24efed4d-053e-468f-8604-02c704b41b12"}
```
