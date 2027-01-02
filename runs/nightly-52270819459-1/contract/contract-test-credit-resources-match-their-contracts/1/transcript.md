# Transcript: Balance, ledger and purchase match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#creditResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-d28993a6-170f-43ae-b51b-155bf71a8de6` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-91acb211-d0c4-481d-95bd-052b9ca37528` |
| 3 | `GET /v1/credits/balance` | 200 | 5 | `qa-c01b13c9-7dcd-4a83-b02d-fb16b140ea89` |
| 4 | `POST /v1/credits/purchases` | 201 | 23 | `qa-171c4ffd-ce84-4a0d-bc31-20bd2898590c` |
| 5 | `GET /v1/credits/ledger` | 200 | 11 | `qa-1146dd4b-5e96-4bf4-a9e6-94e6039eaa36` |
| 6 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f45090c1-370a-4e45-9b06-4a697b96019c` |
| 7 | `POST /v1/auth/token` | 401 | 10 | `qa-4c3cf6f0-c645-49be-ac1a-fa259e66da8c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d28993a6-170f-43ae-b51b-155bf71a8de6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d28993a6-170f-43ae-b51b-155bf71a8de6
Content-Type: application/json

--- request body ---
{"handle":"qa-a4119206fa7a","displayName":"QA a4119206fa7a","password":"****","region":"in"}

--- response: 201 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-d28993a6-170f-43ae-b51b-155bf71a8de6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Location: /v1/accounts/qa-a4119206fa7a
X-Served-Region: in
Content-Length: 181

{"id":"acc_0330a732-0df5-4988-a1c2-1cba70b7adfa","handle":"qa-a4119206fa7a","displayName":"QA a4119206fa7a","region":"in","role":"user","createdAt":"2026-12-28T09:57:26.861018339Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-91acb211-d0c4-481d-95bd-052b9ca37528

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91acb211-d0c4-481d-95bd-052b9ca37528
Content-Type: application/json

--- request body ---
{"handle":"qa-a4119206fa7a","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-91acb211-d0c4-481d-95bd-052b9ca37528
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0330a732-0df5-4988-a1c2-1cba70b7adfa"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-c01b13c9-7dcd-4a83-b02d-fb16b140ea89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c01b13c9-7dcd-4a83-b02d-fb16b140ea89
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c01b13c9-7dcd-4a83-b02d-fb16b140ea89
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_0330a732-0df5-4988-a1c2-1cba70b7adfa"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-171c4ffd-ce84-4a0d-bc31-20bd2898590c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-53eeb3fd9a114b449784e35f6b45e6aa
X-Correlation-Id: qa-171c4ffd-ce84-4a0d-bc31-20bd2898590c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-171c4ffd-ce84-4a0d-bc31-20bd2898590c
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
X-Served-Region: in
Location: /v1/credits/purchases/pur_a9cbc0df-2aa6-4f81-a06a-effc056a2e79
Content-Length: 144

{"id":"pur_a9cbc0df-2aa6-4f81-a06a-effc056a2e79","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:26.907000233Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-1146dd4b-5e96-4bf4-a9e6-94e6039eaa36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1146dd4b-5e96-4bf4-a9e6-94e6039eaa36
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1146dd4b-5e96-4bf4-a9e6-94e6039eaa36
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
X-Served-Region: in
Content-Length: 398

{"items":[{"id":"led_f87676f7-9ca6-41fb-bd1b-f753faa5c4de","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-28T09:57:26.861032010Z"},{"id":"led_aa1df949-40a9-454a-93c1-d9059a1ca479","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_a9cbc0df-2aa6-4f81-a06a-effc056a2e79","createdAt":"2026-12-28T09:57:26.907000233Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f45090c1-370a-4e45-9b06-4a697b96019c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f45090c1-370a-4e45-9b06-4a697b96019c
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f45090c1-370a-4e45-9b06-4a697b96019c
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
X-Served-Region: in
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-4c3cf6f0-c645-49be-ac1a-fa259e66da8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c3cf6f0-c645-49be-ac1a-fa259e66da8c
Content-Type: application/json

--- request body ---
{"handle":"qa-a4119206fa7a","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c3cf6f0-c645-49be-ac1a-fa259e66da8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c3cf6f0-c645-49be-ac1a-fa259e66da8c"}
```
