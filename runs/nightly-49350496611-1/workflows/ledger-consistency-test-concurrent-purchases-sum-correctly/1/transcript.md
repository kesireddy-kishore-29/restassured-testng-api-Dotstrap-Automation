# Transcript: Ten concurrent purchases are all counted, exactly once

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#concurrentPurchasesSumCorrectly` |
| Features | FEAT-LEDGER-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 25 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-c8697bd5-76b6-4cc2-adf2-ce80cc460c7c` |
| 4 | `POST /v1/auth/token` | 200 | 9 | `qa-111e1e8f-4a98-4f78-9fb0-cade696f2773` |
| 9 | `POST /v1/auth/token` | 200 | 16 | `qa-1c4a4eac-cad5-4cce-8f26-e97d42933a9d` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-40fcb045-1159-45a2-bb9d-27666d0a29ef` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-37cf0ead-7910-4e03-885b-2542d5d37bc2` |
| 5 | `POST /v1/auth/token` | 200 | 35 | `qa-c0611ab0-c486-44c1-a879-fe284949d32f` |
| 7 | `POST /v1/auth/token` | 200 | 37 | `qa-007b7f9b-ffd9-4263-90b8-acf1b00e0e10` |
| 12 | `POST /v1/auth/token` | 200 | 23 | `qa-0783da78-6bc3-43c2-8ff0-0562e179cd5c` |
| 11 | `POST /v1/credits/purchases` | 201 | 36 | `qa-4c6cc888-410e-49db-b781-6ff1071eab52` |
| 13 | `POST /v1/credits/purchases` | 201 | 24 | `qa-18c467f5-eee6-4604-a7e7-dad94a124556` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-a7a62905-4963-4be0-aaf3-2d8444a4d044` |
| 14 | `POST /v1/credits/purchases` | 201 | 18 | `qa-08aca700-c338-4f76-93e4-b6fd0b1e8e48` |
| 10 | `POST /v1/auth/token` | 200 | 58 | `qa-6f4d4f59-2b14-439e-bc49-a22cb0ba7a4f` |
| 8 | `POST /v1/auth/token` | 200 | 63 | `qa-73f9b672-d12c-4b76-bda4-3939f5c57d7c` |
| 16 | `POST /v1/credits/purchases` | 201 | 24 | `qa-a2ad4a9a-1b49-4cbf-8865-ca15875dd7f6` |
| 18 | `POST /v1/credits/purchases` | 201 | 16 | `qa-ad6a051e-80b3-435e-b37b-38b24a821876` |
| 15 | `POST /v1/credits/purchases` | 201 | 24 | `qa-cfbb6c42-9297-4341-ba5b-b939004e0d7e` |
| 17 | `POST /v1/credits/purchases` | 201 | 30 | `qa-71a7339f-d7ad-486e-81fa-4fbb32d25d1f` |
| 19 | `POST /v1/credits/purchases` | 201 | 9 | `qa-86a5955e-e27f-4e69-8332-d8fd08ffbf27` |
| 20 | `POST /v1/credits/purchases` | 201 | 18 | `qa-3d7c1da5-8a2e-4b62-bc97-a0c1bc092f2e` |
| 21 | `POST /v1/credits/purchases` | 201 | 19 | `qa-45ac1083-8201-4017-9860-3a598b4219e4` |
| 22 | `POST /v1/auth/token` | 200 | 20 | `qa-06f21004-6f8b-48d6-ab79-1821fd0bc528` |
| 23 | `GET /v1/credits/ledger` | 200 | 24 | `qa-10ba51a4-c5b8-4283-b607-4a9a470383e5` |
| 24 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-7cec71d1-13c0-4bc6-b4ce-1c79a82b2ede` |
| 25 | `POST /v1/auth/token` | 401 | 6 | `qa-87980de6-9094-4d55-9117-9b73c192d706` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c8697bd5-76b6-4cc2-adf2-ce80cc460c7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8697bd5-76b6-4cc2-adf2-ce80cc460c7c
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","displayName":"QA 74ff3caecc12","password":"****","region":"us"}

--- response: 201 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8697bd5-76b6-4cc2-adf2-ce80cc460c7c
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
Location: /v1/accounts/qa-74ff3caecc12
X-Served-Region: us
Content-Length: 181

{"id":"acc_bfb20284-e00e-431c-9a35-8e7652238d51","handle":"qa-74ff3caecc12","displayName":"QA 74ff3caecc12","region":"us","role":"user","createdAt":"2026-12-14T17:40:27.815958347Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-111e1e8f-4a98-4f78-9fb0-cade696f2773

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-111e1e8f-4a98-4f78-9fb0-cade696f2773
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-111e1e8f-4a98-4f78-9fb0-cade696f2773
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-1c4a4eac-cad5-4cce-8f26-e97d42933a9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c4a4eac-cad5-4cce-8f26-e97d42933a9d
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c4a4eac-cad5-4cce-8f26-e97d42933a9d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-40fcb045-1159-45a2-bb9d-27666d0a29ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40fcb045-1159-45a2-bb9d-27666d0a29ef
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-40fcb045-1159-45a2-bb9d-27666d0a29ef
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-37cf0ead-7910-4e03-885b-2542d5d37bc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37cf0ead-7910-4e03-885b-2542d5d37bc2
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 38 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-37cf0ead-7910-4e03-885b-2542d5d37bc2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c0611ab0-c486-44c1-a879-fe284949d32f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0611ab0-c486-44c1-a879-fe284949d32f
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0611ab0-c486-44c1-a879-fe284949d32f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-007b7f9b-ffd9-4263-90b8-acf1b00e0e10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-007b7f9b-ffd9-4263-90b8-acf1b00e0e10
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 37 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-007b7f9b-ffd9-4263-90b8-acf1b00e0e10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-0783da78-6bc3-43c2-8ff0-0562e179cd5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0783da78-6bc3-43c2-8ff0-0562e179cd5c
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0783da78-6bc3-43c2-8ff0-0562e179cd5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4c6cc888-410e-49db-b781-6ff1071eab52

--- request headers ---
Accept: application/json
Idempotency-Key: qa-eae0ed8f2b0d41e6a60a338b93e13cde
X-Correlation-Id: qa-4c6cc888-410e-49db-b781-6ff1071eab52
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c6cc888-410e-49db-b781-6ff1071eab52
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
Location: /v1/credits/purchases/pur_197d9d16-94f9-490b-ab09-8b62c526a9ef
Content-Length: 144

{"id":"pur_197d9d16-94f9-490b-ab09-8b62c526a9ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:27.894785900Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-18c467f5-eee6-4604-a7e7-dad94a124556

--- request headers ---
Accept: application/json
Idempotency-Key: qa-536447e6db00444a83284df642717d25
X-Correlation-Id: qa-18c467f5-eee6-4604-a7e7-dad94a124556
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-18c467f5-eee6-4604-a7e7-dad94a124556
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
Location: /v1/credits/purchases/pur_c85df6f0-05d7-4c95-8c89-843841ea3dac
Content-Length: 144

{"id":"pur_c85df6f0-05d7-4c95-8c89-843841ea3dac","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-14T17:40:27.895016407Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a7a62905-4963-4be0-aaf3-2d8444a4d044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7a62905-4963-4be0-aaf3-2d8444a4d044
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 55 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7a62905-4963-4be0-aaf3-2d8444a4d044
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-08aca700-c338-4f76-93e4-b6fd0b1e8e48

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e2b556871d2b4500b9266d3192a4b1d7
X-Correlation-Id: qa-08aca700-c338-4f76-93e4-b6fd0b1e8e48
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-08aca700-c338-4f76-93e4-b6fd0b1e8e48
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
Location: /v1/credits/purchases/pur_3b7f84c3-552a-4675-bb5e-7825c5a4049c
Content-Length: 144

{"id":"pur_3b7f84c3-552a-4675-bb5e-7825c5a4049c","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-14T17:40:27.909013795Z"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6f4d4f59-2b14-439e-bc49-a22cb0ba7a4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f4d4f59-2b14-439e-bc49-a22cb0ba7a4f
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 58 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f4d4f59-2b14-439e-bc49-a22cb0ba7a4f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-73f9b672-d12c-4b76-bda4-3939f5c57d7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73f9b672-d12c-4b76-bda4-3939f5c57d7c
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 63 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-73f9b672-d12c-4b76-bda4-3939f5c57d7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a2ad4a9a-1b49-4cbf-8865-ca15875dd7f6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fbdd9e873f264d7aa57b30f59473a25c
X-Correlation-Id: qa-a2ad4a9a-1b49-4cbf-8865-ca15875dd7f6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2ad4a9a-1b49-4cbf-8865-ca15875dd7f6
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
Location: /v1/credits/purchases/pur_9dfb3c6d-c8be-4be1-8512-e6a40f0443ff
Content-Length: 144

{"id":"pur_9dfb3c6d-c8be-4be1-8512-e6a40f0443ff","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-14T17:40:27.910217478Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ad6a051e-80b3-435e-b37b-38b24a821876

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b03657f1c17942cdbbce5b505b2b74a3
X-Correlation-Id: qa-ad6a051e-80b3-435e-b37b-38b24a821876
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad6a051e-80b3-435e-b37b-38b24a821876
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
Location: /v1/credits/purchases/pur_e5e29a93-5367-4b06-af30-f7e4585cccf0
Content-Length: 144

{"id":"pur_e5e29a93-5367-4b06-af30-f7e4585cccf0","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-14T17:40:27.923175060Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cfbb6c42-9297-4341-ba5b-b939004e0d7e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-adcbfab9e2b34b1d8f040eb7530abae0
X-Correlation-Id: qa-cfbb6c42-9297-4341-ba5b-b939004e0d7e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfbb6c42-9297-4341-ba5b-b939004e0d7e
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
Location: /v1/credits/purchases/pur_7a4d06ff-d7a1-4bf3-86e3-c5fddb558738
Content-Length: 144

{"id":"pur_7a4d06ff-d7a1-4bf3-86e3-c5fddb558738","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-14T17:40:27.906780076Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-71a7339f-d7ad-486e-81fa-4fbb32d25d1f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2fb0dea73c4e49388cb07154af971cce
X-Correlation-Id: qa-71a7339f-d7ad-486e-81fa-4fbb32d25d1f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-71a7339f-d7ad-486e-81fa-4fbb32d25d1f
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
Location: /v1/credits/purchases/pur_6b64b719-e96d-41fa-a402-2c1ca66dcd71
Content-Length: 144

{"id":"pur_6b64b719-e96d-41fa-a402-2c1ca66dcd71","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-14T17:40:27.923091829Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-86a5955e-e27f-4e69-8332-d8fd08ffbf27

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab64a775e6984428a5e3ba9c663ed8fa
X-Correlation-Id: qa-86a5955e-e27f-4e69-8332-d8fd08ffbf27
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-86a5955e-e27f-4e69-8332-d8fd08ffbf27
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
Location: /v1/credits/purchases/pur_04f17f04-cf43-4667-bb6e-83e1a1230acd
Content-Length: 144

{"id":"pur_04f17f04-cf43-4667-bb6e-83e1a1230acd","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-14T17:40:27.927420213Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3d7c1da5-8a2e-4b62-bc97-a0c1bc092f2e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a9db778ff8164f7283e7ccae2d8b7787
X-Correlation-Id: qa-3d7c1da5-8a2e-4b62-bc97-a0c1bc092f2e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d7c1da5-8a2e-4b62-bc97-a0c1bc092f2e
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
Location: /v1/credits/purchases/pur_074ab47f-48a1-4f4d-8345-1d2b93bfdb70
Content-Length: 144

{"id":"pur_074ab47f-48a1-4f4d-8345-1d2b93bfdb70","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-14T17:40:27.943244101Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-45ac1083-8201-4017-9860-3a598b4219e4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b379abf19624ea09004975a17bb7261
X-Correlation-Id: qa-45ac1083-8201-4017-9860-3a598b4219e4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-45ac1083-8201-4017-9860-3a598b4219e4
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
Location: /v1/credits/purchases/pur_ac13f888-4898-4153-af63-ffff4bf825d3
Content-Length: 145

{"id":"pur_ac13f888-4898-4153-af63-ffff4bf825d3","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-14T17:40:27.961246109Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-06f21004-6f8b-48d6-ab79-1821fd0bc528

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06f21004-6f8b-48d6-ab79-1821fd0bc528
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-06f21004-6f8b-48d6-ab79-1821fd0bc528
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfb20284-e00e-431c-9a35-8e7652238d51"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-10ba51a4-c5b8-4283-b607-4a9a470383e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10ba51a4-c5b8-4283-b607-4a9a470383e5
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-10ba51a4-c5b8-4283-b607-4a9a470383e5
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
Content-Encoding: gzip
Content-Length: 764

{"items":[{"id":"led_162b82d1-f52b-4392-a7b0-5bb590656d1d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-14T17:40:27.815975813Z"},{"id":"led_c6777d89-c811-4d13-83bf-3d97839137cf","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_197d9d16-94f9-490b-ab09-8b62c526a9ef","createdAt":"2026-12-14T17:40:27.894785900Z"},{"id":"led_57c9bc4d-fc76-4018-8e5f-245aaa2c59ab","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_c85df6f0-05d7-4c95-8c89-843841ea3dac","createdAt":"2026-12-14T17:40:27.895016407Z"},{"id":"led_4b482d1f-510d-4737-9361-86bc6ea528b9","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_7a4d06ff-d7a1-4bf3-86e3-c5fddb558738","createdAt":"2026-12-14T17:40:27.906780076Z"},{"id":"led_4e56d315-73c7-4913-96bb-340efbe53383","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_3b7f84c3-552a-4675-bb5e-7825c5a4049c","createdAt":"2026-12-14T17:40:27.909013795Z"},{"id":"led_ab9ffbdc-ec91-41c5-b4b1-029d900bb180","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_9dfb3c6d-c8be-4be1-8512-e6a40f0443ff","createdAt":"2026-12-14T17:40:27.910217478Z"},{"id":"led_c75e1c01-6fe2-47ab-a27f-7a2014f57119","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_6b64b719-e96d-41fa-a402-2c1ca66dcd71","createdAt":"2026-12-14T17:40:27.923091829Z"},{"id":"led_8a3adc08-518b-46e8-a0e4-a13cf1210c04","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_e5e29a93-5367-4b06-af30-f7e4585cccf0","createdAt":"2026-12-14T17:40:27.923175060Z"},{"id":"led_5664d444-679d-46ce-8ea6-c50a65adfeaf","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_04f17f04-cf43-4667-bb6e-83e1a1230acd","createdAt":"2026-12-14T17:40:27.927420213Z"},{"id":"led_3adda938-68d4-4a80-8dee-ebeaf3c4ff9f","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_074ab47f-48a1-4f4d-8345-1d2b93bfdb70","createdAt":"2026-12-14T17:40:27.943244101Z"},{"id":"led_a72caffd-094a-4426-99a7-dec9b65a4227","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_ac13f888-4898-4153-af63-ffff4bf825d3","createdAt":"2026-12-14T17:40:27.961246109Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7cec71d1-13c0-4bc6-b4ce-1c79a82b2ede

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cec71d1-13c0-4bc6-b4ce-1c79a82b2ede
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7cec71d1-13c0-4bc6-b4ce-1c79a82b2ede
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
```

## 25. POST /v1/auth/token

```text
#25 POST http://localhost:7070/v1/auth/token
correlation: qa-87980de6-9094-4d55-9117-9b73c192d706

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87980de6-9094-4d55-9117-9b73c192d706
Content-Type: application/json

--- request body ---
{"handle":"qa-74ff3caecc12","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87980de6-9094-4d55-9117-9b73c192d706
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87980de6-9094-4d55-9117-9b73c192d706"}
```
