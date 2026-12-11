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
| 1 | `POST /v1/accounts` | 201 | 61 | `qa-1becfe58-1990-489d-92eb-98ddfcae406a` |
| 2 | `POST /v1/accounts` | 201 | 67 | `qa-25545bff-dbaf-402c-a6e8-2421ffd175c1` |
| 3 | `POST /v1/accounts` | 201 | 58 | `qa-f997f4d2-cda9-480b-b87c-930759704ed8` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-15cca81f-2f50-4b75-9b35-e205d6c0b2d9` |
| 5 | `POST /v1/conversations` | 201 | 13 | `qa-b9916318-1c99-4718-a3d9-e7394532d1dd` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-4edf4d2f-2d09-496a-9917-751ed8041cd6` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 16 | `qa-74fd9426-ce34-4399-a4a4-240f45b34290` |
| 8 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-bf8c00d3-a58b-4b85-8955-e6defb069b09` |
| 9 | `POST /v1/auth/token` | 401 | 33 | `qa-a3c41805-81bc-40c5-87a5-6d941bbacb19` |
| 10 | `POST /v1/auth/token` | 200 | 63 | `qa-ac57d621-aaf4-41c6-a574-e422e740d90e` |
| 11 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-d1ca00dd-2827-40bf-a82e-0c51ee7e6af2` |
| 12 | `POST /v1/auth/token` | 401 | 27 | `qa-9e6c45e7-cb3a-41f1-8c29-8affea8c11f8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-bec440d9-a21e-4b44-b9cd-41af58c3c686` |
| 14 | `POST /v1/auth/token` | 401 | 35 | `qa-dfaa2f9f-c0c4-404b-94c1-e312fb5f807f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1becfe58-1990-489d-92eb-98ddfcae406a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1becfe58-1990-489d-92eb-98ddfcae406a
Content-Type: application/json

--- request body ---
{"handle":"qa-904228f8b54f","displayName":"QA 904228f8b54f","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1becfe58-1990-489d-92eb-98ddfcae406a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Location: /v1/accounts/qa-904228f8b54f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_49405112-5e4c-43eb-9fdd-f217aeeeb22c","handle":"qa-904228f8b54f","displayName":"QA 904228f8b54f","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.803869309Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-25545bff-dbaf-402c-a6e8-2421ffd175c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25545bff-dbaf-402c-a6e8-2421ffd175c1
Content-Type: application/json

--- request body ---
{"handle":"qa-b91042a87fd0","displayName":"QA b91042a87fd0","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-25545bff-dbaf-402c-a6e8-2421ffd175c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Location: /v1/accounts/qa-b91042a87fd0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_79f654dc-f0af-465a-9e03-0432868ebef8","handle":"qa-b91042a87fd0","displayName":"QA b91042a87fd0","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.903909554Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-f997f4d2-cda9-480b-b87c-930759704ed8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f997f4d2-cda9-480b-b87c-930759704ed8
Content-Type: application/json

--- request body ---
{"handle":"qa-7bec45427c49","displayName":"QA 7bec45427c49","password":"****","region":"eu"}

--- response: 201 in 58 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f997f4d2-cda9-480b-b87c-930759704ed8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Location: /v1/accounts/qa-7bec45427c49
X-Served-Region: eu
Content-Length: 181

{"id":"acc_371394d4-c111-49a1-ba69-c803cd87d2a2","handle":"qa-7bec45427c49","displayName":"QA 7bec45427c49","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.971313951Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-15cca81f-2f50-4b75-9b35-e205d6c0b2d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15cca81f-2f50-4b75-9b35-e205d6c0b2d9
Content-Type: application/json

--- request body ---
{"handle":"qa-904228f8b54f","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-15cca81f-2f50-4b75-9b35-e205d6c0b2d9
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_49405112-5e4c-43eb-9fdd-f217aeeeb22c"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b9916318-1c99-4718-a3d9-e7394532d1dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9916318-1c99-4718-a3d9-e7394532d1dd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b91042a87fd0","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9916318-1c99-4718-a3d9-e7394532d1dd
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
Location: /v1/conversations/cnv_d131b4c2-03be-430e-b5ea-c1fccbf2af9e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d131b4c2-03be-430e-b5ea-c1fccbf2af9e","subject":"Error contract","status":"open","region":"eu","participants":["qa-904228f8b54f","qa-b91042a87fd0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:18.036236137Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4edf4d2f-2d09-496a-9917-751ed8041cd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4edf4d2f-2d09-496a-9917-751ed8041cd6
Content-Type: application/json

--- request body ---
{"handle":"qa-7bec45427c49","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4edf4d2f-2d09-496a-9917-751ed8041cd6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_371394d4-c111-49a1-ba69-c803cd87d2a2"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d131b4c2-03be-430e-b5ea-c1fccbf2af9e/read
correlation: qa-74fd9426-ce34-4399-a4a4-240f45b34290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74fd9426-ce34-4399-a4a4-240f45b34290
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74fd9426-ce34-4399-a4a4-240f45b34290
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_d131b4c2-03be-430e-b5ea-c1fccbf2af9e/read","correlationId":"qa-74fd9426-ce34-4399-a4a4-240f45b34290"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf8c00d3-a58b-4b85-8955-e6defb069b09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf8c00d3-a58b-4b85-8955-e6defb069b09
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf8c00d3-a58b-4b85-8955-e6defb069b09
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
correlation: qa-a3c41805-81bc-40c5-87a5-6d941bbacb19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3c41805-81bc-40c5-87a5-6d941bbacb19
Content-Type: application/json

--- request body ---
{"handle":"qa-7bec45427c49","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3c41805-81bc-40c5-87a5-6d941bbacb19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3c41805-81bc-40c5-87a5-6d941bbacb19"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ac57d621-aaf4-41c6-a574-e422e740d90e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac57d621-aaf4-41c6-a574-e422e740d90e
Content-Type: application/json

--- request body ---
{"handle":"qa-b91042a87fd0","password":"****"}

--- response: 200 in 63 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac57d621-aaf4-41c6-a574-e422e740d90e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_79f654dc-f0af-465a-9e03-0432868ebef8"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1ca00dd-2827-40bf-a82e-0c51ee7e6af2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1ca00dd-2827-40bf-a82e-0c51ee7e6af2
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1ca00dd-2827-40bf-a82e-0c51ee7e6af2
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
correlation: qa-9e6c45e7-cb3a-41f1-8c29-8affea8c11f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e6c45e7-cb3a-41f1-8c29-8affea8c11f8
Content-Type: application/json

--- request body ---
{"handle":"qa-b91042a87fd0","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e6c45e7-cb3a-41f1-8c29-8affea8c11f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e6c45e7-cb3a-41f1-8c29-8affea8c11f8"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bec440d9-a21e-4b44-b9cd-41af58c3c686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bec440d9-a21e-4b44-b9cd-41af58c3c686
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bec440d9-a21e-4b44-b9cd-41af58c3c686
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
correlation: qa-dfaa2f9f-c0c4-404b-94c1-e312fb5f807f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfaa2f9f-c0c4-404b-94c1-e312fb5f807f
Content-Type: application/json

--- request body ---
{"handle":"qa-904228f8b54f","password":"****"}

--- response: 401 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfaa2f9f-c0c4-404b-94c1-e312fb5f807f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfaa2f9f-c0c4-404b-94c1-e312fb5f807f"}
```
