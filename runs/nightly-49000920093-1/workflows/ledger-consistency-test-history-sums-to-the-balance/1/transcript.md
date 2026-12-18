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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-77528fa4-47d7-49d3-bc04-3b64505c837b` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-91646441-c564-4962-8454-1bc415571da3` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-5eae149f-405d-4cb5-815d-ce982dcc8781` |
| 4 | `POST /v1/credits/purchases` | 201 | 23 | `qa-56d3fd7f-9a82-49c3-887e-b6f4e085018c` |
| 5 | `POST /v1/credits/purchases` | 201 | 11 | `qa-6364b936-4c06-41d2-a3b7-01d0511e2ba7` |
| 6 | `POST /v1/conversations` | 201 | 18 | `qa-6dd7d387-a48f-405e-9afe-8c55ca63eee0` |
| 7 | `GET /v1/credits/ledger` | 200 | 19 | `qa-5226af18-9ce6-4614-8413-cfb76f2207ce` |
| 8 | `GET /v1/credits/balance` | 200 | 23 | `qa-b45d02ce-ac7a-4ac8-b1db-832dfa04201f` |
| 9 | `POST /v1/auth/token` | 200 | 24 | `qa-5bad869f-0226-4f78-94fc-b872c9ae40c4` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-114bbf04-4f1e-4ede-a12c-c108197c3fe7` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-7fa3ea3d-3832-4a21-ab09-e6bd2ae4e8cb` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-87a74027-8b8b-4fc0-8338-d13a1edeaec9` |
| 13 | `POST /v1/auth/token` | 401 | 16 | `qa-8ceaf757-3533-4fdf-9d7a-639d39cf38e1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-77528fa4-47d7-49d3-bc04-3b64505c837b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77528fa4-47d7-49d3-bc04-3b64505c837b
Content-Type: application/json

--- request body ---
{"handle":"qa-831f96143aee","displayName":"QA 831f96143aee","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-77528fa4-47d7-49d3-bc04-3b64505c837b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-831f96143aee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2e9d95b3-53b1-474a-a040-1d496c2757e5","handle":"qa-831f96143aee","displayName":"QA 831f96143aee","region":"eu","role":"user","createdAt":"2026-12-12T17:00:12.954419882Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-91646441-c564-4962-8454-1bc415571da3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91646441-c564-4962-8454-1bc415571da3
Content-Type: application/json

--- request body ---
{"handle":"qa-373835376442","displayName":"QA 373835376442","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-91646441-c564-4962-8454-1bc415571da3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-373835376442
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98a4e28e-f4da-45d9-b23d-5a052e5acaea","handle":"qa-373835376442","displayName":"QA 373835376442","region":"eu","role":"user","createdAt":"2026-12-12T17:00:12.997423757Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5eae149f-405d-4cb5-815d-ce982dcc8781

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5eae149f-405d-4cb5-815d-ce982dcc8781
Content-Type: application/json

--- request body ---
{"handle":"qa-831f96143aee","password":"****"}

--- response: 200 in 65 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5eae149f-405d-4cb5-815d-ce982dcc8781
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2e9d95b3-53b1-474a-a040-1d496c2757e5"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-56d3fd7f-9a82-49c3-887e-b6f4e085018c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3b41f26a1bd44a1eaeb9dd38a5435dbb
X-Correlation-Id: qa-56d3fd7f-9a82-49c3-887e-b6f4e085018c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-56d3fd7f-9a82-49c3-887e-b6f4e085018c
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
Location: /v1/credits/purchases/pur_d615b53f-6fa3-4651-84b1-1f3744cdbd17
Content-Length: 144

{"id":"pur_d615b53f-6fa3-4651-84b1-1f3744cdbd17","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:13.166820029Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6364b936-4c06-41d2-a3b7-01d0511e2ba7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ee50006143cd47fca251cfb947e6dce1
X-Correlation-Id: qa-6364b936-4c06-41d2-a3b7-01d0511e2ba7
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6364b936-4c06-41d2-a3b7-01d0511e2ba7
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
Location: /v1/credits/purchases/pur_b24b0483-52c8-4f10-a72c-ebccc8079ed8
Content-Length: 144

{"id":"pur_b24b0483-52c8-4f10-a72c-ebccc8079ed8","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-12T17:00:13.190764716Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-6dd7d387-a48f-405e-9afe-8c55ca63eee0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dd7d387-a48f-405e-9afe-8c55ca63eee0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-373835376442","subject":"Paid message","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-6dd7d387-a48f-405e-9afe-8c55ca63eee0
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
Location: /v1/conversations/cnv_395d5c61-f2bc-47e6-bb62-4dae4ff19742
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_395d5c61-f2bc-47e6-bb62-4dae4ff19742","subject":"Paid message","status":"open","region":"eu","participants":["qa-831f96143aee","qa-373835376442"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:13.235580949Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-5226af18-9ce6-4614-8413-cfb76f2207ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5226af18-9ce6-4614-8413-cfb76f2207ce
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5226af18-9ce6-4614-8413-cfb76f2207ce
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

{"items":[{"id":"led_6710ff40-9a93-4e82-90d9-9a5b73608b70","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-12T17:00:12.954432566Z"},{"id":"led_d77ebb16-3c3d-46d6-85d1-81129f96e4fe","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_d615b53f-6fa3-4651-84b1-1f3744cdbd17","createdAt":"2026-12-12T17:00:13.166820029Z"},{"id":"led_981607e6-4492-4bf6-9d1f-5abf9d179797","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_b24b0483-52c8-4f10-a72c-ebccc8079ed8","createdAt":"2026-12-12T17:00:13.190764716Z"},{"id":"led_82d77ecd-6157-4718-af14-47475dec71ff","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_395d5c61-f2bc-47e6-bb62-4dae4ff19742","createdAt":"2026-12-12T17:00:13.235543830Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-b45d02ce-ac7a-4ac8-b1db-832dfa04201f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b45d02ce-ac7a-4ac8-b1db-832dfa04201f
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-b45d02ce-ac7a-4ac8-b1db-832dfa04201f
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

{"balance":64,"currency":"credits","accountId":"acc_2e9d95b3-53b1-474a-a040-1d496c2757e5"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-5bad869f-0226-4f78-94fc-b872c9ae40c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bad869f-0226-4f78-94fc-b872c9ae40c4
Content-Type: application/json

--- request body ---
{"handle":"qa-373835376442","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bad869f-0226-4f78-94fc-b872c9ae40c4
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98a4e28e-f4da-45d9-b23d-5a052e5acaea"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-114bbf04-4f1e-4ede-a12c-c108197c3fe7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-114bbf04-4f1e-4ede-a12c-c108197c3fe7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-114bbf04-4f1e-4ede-a12c-c108197c3fe7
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
correlation: qa-7fa3ea3d-3832-4a21-ab09-e6bd2ae4e8cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fa3ea3d-3832-4a21-ab09-e6bd2ae4e8cb
Content-Type: application/json

--- request body ---
{"handle":"qa-373835376442","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7fa3ea3d-3832-4a21-ab09-e6bd2ae4e8cb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7fa3ea3d-3832-4a21-ab09-e6bd2ae4e8cb"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87a74027-8b8b-4fc0-8338-d13a1edeaec9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a74027-8b8b-4fc0-8338-d13a1edeaec9
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87a74027-8b8b-4fc0-8338-d13a1edeaec9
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
correlation: qa-8ceaf757-3533-4fdf-9d7a-639d39cf38e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ceaf757-3533-4fdf-9d7a-639d39cf38e1
Content-Type: application/json

--- request body ---
{"handle":"qa-831f96143aee","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ceaf757-3533-4fdf-9d7a-639d39cf38e1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ceaf757-3533-4fdf-9d7a-639d39cf38e1"}
```
