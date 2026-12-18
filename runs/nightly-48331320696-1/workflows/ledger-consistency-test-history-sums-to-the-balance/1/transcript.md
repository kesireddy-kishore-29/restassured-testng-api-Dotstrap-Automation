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
| 1 | `POST /v1/accounts` | 201 | 410 | `qa-0f75e930-c10d-4b53-a12f-0a045cd66a83` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-81ae3ff1-8c30-4d09-8521-bc03d99b4e27` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-0bbf0078-360c-4f70-8dc3-4d797653d8b4` |
| 4 | `POST /v1/credits/purchases` | 201 | 53 | `qa-fc3b7a90-3fac-442b-9ad5-3ead0fa1e30d` |
| 5 | `POST /v1/credits/purchases` | 201 | 12 | `qa-64aec9e5-17dc-447e-af2f-24f2e5750dfc` |
| 6 | `POST /v1/conversations` | 201 | 14 | `qa-cd92ef7e-5e70-4244-bce6-f3479b9c1aa8` |
| 7 | `GET /v1/credits/ledger` | 200 | 24 | `qa-2eeb580f-f8cd-4208-9bba-78760560a220` |
| 8 | `GET /v1/credits/balance` | 200 | 21 | `qa-e760ecc9-6e05-434d-8926-0b754d005161` |
| 9 | `POST /v1/auth/token` | 200 | 10 | `qa-8ec555c3-3759-4f1d-81c6-1f1863393f5d` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-1284dc3c-ac66-4a9f-aa7d-379195e96582` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-997e1536-c63c-4137-abde-0dc1fb07691c` |
| 12 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-fd8ccf9a-dd44-4e11-8237-4af53b031f14` |
| 13 | `POST /v1/auth/token` | 401 | 11 | `qa-b7839ab5-c967-4131-917b-d792b6ebf656` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0f75e930-c10d-4b53-a12f-0a045cd66a83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f75e930-c10d-4b53-a12f-0a045cd66a83
Content-Type: application/json

--- request body ---
{"handle":"qa-0fa623dad7bc","displayName":"QA 0fa623dad7bc","password":"****","region":"eu"}

--- response: 201 in 410 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f75e930-c10d-4b53-a12f-0a045cd66a83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-0fa623dad7bc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_680ae609-b261-42cb-acf4-317470135cfb","handle":"qa-0fa623dad7bc","displayName":"QA 0fa623dad7bc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:24.356511513Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-81ae3ff1-8c30-4d09-8521-bc03d99b4e27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81ae3ff1-8c30-4d09-8521-bc03d99b4e27
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b4fb65826e","displayName":"QA d7b4fb65826e","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-81ae3ff1-8c30-4d09-8521-bc03d99b4e27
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
Location: /v1/accounts/qa-d7b4fb65826e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3143f977-ee7d-41d4-983e-588788a265ee","handle":"qa-d7b4fb65826e","displayName":"QA d7b4fb65826e","region":"eu","role":"user","createdAt":"2026-12-09T15:03:24.700694879Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0bbf0078-360c-4f70-8dc3-4d797653d8b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bbf0078-360c-4f70-8dc3-4d797653d8b4
Content-Type: application/json

--- request body ---
{"handle":"qa-0fa623dad7bc","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bbf0078-360c-4f70-8dc3-4d797653d8b4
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_680ae609-b261-42cb-acf4-317470135cfb"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fc3b7a90-3fac-442b-9ad5-3ead0fa1e30d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c78c1e26fba14fdb8cd8c5b5438f77c1
X-Correlation-Id: qa-fc3b7a90-3fac-442b-9ad5-3ead0fa1e30d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc3b7a90-3fac-442b-9ad5-3ead0fa1e30d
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
Location: /v1/credits/purchases/pur_53665b4b-f201-406c-9e07-330588064c63
Content-Length: 144

{"id":"pur_53665b4b-f201-406c-9e07-330588064c63","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-09T15:03:24.845709365Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-64aec9e5-17dc-447e-af2f-24f2e5750dfc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-195947e11db7426d90776c3995fd0e2f
X-Correlation-Id: qa-64aec9e5-17dc-447e-af2f-24f2e5750dfc
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-64aec9e5-17dc-447e-af2f-24f2e5750dfc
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
Location: /v1/credits/purchases/pur_beadd954-6f38-4cfa-aa86-3f7973622945
Content-Length: 144

{"id":"pur_beadd954-6f38-4cfa-aa86-3f7973622945","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-09T15:03:24.891078020Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-cd92ef7e-5e70-4244-bce6-f3479b9c1aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd92ef7e-5e70-4244-bce6-f3479b9c1aa8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d7b4fb65826e","subject":"Paid message","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd92ef7e-5e70-4244-bce6-f3479b9c1aa8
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
Location: /v1/conversations/cnv_259a6dc2-a6c8-4fe6-9dbe-aebebece5aa9
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_259a6dc2-a6c8-4fe6-9dbe-aebebece5aa9","subject":"Paid message","status":"open","region":"eu","participants":["qa-0fa623dad7bc","qa-d7b4fb65826e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:24.913764993Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-2eeb580f-f8cd-4208-9bba-78760560a220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eeb580f-f8cd-4208-9bba-78760560a220
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2eeb580f-f8cd-4208-9bba-78760560a220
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

{"items":[{"id":"led_e32e77c1-c06f-4fd7-acf0-b76e3531dbfc","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-09T15:03:24.356537960Z"},{"id":"led_c81128ae-8173-4aea-93b8-23596a13d1af","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_53665b4b-f201-406c-9e07-330588064c63","createdAt":"2026-12-09T15:03:24.845709365Z"},{"id":"led_88790079-3d34-47a4-bbc2-9659ca2864cd","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_beadd954-6f38-4cfa-aa86-3f7973622945","createdAt":"2026-12-09T15:03:24.891078020Z"},{"id":"led_5451365b-8b2a-49ce-a707-33c8bd915fbb","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_259a6dc2-a6c8-4fe6-9dbe-aebebece5aa9","createdAt":"2026-12-09T15:03:24.913729843Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-e760ecc9-6e05-434d-8926-0b754d005161

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e760ecc9-6e05-434d-8926-0b754d005161
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e760ecc9-6e05-434d-8926-0b754d005161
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

{"balance":64,"currency":"credits","accountId":"acc_680ae609-b261-42cb-acf4-317470135cfb"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8ec555c3-3759-4f1d-81c6-1f1863393f5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ec555c3-3759-4f1d-81c6-1f1863393f5d
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b4fb65826e","password":"****"}

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ec555c3-3759-4f1d-81c6-1f1863393f5d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3143f977-ee7d-41d4-983e-588788a265ee"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1284dc3c-ac66-4a9f-aa7d-379195e96582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1284dc3c-ac66-4a9f-aa7d-379195e96582
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1284dc3c-ac66-4a9f-aa7d-379195e96582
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
correlation: qa-997e1536-c63c-4137-abde-0dc1fb07691c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-997e1536-c63c-4137-abde-0dc1fb07691c
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b4fb65826e","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-997e1536-c63c-4137-abde-0dc1fb07691c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-997e1536-c63c-4137-abde-0dc1fb07691c"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd8ccf9a-dd44-4e11-8237-4af53b031f14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd8ccf9a-dd44-4e11-8237-4af53b031f14
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd8ccf9a-dd44-4e11-8237-4af53b031f14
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
correlation: qa-b7839ab5-c967-4131-917b-d792b6ebf656

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7839ab5-c967-4131-917b-d792b6ebf656
Content-Type: application/json

--- request body ---
{"handle":"qa-0fa623dad7bc","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7839ab5-c967-4131-917b-d792b6ebf656
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b7839ab5-c967-4131-917b-d792b6ebf656"}
```
