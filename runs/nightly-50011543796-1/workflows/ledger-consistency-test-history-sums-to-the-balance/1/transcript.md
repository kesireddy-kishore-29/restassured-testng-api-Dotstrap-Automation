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
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-adea06e2-1cba-4f1b-9579-c5ef3706ff83` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-913813ca-4c58-410c-96bc-792a4f04fa1b` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-637c595f-2169-4294-9a4f-8c5a9475d8f4` |
| 4 | `POST /v1/credits/purchases` | 201 | 22 | `qa-2615c02b-ce9d-4dd2-9b95-b273d50b51f7` |
| 5 | `POST /v1/credits/purchases` | 201 | 13 | `qa-63fa4741-5018-4548-a5e9-31726ac6553b` |
| 6 | `POST /v1/conversations` | 201 | 26 | `qa-17c2c710-bb81-4b29-a053-738ccfb59279` |
| 7 | `GET /v1/credits/ledger` | 200 | 18 | `qa-d51fe1c2-3745-4db6-bdfa-d1b12c4edc0a` |
| 8 | `GET /v1/credits/balance` | 200 | 13 | `qa-e75d3190-ba80-42eb-9b27-55b277c83b8c` |
| 9 | `POST /v1/auth/token` | 200 | 25 | `qa-a9108611-ad66-468e-a672-90689e5b39c8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-16289ff5-ef73-40a6-8a45-7ad44112e097` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-780eff43-19cf-4805-b4f8-583f77bb4342` |
| 12 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d7e7298e-6394-4916-833c-6a6e46583e9e` |
| 13 | `POST /v1/auth/token` | 401 | 10 | `qa-59aa6992-effd-4e19-a4f3-df092bf54ad6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-adea06e2-1cba-4f1b-9579-c5ef3706ff83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adea06e2-1cba-4f1b-9579-c5ef3706ff83
Content-Type: application/json

--- request body ---
{"handle":"qa-90ffd3d726cb","displayName":"QA 90ffd3d726cb","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-adea06e2-1cba-4f1b-9579-c5ef3706ff83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-90ffd3d726cb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2ed48bde-b0a8-4393-8915-7d7d9d1f7439","handle":"qa-90ffd3d726cb","displayName":"QA 90ffd3d726cb","region":"eu","role":"user","createdAt":"2026-12-17T08:35:50.388123265Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-913813ca-4c58-410c-96bc-792a4f04fa1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-913813ca-4c58-410c-96bc-792a4f04fa1b
Content-Type: application/json

--- request body ---
{"handle":"qa-0504d8d2ab86","displayName":"QA 0504d8d2ab86","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-913813ca-4c58-410c-96bc-792a4f04fa1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-0504d8d2ab86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c6534a9f-62af-4c36-8fc8-fb45adb4a0ef","handle":"qa-0504d8d2ab86","displayName":"QA 0504d8d2ab86","region":"eu","role":"user","createdAt":"2026-12-17T08:35:50.456802579Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-637c595f-2169-4294-9a4f-8c5a9475d8f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-637c595f-2169-4294-9a4f-8c5a9475d8f4
Content-Type: application/json

--- request body ---
{"handle":"qa-90ffd3d726cb","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-637c595f-2169-4294-9a4f-8c5a9475d8f4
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2ed48bde-b0a8-4393-8915-7d7d9d1f7439"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2615c02b-ce9d-4dd2-9b95-b273d50b51f7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5fba671420054139b61a48121170fb5a
X-Correlation-Id: qa-2615c02b-ce9d-4dd2-9b95-b273d50b51f7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2615c02b-ce9d-4dd2-9b95-b273d50b51f7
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
Location: /v1/credits/purchases/pur_60a010b2-b1cf-4d9c-aecb-ff477330ba44
Content-Length: 144

{"id":"pur_60a010b2-b1cf-4d9c-aecb-ff477330ba44","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:50.543471684Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-63fa4741-5018-4548-a5e9-31726ac6553b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-32c9a0c2c71246fb87eecb75b5dc034b
X-Correlation-Id: qa-63fa4741-5018-4548-a5e9-31726ac6553b
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-63fa4741-5018-4548-a5e9-31726ac6553b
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
Location: /v1/credits/purchases/pur_8a786f03-b6e7-43d9-aa04-e45eb6ee84a1
Content-Length: 144

{"id":"pur_8a786f03-b6e7-43d9-aa04-e45eb6ee84a1","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-17T08:35:50.587604540Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-17c2c710-bb81-4b29-a053-738ccfb59279

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c2c710-bb81-4b29-a053-738ccfb59279
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0504d8d2ab86","subject":"Paid message","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-17c2c710-bb81-4b29-a053-738ccfb59279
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
Location: /v1/conversations/cnv_f579d521-4a08-4422-bcc5-9f0b31b4b021
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_f579d521-4a08-4422-bcc5-9f0b31b4b021","subject":"Paid message","status":"open","region":"eu","participants":["qa-90ffd3d726cb","qa-0504d8d2ab86"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:50.629041414Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d51fe1c2-3745-4db6-bdfa-d1b12c4edc0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d51fe1c2-3745-4db6-bdfa-d1b12c4edc0a
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d51fe1c2-3745-4db6-bdfa-d1b12c4edc0a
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

{"items":[{"id":"led_1385b039-0a38-4acb-baee-99234a59438c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-17T08:35:50.388132883Z"},{"id":"led_808f9b72-04f7-41e7-9331-aff41bbb8a60","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_60a010b2-b1cf-4d9c-aecb-ff477330ba44","createdAt":"2026-12-17T08:35:50.543471684Z"},{"id":"led_ca0c4fe6-36dc-4e0a-bc6f-778741d626c4","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_8a786f03-b6e7-43d9-aa04-e45eb6ee84a1","createdAt":"2026-12-17T08:35:50.587604540Z"},{"id":"led_f835b07e-e2f8-4a62-ad48-4bed64709b78","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_f579d521-4a08-4422-bcc5-9f0b31b4b021","createdAt":"2026-12-17T08:35:50.629009655Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-e75d3190-ba80-42eb-9b27-55b277c83b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e75d3190-ba80-42eb-9b27-55b277c83b8c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e75d3190-ba80-42eb-9b27-55b277c83b8c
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

{"balance":64,"currency":"credits","accountId":"acc_2ed48bde-b0a8-4393-8915-7d7d9d1f7439"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a9108611-ad66-468e-a672-90689e5b39c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9108611-ad66-468e-a672-90689e5b39c8
Content-Type: application/json

--- request body ---
{"handle":"qa-0504d8d2ab86","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9108611-ad66-468e-a672-90689e5b39c8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c6534a9f-62af-4c36-8fc8-fb45adb4a0ef"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16289ff5-ef73-40a6-8a45-7ad44112e097

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16289ff5-ef73-40a6-8a45-7ad44112e097
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16289ff5-ef73-40a6-8a45-7ad44112e097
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
correlation: qa-780eff43-19cf-4805-b4f8-583f77bb4342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-780eff43-19cf-4805-b4f8-583f77bb4342
Content-Type: application/json

--- request body ---
{"handle":"qa-0504d8d2ab86","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-780eff43-19cf-4805-b4f8-583f77bb4342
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-780eff43-19cf-4805-b4f8-583f77bb4342"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7e7298e-6394-4916-833c-6a6e46583e9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7e7298e-6394-4916-833c-6a6e46583e9e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7e7298e-6394-4916-833c-6a6e46583e9e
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
correlation: qa-59aa6992-effd-4e19-a4f3-df092bf54ad6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59aa6992-effd-4e19-a4f3-df092bf54ad6
Content-Type: application/json

--- request body ---
{"handle":"qa-90ffd3d726cb","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59aa6992-effd-4e19-a4f3-df092bf54ad6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-59aa6992-effd-4e19-a4f3-df092bf54ad6"}
```
