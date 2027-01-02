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
| 1 | `POST /v1/accounts` | 201 | 342 | `qa-c8175aef-c342-4147-a824-900dc5a02aa2` |
| 11 | `POST /v1/auth/token` | 200 | 23 | `qa-5fd2664a-c9c7-4a83-9927-8660d4e7865b` |
| 8 | `POST /v1/auth/token` | 200 | 33 | `qa-f4cd98a3-760e-4790-87fd-133fa27fe9ba` |
| 4 | `POST /v1/auth/token` | 200 | 42 | `qa-eba80a8e-acdd-4192-b648-451ab65f63f5` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-b32c6653-4656-46e8-a72d-36993564fd05` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-c7ee34b7-9b10-4b14-8b4a-6bea0b60b331` |
| 7 | `POST /v1/auth/token` | 200 | 42 | `qa-f0474eb4-18eb-4295-b2d5-c9217b987988` |
| 2 | `POST /v1/auth/token` | 200 | 60 | `qa-7bdeeb51-3e22-477b-9a90-3a24854ea49f` |
| 9 | `POST /v1/auth/token` | 200 | 43 | `qa-3fe0ab5d-d2a5-4f3b-9b21-91c9734c27c1` |
| 5 | `POST /v1/auth/token` | 200 | 51 | `qa-74c7e0d1-da24-47a0-a155-9ab9f936db4d` |
| 10 | `POST /v1/auth/token` | 200 | 45 | `qa-303ba334-9b8e-476e-962e-a48011b4a9de` |
| 15 | `POST /v1/credits/purchases` | 201 | 38 | `qa-833217ef-b218-40f5-8614-bd11971b41ba` |
| 13 | `POST /v1/credits/purchases` | 201 | 43 | `qa-2f804f3f-bf77-4bf5-9d0f-c1cf24b064ed` |
| 16 | `POST /v1/credits/purchases` | 201 | 39 | `qa-d6492eb9-cd16-4d0b-8f39-db799982bd51` |
| 12 | `POST /v1/credits/purchases` | 201 | 53 | `qa-4b050660-38cd-4d6a-be12-c5e7fb34ffe3` |
| 14 | `POST /v1/credits/purchases` | 201 | 52 | `qa-07be26a4-3d94-4dd9-a22d-83dba96b1c9d` |
| 21 | `POST /v1/credits/purchases` | 201 | 21 | `qa-cce34172-75b1-48cd-921e-320a112ba187` |
| 20 | `POST /v1/credits/purchases` | 201 | 35 | `qa-3d523cfd-8c3f-4efd-aa2f-d075e031703d` |
| 18 | `POST /v1/credits/purchases` | 201 | 40 | `qa-ae0eff78-6dba-46d2-8e5b-ccc6d6ce27c9` |
| 19 | `POST /v1/credits/purchases` | 201 | 39 | `qa-76edf0df-b975-48c9-8597-a13bace43471` |
| 17 | `POST /v1/credits/purchases` | 201 | 43 | `qa-1c1605a4-038c-4aab-ace3-46a49c9136f4` |
| 22 | `POST /v1/auth/token` | 200 | 28 | `qa-d865f301-263a-49f6-a932-031ac4be9bbc` |
| 23 | `GET /v1/credits/ledger` | 200 | 36 | `qa-0959028a-eeea-4132-9840-b8f49cc7e3c0` |
| 24 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-b463aa75-2e44-414b-9095-9964a69af367` |
| 25 | `POST /v1/auth/token` | 401 | 8 | `qa-b3843a59-d4f6-42fa-8578-e75da54a32b7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c8175aef-c342-4147-a824-900dc5a02aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8175aef-c342-4147-a824-900dc5a02aa2
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","displayName":"QA e2a1ea7d6183","password":"****","region":"us"}

--- response: 201 in 342 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8175aef-c342-4147-a824-900dc5a02aa2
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
Location: /v1/accounts/qa-e2a1ea7d6183
X-Served-Region: us
Content-Length: 181

{"id":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec","handle":"qa-e2a1ea7d6183","displayName":"QA e2a1ea7d6183","region":"us","role":"user","createdAt":"2026-12-28T09:57:14.570360803Z"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-5fd2664a-c9c7-4a83-9927-8660d4e7865b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fd2664a-c9c7-4a83-9927-8660d4e7865b
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fd2664a-c9c7-4a83-9927-8660d4e7865b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-f4cd98a3-760e-4790-87fd-133fa27fe9ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4cd98a3-760e-4790-87fd-133fa27fe9ba
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4cd98a3-760e-4790-87fd-133fa27fe9ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-eba80a8e-acdd-4192-b648-451ab65f63f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eba80a8e-acdd-4192-b648-451ab65f63f5
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-eba80a8e-acdd-4192-b648-451ab65f63f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b32c6653-4656-46e8-a72d-36993564fd05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b32c6653-4656-46e8-a72d-36993564fd05
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 55 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b32c6653-4656-46e8-a72d-36993564fd05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c7ee34b7-9b10-4b14-8b4a-6bea0b60b331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ee34b7-9b10-4b14-8b4a-6bea0b60b331
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7ee34b7-9b10-4b14-8b4a-6bea0b60b331
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f0474eb4-18eb-4295-b2d5-c9217b987988

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0474eb4-18eb-4295-b2d5-c9217b987988
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0474eb4-18eb-4295-b2d5-c9217b987988
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7bdeeb51-3e22-477b-9a90-3a24854ea49f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bdeeb51-3e22-477b-9a90-3a24854ea49f
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 60 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bdeeb51-3e22-477b-9a90-3a24854ea49f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3fe0ab5d-d2a5-4f3b-9b21-91c9734c27c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fe0ab5d-d2a5-4f3b-9b21-91c9734c27c1
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fe0ab5d-d2a5-4f3b-9b21-91c9734c27c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-74c7e0d1-da24-47a0-a155-9ab9f936db4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74c7e0d1-da24-47a0-a155-9ab9f936db4d
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 51 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-74c7e0d1-da24-47a0-a155-9ab9f936db4d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-303ba334-9b8e-476e-962e-a48011b4a9de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-303ba334-9b8e-476e-962e-a48011b4a9de
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 45 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-303ba334-9b8e-476e-962e-a48011b4a9de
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-833217ef-b218-40f5-8614-bd11971b41ba

--- request headers ---
Accept: application/json
Idempotency-Key: qa-92d9e55b32244e28a05b5f7f67e25631
X-Correlation-Id: qa-833217ef-b218-40f5-8614-bd11971b41ba
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-833217ef-b218-40f5-8614-bd11971b41ba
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
Location: /v1/credits/purchases/pur_a4006d43-8243-479b-ab83-aec6a284685e
Content-Length: 144

{"id":"pur_a4006d43-8243-479b-ab83-aec6a284685e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:15.015435785Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2f804f3f-bf77-4bf5-9d0f-c1cf24b064ed

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3ab91a1cd36d4802a9ebad655d4e3076
X-Correlation-Id: qa-2f804f3f-bf77-4bf5-9d0f-c1cf24b064ed
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f804f3f-bf77-4bf5-9d0f-c1cf24b064ed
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
Location: /v1/credits/purchases/pur_a7bc4928-7b7f-49b5-b55a-ffdf3c3599bc
Content-Length: 144

{"id":"pur_a7bc4928-7b7f-49b5-b55a-ffdf3c3599bc","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-28T09:57:15.015582402Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d6492eb9-cd16-4d0b-8f39-db799982bd51

--- request headers ---
Accept: application/json
Idempotency-Key: qa-24e29849478e46458fc8d399c71b8b96
X-Correlation-Id: qa-d6492eb9-cd16-4d0b-8f39-db799982bd51
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6492eb9-cd16-4d0b-8f39-db799982bd51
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
Location: /v1/credits/purchases/pur_81207081-7377-4a1b-b2ab-5ee843d81a96
Content-Length: 144

{"id":"pur_81207081-7377-4a1b-b2ab-5ee843d81a96","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-28T09:57:15.016552345Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4b050660-38cd-4d6a-be12-c5e7fb34ffe3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fb834953ba2a4bc0a2617f8cbd0e42f9
X-Correlation-Id: qa-4b050660-38cd-4d6a-be12-c5e7fb34ffe3
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b050660-38cd-4d6a-be12-c5e7fb34ffe3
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
Location: /v1/credits/purchases/pur_5712d252-a95e-4f86-a4fd-30a9cd6a866a
Content-Length: 144

{"id":"pur_5712d252-a95e-4f86-a4fd-30a9cd6a866a","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-28T09:57:15.020462977Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-07be26a4-3d94-4dd9-a22d-83dba96b1c9d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0b085ab7b06a4877922ed96799806f23
X-Correlation-Id: qa-07be26a4-3d94-4dd9-a22d-83dba96b1c9d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 52 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-07be26a4-3d94-4dd9-a22d-83dba96b1c9d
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
Location: /v1/credits/purchases/pur_00973a2f-55b6-4e33-87e3-c0202f7be8fc
Content-Length: 144

{"id":"pur_00973a2f-55b6-4e33-87e3-c0202f7be8fc","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-28T09:57:15.020674220Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cce34172-75b1-48cd-921e-320a112ba187

--- request headers ---
Accept: application/json
Idempotency-Key: qa-375d34eb12ca43f2bbd609f8191317f2
X-Correlation-Id: qa-cce34172-75b1-48cd-921e-320a112ba187
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-cce34172-75b1-48cd-921e-320a112ba187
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
Location: /v1/credits/purchases/pur_6a4a4a1d-acab-4948-96bf-bebd000c5e30
Content-Length: 144

{"id":"pur_6a4a4a1d-acab-4948-96bf-bebd000c5e30","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-28T09:57:15.024254987Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3d523cfd-8c3f-4efd-aa2f-d075e031703d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ed41cfece8c74994a2032a3a79ee40a4
X-Correlation-Id: qa-3d523cfd-8c3f-4efd-aa2f-d075e031703d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d523cfd-8c3f-4efd-aa2f-d075e031703d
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
Location: /v1/credits/purchases/pur_702d7cbb-469d-4eb0-b1e5-24a583e30b10
Content-Length: 145

{"id":"pur_702d7cbb-469d-4eb0-b1e5-24a583e30b10","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-28T09:57:15.036920482Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ae0eff78-6dba-46d2-8e5b-ccc6d6ce27c9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fe1031f21d3d4a60a5b2ccd0ed8c9ebe
X-Correlation-Id: qa-ae0eff78-6dba-46d2-8e5b-ccc6d6ce27c9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 40 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae0eff78-6dba-46d2-8e5b-ccc6d6ce27c9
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
Location: /v1/credits/purchases/pur_f742f635-f244-427b-9505-017a1045977e
Content-Length: 144

{"id":"pur_f742f635-f244-427b-9505-017a1045977e","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-28T09:57:15.034217179Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-76edf0df-b975-48c9-8597-a13bace43471

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0941d518249e4b8abb531d009c986f65
X-Correlation-Id: qa-76edf0df-b975-48c9-8597-a13bace43471
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-76edf0df-b975-48c9-8597-a13bace43471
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
Location: /v1/credits/purchases/pur_3734661d-fa1f-4729-b248-4e8689faf35f
Content-Length: 144

{"id":"pur_3734661d-fa1f-4729-b248-4e8689faf35f","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-28T09:57:15.025255233Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1c1605a4-038c-4aab-ace3-46a49c9136f4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cfbb55ff9b56458da08773ab66ab2626
X-Correlation-Id: qa-1c1605a4-038c-4aab-ace3-46a49c9136f4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c1605a4-038c-4aab-ace3-46a49c9136f4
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
Location: /v1/credits/purchases/pur_226e19cf-51ec-455d-b7f2-c638a0a4181d
Content-Length: 144

{"id":"pur_226e19cf-51ec-455d-b7f2-c638a0a4181d","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-28T09:57:15.035223145Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-d865f301-263a-49f6-a932-031ac4be9bbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d865f301-263a-49f6-a932-031ac4be9bbc
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d865f301-263a-49f6-a932-031ac4be9bbc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f66ba4f7-d17c-4a6b-bd2e-1672dd74bbec"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-0959028a-eeea-4132-9840-b8f49cc7e3c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0959028a-eeea-4132-9840-b8f49cc7e3c0
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0959028a-eeea-4132-9840-b8f49cc7e3c0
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
Content-Length: 766

{"items":[{"id":"led_fffdfce5-905b-47c4-9288-c26367c54c54","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-28T09:57:14.570372190Z"},{"id":"led_3a94293f-845e-4192-8872-c913df994440","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_a4006d43-8243-479b-ab83-aec6a284685e","createdAt":"2026-12-28T09:57:15.015435785Z"},{"id":"led_03187384-a044-43ff-987a-01270ca607a7","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_a7bc4928-7b7f-49b5-b55a-ffdf3c3599bc","createdAt":"2026-12-28T09:57:15.015582402Z"},{"id":"led_85ad8792-b7e0-46e1-a9ef-1ab0660bd083","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_81207081-7377-4a1b-b2ab-5ee843d81a96","createdAt":"2026-12-28T09:57:15.016552345Z"},{"id":"led_5a7a2c73-dba6-4338-b02d-77daa43615af","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_5712d252-a95e-4f86-a4fd-30a9cd6a866a","createdAt":"2026-12-28T09:57:15.020462977Z"},{"id":"led_31372c2d-016b-46ee-8bf5-6ad2773a2ccc","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_00973a2f-55b6-4e33-87e3-c0202f7be8fc","createdAt":"2026-12-28T09:57:15.020674220Z"},{"id":"led_e8d9fc8a-4b71-452d-99e1-e00fb63591d3","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_6a4a4a1d-acab-4948-96bf-bebd000c5e30","createdAt":"2026-12-28T09:57:15.024254987Z"},{"id":"led_fac6805f-5b1e-4fdc-b231-10bba2fd5b7f","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_3734661d-fa1f-4729-b248-4e8689faf35f","createdAt":"2026-12-28T09:57:15.025255233Z"},{"id":"led_9657a517-877b-454c-93e7-6af00ddaa64c","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_f742f635-f244-427b-9505-017a1045977e","createdAt":"2026-12-28T09:57:15.034217179Z"},{"id":"led_7dd1f2dd-cd7f-45df-9fe0-e66f6d320a5d","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_226e19cf-51ec-455d-b7f2-c638a0a4181d","createdAt":"2026-12-28T09:57:15.035223145Z"},{"id":"led_fb2189d1-0ab3-4fa6-94f0-5ca5940da73b","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_702d7cbb-469d-4eb0-b1e5-24a583e30b10","createdAt":"2026-12-28T09:57:15.036920482Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b463aa75-2e44-414b-9095-9964a69af367

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b463aa75-2e44-414b-9095-9964a69af367
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b463aa75-2e44-414b-9095-9964a69af367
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
correlation: qa-b3843a59-d4f6-42fa-8578-e75da54a32b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3843a59-d4f6-42fa-8578-e75da54a32b7
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a1ea7d6183","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3843a59-d4f6-42fa-8578-e75da54a32b7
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3843a59-d4f6-42fa-8578-e75da54a32b7"}
```
