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
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-c840c51d-c38c-40d2-96e8-ca5eaf1b82ba` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-786bf854-9cb2-4994-8e59-b877a33c3e54` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-9e32ffbf-fbe4-4b70-bb94-816559005b49` |
| 4 | `POST /v1/credits/purchases` | 201 | 14 | `qa-367307ec-62ee-4c42-aa7d-e66319907812` |
| 5 | `POST /v1/credits/purchases` | 201 | 6 | `qa-eb7b0838-a514-426e-9b21-5430ad6e4e3f` |
| 6 | `POST /v1/conversations` | 201 | 13 | `qa-83a9ff7c-2d6f-4237-99f9-374befaa492e` |
| 7 | `GET /v1/credits/ledger` | 200 | 12 | `qa-5bd74a65-04e2-453b-bf71-cf5b627d3606` |
| 8 | `GET /v1/credits/balance` | 200 | 14 | `qa-4817f12c-4bd7-4e0e-af8c-a80e3108d9ad` |
| 9 | `POST /v1/auth/token` | 200 | 22 | `qa-d63083a7-c460-46fa-87fc-f0a79044391b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-8148c015-f314-4228-b1e1-37d8f2ae84e6` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-630ffa1a-7474-44a3-836e-3baf9ed5612e` |
| 12 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-b71329ce-33f5-48d0-91d3-bd51d8ef1574` |
| 13 | `POST /v1/auth/token` | 401 | 7 | `qa-6fdcccb8-4d31-46d1-ac20-b742a408a3bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c840c51d-c38c-40d2-96e8-ca5eaf1b82ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c840c51d-c38c-40d2-96e8-ca5eaf1b82ba
Content-Type: application/json

--- request body ---
{"handle":"qa-3a34bfc381fd","displayName":"QA 3a34bfc381fd","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c840c51d-c38c-40d2-96e8-ca5eaf1b82ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-3a34bfc381fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_630d94f3-3011-4bf7-8d20-62ac9f5d233a","handle":"qa-3a34bfc381fd","displayName":"QA 3a34bfc381fd","region":"eu","role":"user","createdAt":"2026-12-16T13:34:40.934481571Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-786bf854-9cb2-4994-8e59-b877a33c3e54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-786bf854-9cb2-4994-8e59-b877a33c3e54
Content-Type: application/json

--- request body ---
{"handle":"qa-d2012e024b7c","displayName":"QA d2012e024b7c","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-786bf854-9cb2-4994-8e59-b877a33c3e54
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
Location: /v1/accounts/qa-d2012e024b7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c95f68c-868b-4eba-92ef-892fbb27ce6c","handle":"qa-d2012e024b7c","displayName":"QA d2012e024b7c","region":"eu","role":"user","createdAt":"2026-12-16T13:34:40.998312962Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9e32ffbf-fbe4-4b70-bb94-816559005b49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e32ffbf-fbe4-4b70-bb94-816559005b49
Content-Type: application/json

--- request body ---
{"handle":"qa-3a34bfc381fd","password":"****"}

--- response: 200 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e32ffbf-fbe4-4b70-bb94-816559005b49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_630d94f3-3011-4bf7-8d20-62ac9f5d233a"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-367307ec-62ee-4c42-aa7d-e66319907812

--- request headers ---
Accept: application/json
Idempotency-Key: qa-514af50b72294ebba11572f10c955a3c
X-Correlation-Id: qa-367307ec-62ee-4c42-aa7d-e66319907812
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-367307ec-62ee-4c42-aa7d-e66319907812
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
Location: /v1/credits/purchases/pur_ed87e2f1-74c7-48be-acf8-675b0d45eb07
Content-Length: 144

{"id":"pur_ed87e2f1-74c7-48be-acf8-675b0d45eb07","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:41.067677944Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-eb7b0838-a514-426e-9b21-5430ad6e4e3f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-176ebf23a9024b05b1a834db100acc77
X-Correlation-Id: qa-eb7b0838-a514-426e-9b21-5430ad6e4e3f
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb7b0838-a514-426e-9b21-5430ad6e4e3f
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
Location: /v1/credits/purchases/pur_d77077db-10a3-4b5d-b283-38216549640a
Content-Length: 144

{"id":"pur_d77077db-10a3-4b5d-b283-38216549640a","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-16T13:34:41.087940222Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-83a9ff7c-2d6f-4237-99f9-374befaa492e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83a9ff7c-2d6f-4237-99f9-374befaa492e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d2012e024b7c","subject":"Paid message","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-83a9ff7c-2d6f-4237-99f9-374befaa492e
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
Location: /v1/conversations/cnv_2f26ac9a-3906-4d4d-900f-9bac80929488
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_2f26ac9a-3906-4d4d-900f-9bac80929488","subject":"Paid message","status":"open","region":"eu","participants":["qa-3a34bfc381fd","qa-d2012e024b7c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-16T13:34:41.114574804Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-5bd74a65-04e2-453b-bf71-cf5b627d3606

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bd74a65-04e2-453b-bf71-cf5b627d3606
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bd74a65-04e2-453b-bf71-cf5b627d3606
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

{"items":[{"id":"led_ee86a7c6-b369-49cd-b06d-89472ed3483a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-16T13:34:40.934491630Z"},{"id":"led_8a56ee19-f140-4ddf-b51b-e2c9f9ff043a","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_ed87e2f1-74c7-48be-acf8-675b0d45eb07","createdAt":"2026-12-16T13:34:41.067677944Z"},{"id":"led_223e22a4-0526-452e-9136-f25da7166230","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_d77077db-10a3-4b5d-b283-38216549640a","createdAt":"2026-12-16T13:34:41.087940222Z"},{"id":"led_9b64d14e-d077-4215-a3da-ac1c677b07a6","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_2f26ac9a-3906-4d4d-900f-9bac80929488","createdAt":"2026-12-16T13:34:41.114559876Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-4817f12c-4bd7-4e0e-af8c-a80e3108d9ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4817f12c-4bd7-4e0e-af8c-a80e3108d9ad
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4817f12c-4bd7-4e0e-af8c-a80e3108d9ad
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

{"balance":64,"currency":"credits","accountId":"acc_630d94f3-3011-4bf7-8d20-62ac9f5d233a"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-d63083a7-c460-46fa-87fc-f0a79044391b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d63083a7-c460-46fa-87fc-f0a79044391b
Content-Type: application/json

--- request body ---
{"handle":"qa-d2012e024b7c","password":"****"}

--- response: 200 in 22 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d63083a7-c460-46fa-87fc-f0a79044391b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c95f68c-868b-4eba-92ef-892fbb27ce6c"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8148c015-f314-4228-b1e1-37d8f2ae84e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8148c015-f314-4228-b1e1-37d8f2ae84e6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8148c015-f314-4228-b1e1-37d8f2ae84e6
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
correlation: qa-630ffa1a-7474-44a3-836e-3baf9ed5612e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-630ffa1a-7474-44a3-836e-3baf9ed5612e
Content-Type: application/json

--- request body ---
{"handle":"qa-d2012e024b7c","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-630ffa1a-7474-44a3-836e-3baf9ed5612e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-630ffa1a-7474-44a3-836e-3baf9ed5612e"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b71329ce-33f5-48d0-91d3-bd51d8ef1574

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b71329ce-33f5-48d0-91d3-bd51d8ef1574
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b71329ce-33f5-48d0-91d3-bd51d8ef1574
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
correlation: qa-6fdcccb8-4d31-46d1-ac20-b742a408a3bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fdcccb8-4d31-46d1-ac20-b742a408a3bb
Content-Type: application/json

--- request body ---
{"handle":"qa-3a34bfc381fd","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6fdcccb8-4d31-46d1-ac20-b742a408a3bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6fdcccb8-4d31-46d1-ac20-b742a408a3bb"}
```
