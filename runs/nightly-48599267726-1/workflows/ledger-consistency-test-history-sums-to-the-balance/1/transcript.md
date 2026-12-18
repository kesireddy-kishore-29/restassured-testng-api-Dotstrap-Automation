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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-979ce46f-0ec5-4d79-a3c3-98518144067f` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-8d0bd1d1-a936-45b8-b1eb-e830ddf553e1` |
| 3 | `POST /v1/auth/token` | 200 | 68 | `qa-77099856-65c4-4e45-93fc-6d42e5d5fa66` |
| 4 | `POST /v1/credits/purchases` | 201 | 95 | `qa-e3f10a02-aca1-40e8-9a8d-f958a76a5aab` |
| 5 | `POST /v1/credits/purchases` | 201 | 18 | `qa-339ddf03-59c4-49bc-8f83-fbf0477f866e` |
| 6 | `POST /v1/conversations` | 201 | 18 | `qa-ec4d4adc-1179-4857-a1ae-71cdbbb8d6f4` |
| 7 | `GET /v1/credits/ledger` | 200 | 13 | `qa-7244ada3-3d7e-4aa5-94b2-d3307e266645` |
| 8 | `GET /v1/credits/balance` | 200 | 17 | `qa-53c7b868-1799-4373-aac8-0180edbcaaee` |
| 9 | `POST /v1/auth/token` | 200 | 12 | `qa-ab31ca26-f58e-4a1e-9527-3ed563a80739` |
| 10 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-1a1c0418-a4e1-4927-8bb9-330135cd8faa` |
| 11 | `POST /v1/auth/token` | 401 | 22 | `qa-f72d43a0-f7d6-4630-b920-b6d6c51128c9` |
| 12 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-78363c92-2104-49ab-95d6-72eef05f02c5` |
| 13 | `POST /v1/auth/token` | 401 | 12 | `qa-261d760b-8930-4e05-a8d2-234164bf77dd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-979ce46f-0ec5-4d79-a3c3-98518144067f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-979ce46f-0ec5-4d79-a3c3-98518144067f
Content-Type: application/json

--- request body ---
{"handle":"qa-788f1eb436c0","displayName":"QA 788f1eb436c0","password":"****","region":"eu"}

--- response: 201 in 484 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-979ce46f-0ec5-4d79-a3c3-98518144067f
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
Location: /v1/accounts/qa-788f1eb436c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46d59f4e-6659-4a27-98a6-bfe3b482d7e2","handle":"qa-788f1eb436c0","displayName":"QA 788f1eb436c0","region":"eu","role":"user","createdAt":"2026-12-10T16:58:16.555806627Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8d0bd1d1-a936-45b8-b1eb-e830ddf553e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d0bd1d1-a936-45b8-b1eb-e830ddf553e1
Content-Type: application/json

--- request body ---
{"handle":"qa-eb05f00eb14e","displayName":"QA eb05f00eb14e","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d0bd1d1-a936-45b8-b1eb-e830ddf553e1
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
Location: /v1/accounts/qa-eb05f00eb14e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_873ef58c-106e-4b70-aadf-b3e39f98114d","handle":"qa-eb05f00eb14e","displayName":"QA eb05f00eb14e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:16.930010249Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-77099856-65c4-4e45-93fc-6d42e5d5fa66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77099856-65c4-4e45-93fc-6d42e5d5fa66
Content-Type: application/json

--- request body ---
{"handle":"qa-788f1eb436c0","password":"****"}

--- response: 200 in 68 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-77099856-65c4-4e45-93fc-6d42e5d5fa66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46d59f4e-6659-4a27-98a6-bfe3b482d7e2"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e3f10a02-aca1-40e8-9a8d-f958a76a5aab

--- request headers ---
Accept: application/json
Idempotency-Key: qa-da02097f44ad4178a1a6031358e96442
X-Correlation-Id: qa-e3f10a02-aca1-40e8-9a8d-f958a76a5aab
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 95 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3f10a02-aca1-40e8-9a8d-f958a76a5aab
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
Location: /v1/credits/purchases/pur_965cf4fe-49f7-4251-9a0a-1d2c683fbe33
Content-Length: 144

{"id":"pur_965cf4fe-49f7-4251-9a0a-1d2c683fbe33","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:17.190779514Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-339ddf03-59c4-49bc-8f83-fbf0477f866e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8903aca69ca945a896d94f2fd2908042
X-Correlation-Id: qa-339ddf03-59c4-49bc-8f83-fbf0477f866e
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-339ddf03-59c4-49bc-8f83-fbf0477f866e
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
Location: /v1/credits/purchases/pur_7941a808-a111-464f-914e-f670ac49292c
Content-Length: 144

{"id":"pur_7941a808-a111-464f-914e-f670ac49292c","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-10T16:58:17.265395013Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-ec4d4adc-1179-4857-a1ae-71cdbbb8d6f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec4d4adc-1179-4857-a1ae-71cdbbb8d6f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-eb05f00eb14e","subject":"Paid message","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec4d4adc-1179-4857-a1ae-71cdbbb8d6f4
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
Location: /v1/conversations/cnv_b1fae9c7-c2df-4e3f-aaaf-dcd3942e65a9
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_b1fae9c7-c2df-4e3f-aaaf-dcd3942e65a9","subject":"Paid message","status":"open","region":"eu","participants":["qa-788f1eb436c0","qa-eb05f00eb14e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:17.321327054Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-7244ada3-3d7e-4aa5-94b2-d3307e266645

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7244ada3-3d7e-4aa5-94b2-d3307e266645
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7244ada3-3d7e-4aa5-94b2-d3307e266645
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

{"items":[{"id":"led_d8e25bff-a74a-405e-b05f-db741b0bf190","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-10T16:58:16.555820903Z"},{"id":"led_39761602-e8c4-4e84-8fdc-7ee7cd647481","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_965cf4fe-49f7-4251-9a0a-1d2c683fbe33","createdAt":"2026-12-10T16:58:17.190779514Z"},{"id":"led_a6d9f987-4219-44bd-92b7-680cc071c640","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_7941a808-a111-464f-914e-f670ac49292c","createdAt":"2026-12-10T16:58:17.265395013Z"},{"id":"led_706a76e6-adbc-44bd-8056-df1d52cc265b","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_b1fae9c7-c2df-4e3f-aaaf-dcd3942e65a9","createdAt":"2026-12-10T16:58:17.321306586Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-53c7b868-1799-4373-aac8-0180edbcaaee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53c7b868-1799-4373-aac8-0180edbcaaee
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-53c7b868-1799-4373-aac8-0180edbcaaee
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

{"balance":64,"currency":"credits","accountId":"acc_46d59f4e-6659-4a27-98a6-bfe3b482d7e2"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-ab31ca26-f58e-4a1e-9527-3ed563a80739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab31ca26-f58e-4a1e-9527-3ed563a80739
Content-Type: application/json

--- request body ---
{"handle":"qa-eb05f00eb14e","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab31ca26-f58e-4a1e-9527-3ed563a80739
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_873ef58c-106e-4b70-aadf-b3e39f98114d"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a1c0418-a4e1-4927-8bb9-330135cd8faa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a1c0418-a4e1-4927-8bb9-330135cd8faa
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a1c0418-a4e1-4927-8bb9-330135cd8faa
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
correlation: qa-f72d43a0-f7d6-4630-b920-b6d6c51128c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f72d43a0-f7d6-4630-b920-b6d6c51128c9
Content-Type: application/json

--- request body ---
{"handle":"qa-eb05f00eb14e","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f72d43a0-f7d6-4630-b920-b6d6c51128c9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f72d43a0-f7d6-4630-b920-b6d6c51128c9"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78363c92-2104-49ab-95d6-72eef05f02c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78363c92-2104-49ab-95d6-72eef05f02c5
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78363c92-2104-49ab-95d6-72eef05f02c5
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
correlation: qa-261d760b-8930-4e05-a8d2-234164bf77dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-261d760b-8930-4e05-a8d2-234164bf77dd
Content-Type: application/json

--- request body ---
{"handle":"qa-788f1eb436c0","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-261d760b-8930-4e05-a8d2-234164bf77dd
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-261d760b-8930-4e05-a8d2-234164bf77dd"}
```
