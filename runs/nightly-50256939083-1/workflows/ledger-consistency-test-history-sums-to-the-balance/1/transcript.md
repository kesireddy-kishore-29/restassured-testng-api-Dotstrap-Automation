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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-8c15487a-874d-4be3-93f4-27ea844e2291` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-7ccaa91f-1c84-4883-b160-f36d1f72beab` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-2fb29935-6c96-48d5-9b9e-34f730b6f9fa` |
| 4 | `POST /v1/credits/purchases` | 201 | 9 | `qa-d50701be-ac8f-43da-8a49-65c17fd6f4ae` |
| 5 | `POST /v1/credits/purchases` | 201 | 7 | `qa-7e08e57d-b7ec-4df1-a7c6-82607e655a93` |
| 6 | `POST /v1/conversations` | 201 | 7 | `qa-91526e4e-06bf-4494-bbdb-02fe02f2a648` |
| 7 | `GET /v1/credits/ledger` | 200 | 6 | `qa-79d7ba20-db9a-451c-8fbd-fbdceea2099d` |
| 8 | `GET /v1/credits/balance` | 200 | 19 | `qa-8c4a6bc6-ea1f-4dc3-a261-56a7038667e7` |
| 9 | `POST /v1/auth/token` | 200 | 16 | `qa-82cb7877-1ccc-4ae1-be31-c0bb8a2e7ad9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1b9a6c4c-4a9e-4c49-8c17-a3b629fa5b4e` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-74409cdd-81fd-46fa-8aa1-d89039fb0871` |
| 12 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-e1a28d8c-9df0-4d60-955d-4431482580f5` |
| 13 | `POST /v1/auth/token` | 401 | 9 | `qa-9d324907-d592-45a9-9c45-053e03903b40` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8c15487a-874d-4be3-93f4-27ea844e2291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c15487a-874d-4be3-93f4-27ea844e2291
Content-Type: application/json

--- request body ---
{"handle":"qa-972ca6a44d50","displayName":"QA 972ca6a44d50","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c15487a-874d-4be3-93f4-27ea844e2291
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-972ca6a44d50
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35affcd4-d732-4cea-9b1d-73a2d1d3c908","handle":"qa-972ca6a44d50","displayName":"QA 972ca6a44d50","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.506780980Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7ccaa91f-1c84-4883-b160-f36d1f72beab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ccaa91f-1c84-4883-b160-f36d1f72beab
Content-Type: application/json

--- request body ---
{"handle":"qa-a57459d5579d","displayName":"QA a57459d5579d","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ccaa91f-1c84-4883-b160-f36d1f72beab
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
Location: /v1/accounts/qa-a57459d5579d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e4c1fd69-96ad-40f5-8c00-909a21aeb36d","handle":"qa-a57459d5579d","displayName":"QA a57459d5579d","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.533338481Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2fb29935-6c96-48d5-9b9e-34f730b6f9fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fb29935-6c96-48d5-9b9e-34f730b6f9fa
Content-Type: application/json

--- request body ---
{"handle":"qa-972ca6a44d50","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fb29935-6c96-48d5-9b9e-34f730b6f9fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35affcd4-d732-4cea-9b1d-73a2d1d3c908"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d50701be-ac8f-43da-8a49-65c17fd6f4ae

--- request headers ---
Accept: application/json
Idempotency-Key: qa-336b031fd0144cb4a0e3c64748752154
X-Correlation-Id: qa-d50701be-ac8f-43da-8a49-65c17fd6f4ae
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d50701be-ac8f-43da-8a49-65c17fd6f4ae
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
Location: /v1/credits/purchases/pur_c0311fc9-a9d7-4f0c-8a96-6ede9eeb2f94
Content-Length: 144

{"id":"pur_c0311fc9-a9d7-4f0c-8a96-6ede9eeb2f94","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:08.569988246Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7e08e57d-b7ec-4df1-a7c6-82607e655a93

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8832c5f56052461298222318befd6288
X-Correlation-Id: qa-7e08e57d-b7ec-4df1-a7c6-82607e655a93
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e08e57d-b7ec-4df1-a7c6-82607e655a93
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
Location: /v1/credits/purchases/pur_bfc34478-827e-42a7-b814-4541d6521417
Content-Length: 144

{"id":"pur_bfc34478-827e-42a7-b814-4541d6521417","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-18T08:28:08.585745814Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-91526e4e-06bf-4494-bbdb-02fe02f2a648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91526e4e-06bf-4494-bbdb-02fe02f2a648
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a57459d5579d","subject":"Paid message","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-91526e4e-06bf-4494-bbdb-02fe02f2a648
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
Location: /v1/conversations/cnv_078fc758-210e-4792-88f0-b97d1a0882aa
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_078fc758-210e-4792-88f0-b97d1a0882aa","subject":"Paid message","status":"open","region":"eu","participants":["qa-972ca6a44d50","qa-a57459d5579d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:08.601470532Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-79d7ba20-db9a-451c-8fbd-fbdceea2099d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79d7ba20-db9a-451c-8fbd-fbdceea2099d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-79d7ba20-db9a-451c-8fbd-fbdceea2099d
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

{"items":[{"id":"led_78afc2f3-a84f-49b5-8cb5-4768eddca53b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-18T08:28:08.506796352Z"},{"id":"led_12153378-eaf1-4fb1-96b7-9315ca1aa16b","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_c0311fc9-a9d7-4f0c-8a96-6ede9eeb2f94","createdAt":"2026-12-18T08:28:08.569988246Z"},{"id":"led_370ff5d8-0750-4bf9-8cd4-15840faf7820","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_bfc34478-827e-42a7-b814-4541d6521417","createdAt":"2026-12-18T08:28:08.585745814Z"},{"id":"led_72a98fea-fa0b-4e43-b08a-3088d506640b","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_078fc758-210e-4792-88f0-b97d1a0882aa","createdAt":"2026-12-18T08:28:08.601450684Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-8c4a6bc6-ea1f-4dc3-a261-56a7038667e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c4a6bc6-ea1f-4dc3-a261-56a7038667e7
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c4a6bc6-ea1f-4dc3-a261-56a7038667e7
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

{"balance":64,"currency":"credits","accountId":"acc_35affcd4-d732-4cea-9b1d-73a2d1d3c908"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-82cb7877-1ccc-4ae1-be31-c0bb8a2e7ad9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82cb7877-1ccc-4ae1-be31-c0bb8a2e7ad9
Content-Type: application/json

--- request body ---
{"handle":"qa-a57459d5579d","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-82cb7877-1ccc-4ae1-be31-c0bb8a2e7ad9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e4c1fd69-96ad-40f5-8c00-909a21aeb36d"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1b9a6c4c-4a9e-4c49-8c17-a3b629fa5b4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b9a6c4c-4a9e-4c49-8c17-a3b629fa5b4e
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1b9a6c4c-4a9e-4c49-8c17-a3b629fa5b4e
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
correlation: qa-74409cdd-81fd-46fa-8aa1-d89039fb0871

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74409cdd-81fd-46fa-8aa1-d89039fb0871
Content-Type: application/json

--- request body ---
{"handle":"qa-a57459d5579d","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74409cdd-81fd-46fa-8aa1-d89039fb0871
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74409cdd-81fd-46fa-8aa1-d89039fb0871"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1a28d8c-9df0-4d60-955d-4431482580f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1a28d8c-9df0-4d60-955d-4431482580f5
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1a28d8c-9df0-4d60-955d-4431482580f5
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
correlation: qa-9d324907-d592-45a9-9c45-053e03903b40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d324907-d592-45a9-9c45-053e03903b40
Content-Type: application/json

--- request body ---
{"handle":"qa-972ca6a44d50","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d324907-d592-45a9-9c45-053e03903b40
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d324907-d592-45a9-9c45-053e03903b40"}
```
