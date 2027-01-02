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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-76c2c406-a6c4-45df-ae5b-42741d4e0ef6` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-033af39a-a59a-4b1c-a061-0e8543ce30d5` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-c427d02b-7197-47ea-9233-09d82515345f` |
| 4 | `POST /v1/credits/purchases` | 201 | 22 | `qa-cbe7a49e-564c-4c4f-ba1e-4a0e549e975c` |
| 5 | `POST /v1/credits/purchases` | 201 | 13 | `qa-d233247e-3313-4f6a-9ca9-ba1dc38ec650` |
| 6 | `POST /v1/conversations` | 201 | 22 | `qa-e5b315d1-d9f7-4bb3-b588-5c5119522481` |
| 7 | `GET /v1/credits/ledger` | 200 | 15 | `qa-760b7164-d1ad-4c75-a5a5-32185fcc5bac` |
| 8 | `GET /v1/credits/balance` | 200 | 25 | `qa-1595cb34-5816-4188-84f5-f15bf87538d3` |
| 9 | `POST /v1/auth/token` | 200 | 19 | `qa-0754bd46-2206-4580-84fb-cd7957126935` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-bfcb53b6-cf7f-479d-9458-1d48a7d7b7df` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-fda8e752-7db2-4723-8f33-5df06e344c9b` |
| 12 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8e1ecc37-2848-4bb6-9671-7ba86d4ebe2f` |
| 13 | `POST /v1/auth/token` | 401 | 12 | `qa-de95d148-3c3e-4047-9805-8a0a9507b0e3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-76c2c406-a6c4-45df-ae5b-42741d4e0ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76c2c406-a6c4-45df-ae5b-42741d4e0ef6
Content-Type: application/json

--- request body ---
{"handle":"qa-553a0cf89499","displayName":"QA 553a0cf89499","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-76c2c406-a6c4-45df-ae5b-42741d4e0ef6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-553a0cf89499
X-Served-Region: eu
Content-Length: 181

{"id":"acc_978abbc9-bd97-4051-99a4-2506b44c2613","handle":"qa-553a0cf89499","displayName":"QA 553a0cf89499","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.542524063Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-033af39a-a59a-4b1c-a061-0e8543ce30d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-033af39a-a59a-4b1c-a061-0e8543ce30d5
Content-Type: application/json

--- request body ---
{"handle":"qa-6f09dfc3bd0b","displayName":"QA 6f09dfc3bd0b","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-033af39a-a59a-4b1c-a061-0e8543ce30d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-6f09dfc3bd0b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_366f3948-4d29-40d1-afc2-7272233649cd","handle":"qa-6f09dfc3bd0b","displayName":"QA 6f09dfc3bd0b","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.592341427Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c427d02b-7197-47ea-9233-09d82515345f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c427d02b-7197-47ea-9233-09d82515345f
Content-Type: application/json

--- request body ---
{"handle":"qa-553a0cf89499","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c427d02b-7197-47ea-9233-09d82515345f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_978abbc9-bd97-4051-99a4-2506b44c2613"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cbe7a49e-564c-4c4f-ba1e-4a0e549e975c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-53683af465bc41cab3aada78c92976e4
X-Correlation-Id: qa-cbe7a49e-564c-4c4f-ba1e-4a0e549e975c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbe7a49e-564c-4c4f-ba1e-4a0e549e975c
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
Location: /v1/credits/purchases/pur_06599970-1b25-4033-b760-82f025982fbe
Content-Length: 144

{"id":"pur_06599970-1b25-4033-b760-82f025982fbe","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:09.697530105Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d233247e-3313-4f6a-9ca9-ba1dc38ec650

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6df96e72969a419d804eccaddc40a282
X-Correlation-Id: qa-d233247e-3313-4f6a-9ca9-ba1dc38ec650
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-d233247e-3313-4f6a-9ca9-ba1dc38ec650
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
Location: /v1/credits/purchases/pur_870f299a-76ae-49cd-be34-06b19346993c
Content-Length: 144

{"id":"pur_870f299a-76ae-49cd-be34-06b19346993c","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2027-01-01T09:55:09.719097918Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-e5b315d1-d9f7-4bb3-b588-5c5119522481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5b315d1-d9f7-4bb3-b588-5c5119522481
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6f09dfc3bd0b","subject":"Paid message","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5b315d1-d9f7-4bb3-b588-5c5119522481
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
Location: /v1/conversations/cnv_17264e51-6f3d-425f-8fb1-4e12f84c2aa2
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_17264e51-6f3d-425f-8fb1-4e12f84c2aa2","subject":"Paid message","status":"open","region":"eu","participants":["qa-553a0cf89499","qa-6f09dfc3bd0b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.759499953Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-760b7164-d1ad-4c75-a5a5-32185fcc5bac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-760b7164-d1ad-4c75-a5a5-32185fcc5bac
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-760b7164-d1ad-4c75-a5a5-32185fcc5bac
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

{"items":[{"id":"led_d1d3c2ec-44e1-4699-b4a5-d79728ef6495","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-01T09:55:09.542543730Z"},{"id":"led_b93a609c-ac6e-4c56-8dfb-500ede7a9623","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_06599970-1b25-4033-b760-82f025982fbe","createdAt":"2027-01-01T09:55:09.697530105Z"},{"id":"led_0aafeb92-b22f-4adb-80c8-2c1abc622421","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_870f299a-76ae-49cd-be34-06b19346993c","createdAt":"2027-01-01T09:55:09.719097918Z"},{"id":"led_4d5046bf-1b3a-43ec-afa1-2e5152aa6374","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_17264e51-6f3d-425f-8fb1-4e12f84c2aa2","createdAt":"2027-01-01T09:55:09.759482822Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-1595cb34-5816-4188-84f5-f15bf87538d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1595cb34-5816-4188-84f5-f15bf87538d3
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1595cb34-5816-4188-84f5-f15bf87538d3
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

{"balance":64,"currency":"credits","accountId":"acc_978abbc9-bd97-4051-99a4-2506b44c2613"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-0754bd46-2206-4580-84fb-cd7957126935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0754bd46-2206-4580-84fb-cd7957126935
Content-Type: application/json

--- request body ---
{"handle":"qa-6f09dfc3bd0b","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0754bd46-2206-4580-84fb-cd7957126935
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_366f3948-4d29-40d1-afc2-7272233649cd"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfcb53b6-cf7f-479d-9458-1d48a7d7b7df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfcb53b6-cf7f-479d-9458-1d48a7d7b7df
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfcb53b6-cf7f-479d-9458-1d48a7d7b7df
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
correlation: qa-fda8e752-7db2-4723-8f33-5df06e344c9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fda8e752-7db2-4723-8f33-5df06e344c9b
Content-Type: application/json

--- request body ---
{"handle":"qa-6f09dfc3bd0b","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fda8e752-7db2-4723-8f33-5df06e344c9b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fda8e752-7db2-4723-8f33-5df06e344c9b"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e1ecc37-2848-4bb6-9671-7ba86d4ebe2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e1ecc37-2848-4bb6-9671-7ba86d4ebe2f
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e1ecc37-2848-4bb6-9671-7ba86d4ebe2f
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
correlation: qa-de95d148-3c3e-4047-9805-8a0a9507b0e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de95d148-3c3e-4047-9805-8a0a9507b0e3
Content-Type: application/json

--- request body ---
{"handle":"qa-553a0cf89499","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-de95d148-3c3e-4047-9805-8a0a9507b0e3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-de95d148-3c3e-4047-9805-8a0a9507b0e3"}
```
