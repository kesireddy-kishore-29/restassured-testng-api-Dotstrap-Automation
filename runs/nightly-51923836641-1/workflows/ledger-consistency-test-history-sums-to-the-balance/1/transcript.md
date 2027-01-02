# Transcript: Grants, purchases and spends sum to the balance

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#historySumsToTheBalance` |
| Features | FEAT-LEDGER-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 476 | `qa-8a0550d7-6860-4112-871a-292005f8b05b` |
| 2 | `POST /v1/accounts` | 201 | 76 | `qa-ced69181-5552-454c-b149-016965d0a037` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-431d0332-a171-4c96-998f-bf2c21ac4c39` |
| 4 | `POST /v1/credits/purchases` | 201 | 91 | `qa-55936d7b-c7cb-4bdb-86af-c6868e257960` |
| 5 | `POST /v1/credits/purchases` | 201 | 34 | `qa-6cb5f911-e798-43b3-973f-fdd8fd64c7af` |
| 6 | `POST /v1/conversations` | 201 | 32 | `qa-847f99f8-0087-4e98-ae6e-4e5c1fb66f98` |
| 7 | `GET /v1/credits/ledger` | 200 | 24 | `qa-f084a386-18ff-47d6-b668-6469d57365a6` |
| 8 | `GET /v1/credits/balance` | 200 | 29 | `qa-cc5eea91-4933-4a9b-9154-bb34a1371e6f` |
| 9 | `POST /v1/auth/token` | 200 | 19 | `qa-7222011e-d7a8-4914-84b1-266e48ec8634` |
| 10 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-9cdd6940-dce9-41a9-b740-fbfdfc74390b` |
| 11 | `POST /v1/auth/token` | 401 | 18 | `qa-f39cc287-61c8-48cf-91e5-6e89bfc8b40e` |
| 12 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-7a051289-5529-4b75-a41d-c94937a1f63b` |
| 13 | `POST /v1/auth/token` | 401 | 9 | `qa-1faeaade-3f36-4ce2-bd47-3374d517b146` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8a0550d7-6860-4112-871a-292005f8b05b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a0550d7-6860-4112-871a-292005f8b05b
Content-Type: application/json

--- request body ---
{"handle":"qa-f033a652f634","displayName":"QA f033a652f634","password":"****","region":"eu"}

--- response: 201 in 476 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a0550d7-6860-4112-871a-292005f8b05b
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
Location: /v1/accounts/qa-f033a652f634
X-Served-Region: eu
Content-Length: 181

{"id":"acc_648bb6d0-c19c-4c52-911d-3a5634cc2ce5","handle":"qa-f033a652f634","displayName":"QA f033a652f634","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.889495248Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ced69181-5552-454c-b149-016965d0a037

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ced69181-5552-454c-b149-016965d0a037
Content-Type: application/json

--- request body ---
{"handle":"qa-e0178bf5ad57","displayName":"QA e0178bf5ad57","password":"****","region":"eu"}

--- response: 201 in 76 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-ced69181-5552-454c-b149-016965d0a037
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
Location: /v1/accounts/qa-e0178bf5ad57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c605474-305d-47a5-abb6-ae63e449ae9a","handle":"qa-e0178bf5ad57","displayName":"QA e0178bf5ad57","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.355477380Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-431d0332-a171-4c96-998f-bf2c21ac4c39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-431d0332-a171-4c96-998f-bf2c21ac4c39
Content-Type: application/json

--- request body ---
{"handle":"qa-f033a652f634","password":"****"}

--- response: 200 in 51 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-431d0332-a171-4c96-998f-bf2c21ac4c39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_648bb6d0-c19c-4c52-911d-3a5634cc2ce5"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-55936d7b-c7cb-4bdb-86af-c6868e257960

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e98f64a2b46c444c9e3220b311502434
X-Correlation-Id: qa-55936d7b-c7cb-4bdb-86af-c6868e257960
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 91 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-55936d7b-c7cb-4bdb-86af-c6868e257960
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
Location: /v1/credits/purchases/pur_403c1ac3-3018-4aa4-9faf-fa34fa8d0b45
Content-Length: 144

{"id":"pur_403c1ac3-3018-4aa4-9faf-fa34fa8d0b45","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:53.576295728Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6cb5f911-e798-43b3-973f-fdd8fd64c7af

--- request headers ---
Accept: application/json
Idempotency-Key: qa-162fb1fc89154538906ce24dca71504c
X-Correlation-Id: qa-6cb5f911-e798-43b3-973f-fdd8fd64c7af
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 34 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cb5f911-e798-43b3-973f-fdd8fd64c7af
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
Location: /v1/credits/purchases/pur_57c57bbf-3ff9-46b3-a899-4d275d299eac
Content-Length: 144

{"id":"pur_57c57bbf-3ff9-46b3-a899-4d275d299eac","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-26T08:47:53.664359356Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-847f99f8-0087-4e98-ae6e-4e5c1fb66f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-847f99f8-0087-4e98-ae6e-4e5c1fb66f98
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e0178bf5ad57","subject":"Paid message","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-847f99f8-0087-4e98-ae6e-4e5c1fb66f98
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
Location: /v1/conversations/cnv_8e73fc3a-1247-4f20-aa35-12211bd0bccb
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_8e73fc3a-1247-4f20-aa35-12211bd0bccb","subject":"Paid message","status":"open","region":"eu","participants":["qa-f033a652f634","qa-e0178bf5ad57"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.737707856Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f084a386-18ff-47d6-b668-6469d57365a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f084a386-18ff-47d6-b668-6469d57365a6
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f084a386-18ff-47d6-b668-6469d57365a6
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
Content-Length: 791

{"items":[{"id":"led_99aaf817-82de-4d67-8e62-4bafae6a1a9f","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-26T08:47:52.899849684Z"},{"id":"led_986f6cf5-7668-489a-a9d7-b5290cec0118","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_403c1ac3-3018-4aa4-9faf-fa34fa8d0b45","createdAt":"2026-12-26T08:47:53.576295728Z"},{"id":"led_a5922ae5-7c08-4460-bb8f-b3d2747ad2ed","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_57c57bbf-3ff9-46b3-a899-4d275d299eac","createdAt":"2026-12-26T08:47:53.664359356Z"},{"id":"led_d3503364-6b41-4d04-9ed7-d8d88d8b3413","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_8e73fc3a-1247-4f20-aa35-12211bd0bccb","createdAt":"2026-12-26T08:47:53.737691316Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-cc5eea91-4933-4a9b-9154-bb34a1371e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc5eea91-4933-4a9b-9154-bb34a1371e6f
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc5eea91-4933-4a9b-9154-bb34a1371e6f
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
Content-Length: 90

{"balance":64,"currency":"credits","accountId":"acc_648bb6d0-c19c-4c52-911d-3a5634cc2ce5"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-7222011e-d7a8-4914-84b1-266e48ec8634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7222011e-d7a8-4914-84b1-266e48ec8634
Content-Type: application/json

--- request body ---
{"handle":"qa-e0178bf5ad57","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7222011e-d7a8-4914-84b1-266e48ec8634
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c605474-305d-47a5-abb6-ae63e449ae9a"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9cdd6940-dce9-41a9-b740-fbfdfc74390b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cdd6940-dce9-41a9-b740-fbfdfc74390b
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9cdd6940-dce9-41a9-b740-fbfdfc74390b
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-f39cc287-61c8-48cf-91e5-6e89bfc8b40e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f39cc287-61c8-48cf-91e5-6e89bfc8b40e
Content-Type: application/json

--- request body ---
{"handle":"qa-e0178bf5ad57","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f39cc287-61c8-48cf-91e5-6e89bfc8b40e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f39cc287-61c8-48cf-91e5-6e89bfc8b40e"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7a051289-5529-4b75-a41d-c94937a1f63b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a051289-5529-4b75-a41d-c94937a1f63b
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7a051289-5529-4b75-a41d-c94937a1f63b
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-1faeaade-3f36-4ce2-bd47-3374d517b146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1faeaade-3f36-4ce2-bd47-3374d517b146
Content-Type: application/json

--- request body ---
{"handle":"qa-f033a652f634","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1faeaade-3f36-4ce2-bd47-3374d517b146
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1faeaade-3f36-4ce2-bd47-3374d517b146"}
```
