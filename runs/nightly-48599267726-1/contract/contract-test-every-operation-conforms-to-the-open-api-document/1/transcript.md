# Transcript: Every operation in the OpenAPI document answers as documented (checked per response)

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#everyOperationConformsToTheOpenApiDocument` |
| Features | FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 23 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 449 | `qa-ab17449b-5e92-42a5-ae03-cdf783ad88be` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-4d6ab24f-88a0-4082-aa99-71304a034c97` |
| 3 | `GET /health` | 200 | 60 | `qa-ad4fd7db-8c2b-4f7b-b76f-4ee991de04e2` |
| 4 | `POST /v1/auth/token` | 200 | 32 | `qa-bb953213-29a3-4c81-a53d-ffd1d3cc5bc6` |
| 5 | `GET /v1/accounts/me` | 200 | 18 | `qa-e48be343-0804-423c-bcb8-7979396500ca` |
| 6 | `PATCH /v1/accounts/me` | 200 | 30 | `qa-2915f552-7a0e-4357-98a6-c4adcab3ba82` |
| 7 | `GET /v1/accounts/{handle}` | 200 | 11 | `qa-1872488e-dc16-47ab-9078-287f77f0ee64` |
| 8 | `POST /v1/conversations` | 201 | 13 | `qa-85dcb67b-32c7-473e-b11c-eb0b1926a4b4` |
| 9 | `GET /v1/conversations` | 200 | 9 | `qa-8c0b5ae4-001d-4bc3-98f9-39f919d7b211` |
| 10 | `POST /v1/auth/token` | 200 | 28 | `qa-dd15d954-1a7f-4a1f-9480-b3bf068e3d49` |
| 11 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-48c81e3d-de92-41fc-90aa-111302cde751` |
| 12 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-9b1363e9-d3b4-4f66-adfc-6aeb1fe97d64` |
| 13 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-97d6eb27-7706-4fd2-bb85-ccc89436a99b` |
| 14 | `POST /v1/conversations/{id}/read` | 200 | 9 | `qa-4e798d04-3857-42a2-91b5-d977fe1622cf` |
| 15 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-d830c16e-4369-4359-8597-a8abd918a428` |
| 16 | `GET /v1/credits/balance` | 200 | 7 | `qa-e1b5c917-eaad-45bc-a49d-79cb733e6ef0` |
| 17 | `GET /v1/credits/ledger` | 200 | 10 | `qa-25f5e921-fb79-4f0d-839f-84efd248ebee` |
| 18 | `POST /v1/credits/purchases` | 201 | 6 | `qa-c4b83fb1-6a66-486d-9494-967cf6e38b44` |
| 19 | `GET /v1/admin/stats` | 403 | 6 | `qa-8d5cba89-a02a-411c-979b-4833f834cebb` |
| 20 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-f1e7632a-b2a5-4e1d-9790-808cf7ae3b4d` |
| 21 | `POST /v1/auth/token` | 401 | 16 | `qa-b06ded45-4337-4f2d-8c34-079324b4ff77` |
| 22 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-046f98b4-23cb-4b2e-98b1-bd24435f2a4b` |
| 23 | `POST /v1/auth/token` | 401 | 11 | `qa-0ef34940-2731-48ed-aa11-c90bdd24e871` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ab17449b-5e92-42a5-ae03-cdf783ad88be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab17449b-5e92-42a5-ae03-cdf783ad88be
Content-Type: application/json

--- request body ---
{"handle":"qa-e1508832bfbf","displayName":"QA e1508832bfbf","password":"****","region":"eu"}

--- response: 201 in 449 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab17449b-5e92-42a5-ae03-cdf783ad88be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-e1508832bfbf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_415cb345-7819-4154-b7ca-bf68d90667b7","handle":"qa-e1508832bfbf","displayName":"QA e1508832bfbf","region":"eu","role":"user","createdAt":"2026-12-10T16:58:18.535878943Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4d6ab24f-88a0-4082-aa99-71304a034c97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d6ab24f-88a0-4082-aa99-71304a034c97
Content-Type: application/json

--- request body ---
{"handle":"qa-4d007d25ddad","displayName":"QA 4d007d25ddad","password":"****","region":"us"}

--- response: 201 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d6ab24f-88a0-4082-aa99-71304a034c97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-4d007d25ddad
X-Served-Region: us
Content-Length: 181

{"id":"acc_2c2fd205-e4a1-45d0-9917-9db428acaacb","handle":"qa-4d007d25ddad","displayName":"QA 4d007d25ddad","region":"us","role":"user","createdAt":"2026-12-10T16:58:18.949522346Z"}
```

## 3. GET /health

```text
#3 GET http://localhost:7070/health
correlation: qa-ad4fd7db-8c2b-4f7b-b76f-4ee991de04e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad4fd7db-8c2b-4f7b-b76f-4ee991de04e2
Content-Type: application/json

--- response: 200 in 60 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad4fd7db-8c2b-4f7b-b76f-4ee991de04e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Content-Length: 95

{"status":"UP","version":"1.0.0","region":"eu","regions":["in","eu","us"],"faultsEnabled":true}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bb953213-29a3-4c81-a53d-ffd1d3cc5bc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb953213-29a3-4c81-a53d-ffd1d3cc5bc6
Content-Type: application/json

--- request body ---
{"handle":"qa-e1508832bfbf","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb953213-29a3-4c81-a53d-ffd1d3cc5bc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_415cb345-7819-4154-b7ca-bf68d90667b7"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-e48be343-0804-423c-bcb8-7979396500ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e48be343-0804-423c-bcb8-7979396500ca
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e48be343-0804-423c-bcb8-7979396500ca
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
Content-Length: 181

{"id":"acc_415cb345-7819-4154-b7ca-bf68d90667b7","handle":"qa-e1508832bfbf","displayName":"QA e1508832bfbf","region":"eu","role":"user","createdAt":"2026-12-10T16:58:18.535878943Z"}
```

## 6. PATCH /v1/accounts/me

```text
#6 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2915f552-7a0e-4357-98a6-c4adcab3ba82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2915f552-7a0e-4357-98a6-c4adcab3ba82
Content-Type: application/json

--- request body ---
{"displayName":"Ava Contract"}

--- response: 200 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2915f552-7a0e-4357-98a6-c4adcab3ba82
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
Content-Length: 178

{"id":"acc_415cb345-7819-4154-b7ca-bf68d90667b7","handle":"qa-e1508832bfbf","displayName":"Ava Contract","region":"eu","role":"user","createdAt":"2026-12-10T16:58:18.535878943Z"}
```

## 7. GET /v1/accounts/{handle}

```text
#7 GET http://localhost:7070/v1/accounts/qa-4d007d25ddad
correlation: qa-1872488e-dc16-47ab-9078-287f77f0ee64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1872488e-dc16-47ab-9078-287f77f0ee64
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1872488e-dc16-47ab-9078-287f77f0ee64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 74

{"handle":"qa-4d007d25ddad","displayName":"QA 4d007d25ddad","region":"us"}
```

## 8. POST /v1/conversations

```text
#8 POST http://localhost:7070/v1/conversations
correlation: qa-85dcb67b-32c7-473e-b11c-eb0b1926a4b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85dcb67b-32c7-473e-b11c-eb0b1926a4b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4d007d25ddad","subject":"OpenAPI journey","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-85dcb67b-32c7-473e-b11c-eb0b1926a4b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85
X-Data-Region: us
Content-Length: 238

{"id":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e1508832bfbf","qa-4d007d25ddad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.225992364Z"}
```

## 9. GET /v1/conversations

```text
#9 GET http://localhost:7070/v1/conversations
correlation: qa-8c0b5ae4-001d-4bc3-98f9-39f919d7b211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c0b5ae4-001d-4bc3-98f9-39f919d7b211
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c0b5ae4-001d-4bc3-98f9-39f919d7b211
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 260

{"items":[{"id":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e1508832bfbf","qa-4d007d25ddad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.225992364Z"}],"total":1}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-dd15d954-1a7f-4a1f-9480-b3bf068e3d49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd15d954-1a7f-4a1f-9480-b3bf068e3d49
Content-Type: application/json

--- request body ---
{"handle":"qa-4d007d25ddad","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd15d954-1a7f-4a1f-9480-b3bf068e3d49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2c2fd205-e4a1-45d0-9917-9db428acaacb"}
```

## 11. GET /v1/conversations/{id}

```text
#11 GET http://localhost:7070/v1/conversations/cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85
correlation: qa-48c81e3d-de92-41fc-90aa-111302cde751

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48c81e3d-de92-41fc-90aa-111302cde751
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-48c81e3d-de92-41fc-90aa-111302cde751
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","subject":"OpenAPI journey","status":"open","region":"us","participants":["qa-e1508832bfbf","qa-4d007d25ddad"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-10T16:58:19.225992364Z"}
```

## 12. GET /v1/conversations/{id}/messages

```text
#12 GET http://localhost:7070/v1/conversations/cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85/messages
correlation: qa-9b1363e9-d3b4-4f66-adfc-6aeb1fe97d64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b1363e9-d3b4-4f66-adfc-6aeb1fe97d64
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b1363e9-d3b4-4f66-adfc-6aeb1fe97d64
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
X-Served-Region: us
Content-Length: 215

{"items":[{"id":"msg_b351f187-0cd5-4912-b28c-ae777e016991","conversationId":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","sender":"qa-e1508832bfbf","body":"Hi","createdAt":"2026-12-10T16:58:19.226022139Z"}],"total":1}
```

## 13. POST /v1/conversations/{id}/messages

```text
#13 POST http://localhost:7070/v1/conversations/cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85/messages
correlation: qa-97d6eb27-7706-4fd2-bb85-ccc89436a99b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97d6eb27-7706-4fd2-bb85-ccc89436a99b
Content-Type: application/json

--- request body ---
{"body":"Reply"}

--- response: 201 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-97d6eb27-7706-4fd2-bb85-ccc89436a99b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 196

{"id":"msg_a779ccdc-fbe0-412d-a43e-43e7495b031a","conversationId":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","sender":"qa-4d007d25ddad","body":"Reply","createdAt":"2026-12-10T16:58:19.352737878Z"}
```

## 14. POST /v1/conversations/{id}/read

```text
#14 POST http://localhost:7070/v1/conversations/cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85/read
correlation: qa-4e798d04-3857-42a2-91b5-d977fe1622cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e798d04-3857-42a2-91b5-d977fe1622cf
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e798d04-3857-42a2-91b5-d977fe1622cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 77

{"conversationId":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","unreadCount":0}
```

## 15. POST /v1/conversations/{id}/close

```text
#15 POST http://localhost:7070/v1/conversations/cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85/close
correlation: qa-d830c16e-4369-4359-8597-a8abd918a428

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d830c16e-4369-4359-8597-a8abd918a428
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d830c16e-4369-4359-8597-a8abd918a428
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","subject":"OpenAPI journey","status":"closed","region":"us","participants":["qa-e1508832bfbf","qa-4d007d25ddad"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.225992364Z","closedAt":"2026-12-10T16:58:19.392092220Z"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-e1b5c917-eaad-45bc-a49d-79cb733e6ef0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1b5c917-eaad-45bc-a49d-79cb733e6ef0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1b5c917-eaad-45bc-a49d-79cb733e6ef0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_415cb345-7819-4154-b7ca-bf68d90667b7"}
```

## 17. GET /v1/credits/ledger

```text
#17 GET http://localhost:7070/v1/credits/ledger
correlation: qa-25f5e921-fb79-4f0d-839f-84efd248ebee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25f5e921-fb79-4f0d-839f-84efd248ebee
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-25f5e921-fb79-4f0d-839f-84efd248ebee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 393

{"items":[{"id":"led_22815621-694c-4e52-9156-465bb591ea29","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-10T16:58:18.538366114Z"},{"id":"led_2a2c1c38-1939-4ea1-87d2-6983c5cb0957","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_4a585f7a-1d5d-4251-9a65-c3f81355aa85","createdAt":"2026-12-10T16:58:19.225961025Z"}],"total":2,"balance":4}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c4b83fb1-6a66-486d-9494-967cf6e38b44

--- request headers ---
Accept: application/json
Idempotency-Key: qa-491486b362b145969204c98d02998402
X-Correlation-Id: qa-c4b83fb1-6a66-486d-9494-967cf6e38b44
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4b83fb1-6a66-486d-9494-967cf6e38b44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_7b73fa1b-33f4-4502-a14f-2ff60f9da263
Content-Length: 144

{"id":"pur_7b73fa1b-33f4-4502-a14f-2ff60f9da263","packId":"pack-50","credits":50,"balanceAfter":54,"createdAt":"2026-12-10T16:58:19.433343533Z"}
```

## 19. GET /v1/admin/stats

```text
#19 GET http://localhost:7070/v1/admin/stats
correlation: qa-8d5cba89-a02a-411c-979b-4833f834cebb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d5cba89-a02a-411c-979b-4833f834cebb
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d5cba89-a02a-411c-979b-4833f834cebb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-8d5cba89-a02a-411c-979b-4833f834cebb"}
```

## 20. DELETE /v1/accounts/me

```text
#20 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1e7632a-b2a5-4e1d-9790-808cf7ae3b4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1e7632a-b2a5-4e1d-9790-808cf7ae3b4d
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f1e7632a-b2a5-4e1d-9790-808cf7ae3b4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: us
```

## 21. POST /v1/auth/token

```text
#21 POST http://localhost:7070/v1/auth/token
correlation: qa-b06ded45-4337-4f2d-8c34-079324b4ff77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b06ded45-4337-4f2d-8c34-079324b4ff77
Content-Type: application/json

--- request body ---
{"handle":"qa-4d007d25ddad","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b06ded45-4337-4f2d-8c34-079324b4ff77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b06ded45-4337-4f2d-8c34-079324b4ff77"}
```

## 22. DELETE /v1/accounts/me

```text
#22 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-046f98b4-23cb-4b2e-98b1-bd24435f2a4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-046f98b4-23cb-4b2e-98b1-bd24435f2a4b
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-046f98b4-23cb-4b2e-98b1-bd24435f2a4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 48
RateLimit-Reset: 10
X-Served-Region: eu
```

## 23. POST /v1/auth/token

```text
#23 POST http://localhost:7070/v1/auth/token
correlation: qa-0ef34940-2731-48ed-aa11-c90bdd24e871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ef34940-2731-48ed-aa11-c90bdd24e871
Content-Type: application/json

--- request body ---
{"handle":"qa-e1508832bfbf","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ef34940-2731-48ed-aa11-c90bdd24e871
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ef34940-2731-48ed-aa11-c90bdd24e871"}
```
