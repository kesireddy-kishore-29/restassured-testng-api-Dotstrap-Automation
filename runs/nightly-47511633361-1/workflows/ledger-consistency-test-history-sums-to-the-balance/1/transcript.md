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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-655575fb-ed0b-4791-8567-97c2aec85985` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-06a83c69-a91e-44e4-889d-4cff6646be5b` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-25a51cfc-d5bb-488b-907b-51695c09b9a7` |
| 4 | `POST /v1/credits/purchases` | 201 | 48 | `qa-0500c04a-84e4-454d-a5bc-4bbc45003913` |
| 5 | `POST /v1/credits/purchases` | 201 | 11 | `qa-47543ac2-fc91-40e5-8e8d-ce10b6a78332` |
| 6 | `POST /v1/conversations` | 201 | 12 | `qa-8bfc2a1c-e1b6-41c3-a7a1-2119dfe8cdd3` |
| 7 | `GET /v1/credits/ledger` | 200 | 13 | `qa-bf94a2d8-68f7-4e81-9985-2e4cd942b8f9` |
| 8 | `GET /v1/credits/balance` | 200 | 12 | `qa-1f63a59b-d334-440c-a922-9ba1c8ad10ae` |
| 9 | `POST /v1/auth/token` | 200 | 17 | `qa-54f5cb2f-c226-4967-b6d4-7d2b7a3a9872` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-dba5be3e-df6f-47cb-89ff-d162022395fd` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-69c334d0-547c-487b-a169-5d334acebff5` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-11f2e3f5-c9d8-4544-931c-d2dbf41bb59e` |
| 13 | `POST /v1/auth/token` | 401 | 7 | `qa-cbeb21b4-6db7-4471-bc6c-e58c6a08a531` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-655575fb-ed0b-4791-8567-97c2aec85985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-655575fb-ed0b-4791-8567-97c2aec85985
Content-Type: application/json

--- request body ---
{"handle":"qa-0388d006456c","displayName":"QA 0388d006456c","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-655575fb-ed0b-4791-8567-97c2aec85985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-0388d006456c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a3968431-9281-4033-a842-326b356e72ce","handle":"qa-0388d006456c","displayName":"QA 0388d006456c","region":"eu","role":"user","createdAt":"2026-12-05T10:53:38.114143658Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-06a83c69-a91e-44e4-889d-4cff6646be5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06a83c69-a91e-44e4-889d-4cff6646be5b
Content-Type: application/json

--- request body ---
{"handle":"qa-8afad0e584b4","displayName":"QA 8afad0e584b4","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-06a83c69-a91e-44e4-889d-4cff6646be5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-8afad0e584b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_23fddcbc-4e14-42c6-bda4-a0af58e3df08","handle":"qa-8afad0e584b4","displayName":"QA 8afad0e584b4","region":"eu","role":"user","createdAt":"2026-12-05T10:53:38.140448953Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-25a51cfc-d5bb-488b-907b-51695c09b9a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25a51cfc-d5bb-488b-907b-51695c09b9a7
Content-Type: application/json

--- request body ---
{"handle":"qa-0388d006456c","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-25a51cfc-d5bb-488b-907b-51695c09b9a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a3968431-9281-4033-a842-326b356e72ce"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0500c04a-84e4-454d-a5bc-4bbc45003913

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e3114774765341d7a6f8d0f866f707de
X-Correlation-Id: qa-0500c04a-84e4-454d-a5bc-4bbc45003913
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 48 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-0500c04a-84e4-454d-a5bc-4bbc45003913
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
Location: /v1/credits/purchases/pur_89282bb1-3bfe-417c-b0d7-a3449b459b39
Content-Length: 144

{"id":"pur_89282bb1-3bfe-417c-b0d7-a3449b459b39","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:38.257237474Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-47543ac2-fc91-40e5-8e8d-ce10b6a78332

--- request headers ---
Accept: application/json
Idempotency-Key: qa-19ab5c08cadf441b91ea699f8ef1da36
X-Correlation-Id: qa-47543ac2-fc91-40e5-8e8d-ce10b6a78332
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-47543ac2-fc91-40e5-8e8d-ce10b6a78332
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
Location: /v1/credits/purchases/pur_c7549874-7193-4a11-9ce5-e7814ae1ca91
Content-Length: 144

{"id":"pur_c7549874-7193-4a11-9ce5-e7814ae1ca91","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-05T10:53:38.296705538Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-8bfc2a1c-e1b6-41c3-a7a1-2119dfe8cdd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bfc2a1c-e1b6-41c3-a7a1-2119dfe8cdd3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8afad0e584b4","subject":"Paid message","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bfc2a1c-e1b6-41c3-a7a1-2119dfe8cdd3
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
Location: /v1/conversations/cnv_4afc271b-74f5-43e6-8501-1081f4452648
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_4afc271b-74f5-43e6-8501-1081f4452648","subject":"Paid message","status":"open","region":"eu","participants":["qa-0388d006456c","qa-8afad0e584b4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:38.326208760Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-bf94a2d8-68f7-4e81-9985-2e4cd942b8f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf94a2d8-68f7-4e81-9985-2e4cd942b8f9
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf94a2d8-68f7-4e81-9985-2e4cd942b8f9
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

{"items":[{"id":"led_a271c2a6-dce4-4b52-b787-2461bb5dd926","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-05T10:53:38.114154995Z"},{"id":"led_9c6a69c8-8368-4e93-91f8-0d74157de7c6","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_89282bb1-3bfe-417c-b0d7-a3449b459b39","createdAt":"2026-12-05T10:53:38.257237474Z"},{"id":"led_273cf3d5-f1ec-4465-bdbe-447741508023","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_c7549874-7193-4a11-9ce5-e7814ae1ca91","createdAt":"2026-12-05T10:53:38.296705538Z"},{"id":"led_8df94560-673c-4ed9-acce-5b58ed60d360","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_4afc271b-74f5-43e6-8501-1081f4452648","createdAt":"2026-12-05T10:53:38.326197012Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-1f63a59b-d334-440c-a922-9ba1c8ad10ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f63a59b-d334-440c-a922-9ba1c8ad10ae
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f63a59b-d334-440c-a922-9ba1c8ad10ae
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

{"balance":64,"currency":"credits","accountId":"acc_a3968431-9281-4033-a842-326b356e72ce"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-54f5cb2f-c226-4967-b6d4-7d2b7a3a9872

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54f5cb2f-c226-4967-b6d4-7d2b7a3a9872
Content-Type: application/json

--- request body ---
{"handle":"qa-8afad0e584b4","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-54f5cb2f-c226-4967-b6d4-7d2b7a3a9872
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_23fddcbc-4e14-42c6-bda4-a0af58e3df08"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dba5be3e-df6f-47cb-89ff-d162022395fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dba5be3e-df6f-47cb-89ff-d162022395fd
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dba5be3e-df6f-47cb-89ff-d162022395fd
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
correlation: qa-69c334d0-547c-487b-a169-5d334acebff5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c334d0-547c-487b-a169-5d334acebff5
Content-Type: application/json

--- request body ---
{"handle":"qa-8afad0e584b4","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69c334d0-547c-487b-a169-5d334acebff5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69c334d0-547c-487b-a169-5d334acebff5"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11f2e3f5-c9d8-4544-931c-d2dbf41bb59e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11f2e3f5-c9d8-4544-931c-d2dbf41bb59e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11f2e3f5-c9d8-4544-931c-d2dbf41bb59e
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
correlation: qa-cbeb21b4-6db7-4471-bc6c-e58c6a08a531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbeb21b4-6db7-4471-bc6c-e58c6a08a531
Content-Type: application/json

--- request body ---
{"handle":"qa-0388d006456c","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cbeb21b4-6db7-4471-bc6c-e58c6a08a531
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cbeb21b4-6db7-4471-bc6c-e58c6a08a531"}
```
