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
| 1 | `POST /v1/accounts` | 201 | 540 | `qa-fc27b2ec-046c-419b-a2b8-d5371647a541` |
| 2 | `POST /v1/accounts` | 201 | 72 | `qa-b9a2497e-c81c-4281-ba5d-4eabff9a48e5` |
| 3 | `POST /v1/auth/token` | 200 | 64 | `qa-99e2987b-549d-4efe-9c80-6a88629b477f` |
| 4 | `POST /v1/credits/purchases` | 201 | 19 | `qa-e9a9bd75-e460-456c-b645-21b61e9442d4` |
| 5 | `POST /v1/credits/purchases` | 201 | 16 | `qa-f93e2d64-1e2b-43e5-a13e-9598b5ce287a` |
| 6 | `POST /v1/conversations` | 201 | 12 | `qa-11d17615-865a-457a-8184-fb719024941c` |
| 7 | `GET /v1/credits/ledger` | 200 | 41 | `qa-f55e5465-e5b3-4e31-90c2-655b86facedc` |
| 8 | `GET /v1/credits/balance` | 200 | 23 | `qa-1bfd0bd5-ce92-452a-92ab-b8ac7c44fde0` |
| 9 | `POST /v1/auth/token` | 200 | 25 | `qa-8eba7d24-64d4-4510-a802-7ece7a6e35c1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-fc697d6f-3e68-498e-878b-bcf0ff6c3f5e` |
| 11 | `POST /v1/auth/token` | 401 | 19 | `qa-c58cebc7-1cfe-4deb-9a94-59bdf3d72b25` |
| 12 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-96c38bc8-82b1-47dc-81d1-472f9b6aa40d` |
| 13 | `POST /v1/auth/token` | 401 | 7 | `qa-494f9146-a976-40d1-a680-b6768fa3ca45` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fc27b2ec-046c-419b-a2b8-d5371647a541

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc27b2ec-046c-419b-a2b8-d5371647a541
Content-Type: application/json

--- request body ---
{"handle":"qa-93fcbd9bec78","displayName":"QA 93fcbd9bec78","password":"****","region":"eu"}

--- response: 201 in 540 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc27b2ec-046c-419b-a2b8-d5371647a541
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-93fcbd9bec78
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d449fa9-dc81-4ade-8c60-480f6c3cf992","handle":"qa-93fcbd9bec78","displayName":"QA 93fcbd9bec78","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.510790448Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b9a2497e-c81c-4281-ba5d-4eabff9a48e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9a2497e-c81c-4281-ba5d-4eabff9a48e5
Content-Type: application/json

--- request body ---
{"handle":"qa-8dd1d245cb07","displayName":"QA 8dd1d245cb07","password":"****","region":"eu"}

--- response: 201 in 72 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9a2497e-c81c-4281-ba5d-4eabff9a48e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-8dd1d245cb07
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d336f8d6-f219-45e1-814f-fde311fba7f8","handle":"qa-8dd1d245cb07","displayName":"QA 8dd1d245cb07","region":"eu","role":"user","createdAt":"2026-12-24T08:59:14.134778334Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-99e2987b-549d-4efe-9c80-6a88629b477f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99e2987b-549d-4efe-9c80-6a88629b477f
Content-Type: application/json

--- request body ---
{"handle":"qa-93fcbd9bec78","password":"****"}

--- response: 200 in 64 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-99e2987b-549d-4efe-9c80-6a88629b477f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d449fa9-dc81-4ade-8c60-480f6c3cf992"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e9a9bd75-e460-456c-b645-21b61e9442d4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4934930e87e04770962f242eaafc4e2a
X-Correlation-Id: qa-e9a9bd75-e460-456c-b645-21b61e9442d4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9a9bd75-e460-456c-b645-21b61e9442d4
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
Location: /v1/credits/purchases/pur_04f62558-1465-47b1-937b-b98b319fe6ad
Content-Length: 144

{"id":"pur_04f62558-1465-47b1-937b-b98b319fe6ad","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:14.311891295Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f93e2d64-1e2b-43e5-a13e-9598b5ce287a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5f2cd81551b84830830f1ed14a1bfdae
X-Correlation-Id: qa-f93e2d64-1e2b-43e5-a13e-9598b5ce287a
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f93e2d64-1e2b-43e5-a13e-9598b5ce287a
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
Location: /v1/credits/purchases/pur_32180a85-bc14-4fa3-9278-d3c3931941c5
Content-Length: 144

{"id":"pur_32180a85-bc14-4fa3-9278-d3c3931941c5","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-24T08:59:14.365527160Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-11d17615-865a-457a-8184-fb719024941c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11d17615-865a-457a-8184-fb719024941c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8dd1d245cb07","subject":"Paid message","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-11d17615-865a-457a-8184-fb719024941c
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
Location: /v1/conversations/cnv_32d38495-9cad-4ca9-b4df-04dfcacc3777
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_32d38495-9cad-4ca9-b4df-04dfcacc3777","subject":"Paid message","status":"open","region":"eu","participants":["qa-93fcbd9bec78","qa-8dd1d245cb07"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:14.394448254Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f55e5465-e5b3-4e31-90c2-655b86facedc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f55e5465-e5b3-4e31-90c2-655b86facedc
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f55e5465-e5b3-4e31-90c2-655b86facedc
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

{"items":[{"id":"led_fe53cad7-0fc4-4b16-a083-0283c9182c67","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-24T08:59:13.510812519Z"},{"id":"led_7522f828-1f5e-4adc-a37c-f6b085e5c878","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_04f62558-1465-47b1-937b-b98b319fe6ad","createdAt":"2026-12-24T08:59:14.311891295Z"},{"id":"led_2237ab73-7885-4724-9d07-9634ab608c23","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_32180a85-bc14-4fa3-9278-d3c3931941c5","createdAt":"2026-12-24T08:59:14.365527160Z"},{"id":"led_5cf54a19-534c-4b10-b9ee-85dcecd4dd3e","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_32d38495-9cad-4ca9-b4df-04dfcacc3777","createdAt":"2026-12-24T08:59:14.394370137Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-1bfd0bd5-ce92-452a-92ab-b8ac7c44fde0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bfd0bd5-ce92-452a-92ab-b8ac7c44fde0
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bfd0bd5-ce92-452a-92ab-b8ac7c44fde0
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

{"balance":64,"currency":"credits","accountId":"acc_6d449fa9-dc81-4ade-8c60-480f6c3cf992"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8eba7d24-64d4-4510-a802-7ece7a6e35c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8eba7d24-64d4-4510-a802-7ece7a6e35c1
Content-Type: application/json

--- request body ---
{"handle":"qa-8dd1d245cb07","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8eba7d24-64d4-4510-a802-7ece7a6e35c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d336f8d6-f219-45e1-814f-fde311fba7f8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fc697d6f-3e68-498e-878b-bcf0ff6c3f5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc697d6f-3e68-498e-878b-bcf0ff6c3f5e
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fc697d6f-3e68-498e-878b-bcf0ff6c3f5e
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
correlation: qa-c58cebc7-1cfe-4deb-9a94-59bdf3d72b25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c58cebc7-1cfe-4deb-9a94-59bdf3d72b25
Content-Type: application/json

--- request body ---
{"handle":"qa-8dd1d245cb07","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c58cebc7-1cfe-4deb-9a94-59bdf3d72b25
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c58cebc7-1cfe-4deb-9a94-59bdf3d72b25"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-96c38bc8-82b1-47dc-81d1-472f9b6aa40d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96c38bc8-82b1-47dc-81d1-472f9b6aa40d
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-96c38bc8-82b1-47dc-81d1-472f9b6aa40d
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
correlation: qa-494f9146-a976-40d1-a680-b6768fa3ca45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-494f9146-a976-40d1-a680-b6768fa3ca45
Content-Type: application/json

--- request body ---
{"handle":"qa-93fcbd9bec78","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-494f9146-a976-40d1-a680-b6768fa3ca45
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-494f9146-a976-40d1-a680-b6768fa3ca45"}
```
