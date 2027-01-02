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
| 1 | `POST /v1/accounts` | 201 | 384 | `qa-f3be72f2-828a-4969-8cbd-6db310bc3689` |
| 2 | `POST /v1/auth/token` | 200 | 57 | `qa-4f488889-85ac-40a9-ba0f-8690163875db` |
| 7 | `POST /v1/auth/token` | 200 | 45 | `qa-247651b2-f4b4-40e1-9eaa-015eaafe91c8` |
| 10 | `POST /v1/auth/token` | 200 | 56 | `qa-6ffbbe36-e1be-4ce0-bb7a-a2477267ddfc` |
| 4 | `POST /v1/auth/token` | 200 | 79 | `qa-cfef9a2f-c876-4c88-bbbd-f8acfa136ab0` |
| 8 | `POST /v1/auth/token` | 200 | 68 | `qa-adcee45c-0a7a-45ff-849a-1fc95e8a7eab` |
| 3 | `POST /v1/auth/token` | 200 | 86 | `qa-6ae65806-7755-4205-9958-f7c33749fa2f` |
| 5 | `POST /v1/auth/token` | 200 | 77 | `qa-699df0dd-0e8b-4f0d-a388-6aee4e353abc` |
| 9 | `POST /v1/auth/token` | 200 | 71 | `qa-aabd086d-d11f-4dad-a910-8a8de339c67c` |
| 11 | `POST /v1/auth/token` | 200 | 39 | `qa-09d19ddd-bcdd-4d72-893b-a9ebcf223529` |
| 6 | `POST /v1/auth/token` | 200 | 88 | `qa-e038d466-637c-4551-b373-c86706b1560d` |
| 13 | `POST /v1/credits/purchases` | 201 | 36 | `qa-e2b0ae24-a22a-462e-9121-5f96c7b30f55` |
| 15 | `POST /v1/credits/purchases` | 201 | 34 | `qa-4bc49eef-9b61-460f-a98f-d919d6842cea` |
| 16 | `POST /v1/credits/purchases` | 201 | 33 | `qa-81b7a50c-4f86-4acf-ab99-39468ae815cc` |
| 12 | `POST /v1/credits/purchases` | 201 | 61 | `qa-dc1806af-72af-4675-9035-ae9b0d90b372` |
| 19 | `POST /v1/credits/purchases` | 201 | 29 | `qa-53d558e7-9a05-42cf-ad1d-77cf4720c2df` |
| 17 | `POST /v1/credits/purchases` | 201 | 45 | `qa-b66cf781-e4fc-4655-a680-4229533e4077` |
| 18 | `POST /v1/credits/purchases` | 201 | 45 | `qa-81875d22-ddad-434c-bf1a-a3aed660f8cd` |
| 14 | `POST /v1/credits/purchases` | 201 | 62 | `qa-5555dfeb-be0e-4d69-9b89-83891f16eeea` |
| 20 | `POST /v1/credits/purchases` | 201 | 32 | `qa-a567d6aa-361f-42af-8f4e-93d0ac417a6f` |
| 21 | `POST /v1/credits/purchases` | 201 | 22 | `qa-8d14c394-925c-485e-8e49-a7f007f7443e` |
| 22 | `POST /v1/auth/token` | 200 | 14 | `qa-861210dc-c39a-4571-aab2-58026241ed69` |
| 23 | `GET /v1/credits/ledger` | 200 | 37 | `qa-b1ed5fce-836d-48ac-98d6-b6437c09df80` |
| 24 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3e17e0ba-ffd0-46f7-9994-a39489427856` |
| 25 | `POST /v1/auth/token` | 401 | 6 | `qa-53d3273d-08b8-4098-b928-7b905617eb12` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f3be72f2-828a-4969-8cbd-6db310bc3689

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3be72f2-828a-4969-8cbd-6db310bc3689
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","displayName":"QA bf17255f6d92","password":"****","region":"us"}

--- response: 201 in 384 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3be72f2-828a-4969-8cbd-6db310bc3689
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
Location: /v1/accounts/qa-bf17255f6d92
X-Served-Region: us
Content-Length: 181

{"id":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8","handle":"qa-bf17255f6d92","displayName":"QA bf17255f6d92","region":"us","role":"user","createdAt":"2026-12-25T09:11:24.299222979Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4f488889-85ac-40a9-ba0f-8690163875db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f488889-85ac-40a9-ba0f-8690163875db
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 57 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f488889-85ac-40a9-ba0f-8690163875db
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-247651b2-f4b4-40e1-9eaa-015eaafe91c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-247651b2-f4b4-40e1-9eaa-015eaafe91c8
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-247651b2-f4b4-40e1-9eaa-015eaafe91c8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6ffbbe36-e1be-4ce0-bb7a-a2477267ddfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ffbbe36-e1be-4ce0-bb7a-a2477267ddfc
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 56 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ffbbe36-e1be-4ce0-bb7a-a2477267ddfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-cfef9a2f-c876-4c88-bbbd-f8acfa136ab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfef9a2f-c876-4c88-bbbd-f8acfa136ab0
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 79 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfef9a2f-c876-4c88-bbbd-f8acfa136ab0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-adcee45c-0a7a-45ff-849a-1fc95e8a7eab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adcee45c-0a7a-45ff-849a-1fc95e8a7eab
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 68 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-adcee45c-0a7a-45ff-849a-1fc95e8a7eab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6ae65806-7755-4205-9958-f7c33749fa2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ae65806-7755-4205-9958-f7c33749fa2f
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 86 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ae65806-7755-4205-9958-f7c33749fa2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-699df0dd-0e8b-4f0d-a388-6aee4e353abc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-699df0dd-0e8b-4f0d-a388-6aee4e353abc
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 77 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-699df0dd-0e8b-4f0d-a388-6aee4e353abc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-aabd086d-d11f-4dad-a910-8a8de339c67c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aabd086d-d11f-4dad-a910-8a8de339c67c
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 71 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-aabd086d-d11f-4dad-a910-8a8de339c67c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-09d19ddd-bcdd-4d72-893b-a9ebcf223529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09d19ddd-bcdd-4d72-893b-a9ebcf223529
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-09d19ddd-bcdd-4d72-893b-a9ebcf223529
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e038d466-637c-4551-b373-c86706b1560d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e038d466-637c-4551-b373-c86706b1560d
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 88 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e038d466-637c-4551-b373-c86706b1560d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e2b0ae24-a22a-462e-9121-5f96c7b30f55

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d19a18ac4652467ba9c701ec84e926fb
X-Correlation-Id: qa-e2b0ae24-a22a-462e-9121-5f96c7b30f55
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2b0ae24-a22a-462e-9121-5f96c7b30f55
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
Location: /v1/credits/purchases/pur_fc967987-a063-4e7e-87e6-004d6fcf7f6e
Content-Length: 144

{"id":"pur_fc967987-a063-4e7e-87e6-004d6fcf7f6e","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-25T09:11:24.780073141Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4bc49eef-9b61-460f-a98f-d919d6842cea

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b3ec6477063740e3a33bc7be4554c479
X-Correlation-Id: qa-4bc49eef-9b61-460f-a98f-d919d6842cea
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 34 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bc49eef-9b61-460f-a98f-d919d6842cea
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
Location: /v1/credits/purchases/pur_7d272e8a-7ed5-40da-95de-2265fb747274
Content-Length: 144

{"id":"pur_7d272e8a-7ed5-40da-95de-2265fb747274","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:24.777026884Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-81b7a50c-4f86-4acf-ab99-39468ae815cc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2ac60f4eadb74666a485fe6cf6ea8eb6
X-Correlation-Id: qa-81b7a50c-4f86-4acf-ab99-39468ae815cc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-81b7a50c-4f86-4acf-ab99-39468ae815cc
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
Location: /v1/credits/purchases/pur_1cd1c5a2-75ef-43dc-876f-8856c7889800
Content-Length: 144

{"id":"pur_1cd1c5a2-75ef-43dc-876f-8856c7889800","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-25T09:11:24.785107375Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dc1806af-72af-4675-9035-ae9b0d90b372

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cc77867d90a54c878c0b5c4844e7cd8d
X-Correlation-Id: qa-dc1806af-72af-4675-9035-ae9b0d90b372
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc1806af-72af-4675-9035-ae9b0d90b372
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
Location: /v1/credits/purchases/pur_dc49e858-a777-4782-b1e0-b8d451fc1b9c
Content-Length: 144

{"id":"pur_dc49e858-a777-4782-b1e0-b8d451fc1b9c","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-25T09:11:24.785320359Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-53d558e7-9a05-42cf-ad1d-77cf4720c2df

--- request headers ---
Accept: application/json
Idempotency-Key: qa-70070dea3da248ea8df6673ea761a94a
X-Correlation-Id: qa-53d558e7-9a05-42cf-ad1d-77cf4720c2df
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-53d558e7-9a05-42cf-ad1d-77cf4720c2df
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
Location: /v1/credits/purchases/pur_9e4523d6-9c03-4ca3-8aa3-52e7bcd80245
Content-Length: 144

{"id":"pur_9e4523d6-9c03-4ca3-8aa3-52e7bcd80245","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-25T09:11:24.791158868Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b66cf781-e4fc-4655-a680-4229533e4077

--- request headers ---
Accept: application/json
Idempotency-Key: qa-46d40ef745854e6599256939a6bdb7d4
X-Correlation-Id: qa-b66cf781-e4fc-4655-a680-4229533e4077
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b66cf781-e4fc-4655-a680-4229533e4077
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
Location: /v1/credits/purchases/pur_bd20a0e9-8e03-41d8-afcd-5f338752a42d
Content-Length: 144

{"id":"pur_bd20a0e9-8e03-41d8-afcd-5f338752a42d","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-25T09:11:24.798567111Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-81875d22-ddad-434c-bf1a-a3aed660f8cd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c264e16429e44fa38685b50c75ad72f0
X-Correlation-Id: qa-81875d22-ddad-434c-bf1a-a3aed660f8cd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 45 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-81875d22-ddad-434c-bf1a-a3aed660f8cd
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
Location: /v1/credits/purchases/pur_1090e523-0137-43f3-a324-1f2c052b374d
Content-Length: 144

{"id":"pur_1090e523-0137-43f3-a324-1f2c052b374d","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-25T09:11:24.806126072Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5555dfeb-be0e-4d69-9b89-83891f16eeea

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3d83230a12074e8bae9390779bc894ab
X-Correlation-Id: qa-5555dfeb-be0e-4d69-9b89-83891f16eeea
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 62 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5555dfeb-be0e-4d69-9b89-83891f16eeea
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
Location: /v1/credits/purchases/pur_9c294808-dc30-4d56-a106-23567b07ab3c
Content-Length: 144

{"id":"pur_9c294808-dc30-4d56-a106-23567b07ab3c","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-25T09:11:24.796564105Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a567d6aa-361f-42af-8f4e-93d0ac417a6f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f6e3a92fd1f246ff8bb5656d362a225b
X-Correlation-Id: qa-a567d6aa-361f-42af-8f4e-93d0ac417a6f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a567d6aa-361f-42af-8f4e-93d0ac417a6f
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
Location: /v1/credits/purchases/pur_4dc96b89-c939-4e3c-8c1e-2d3f10275f9a
Content-Length: 144

{"id":"pur_4dc96b89-c939-4e3c-8c1e-2d3f10275f9a","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-25T09:11:24.810267759Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8d14c394-925c-485e-8e49-a7f007f7443e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-da1591b9390b4309a23a9a666e0ce4f7
X-Correlation-Id: qa-8d14c394-925c-485e-8e49-a7f007f7443e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d14c394-925c-485e-8e49-a7f007f7443e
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
Location: /v1/credits/purchases/pur_d517dcd8-c77f-4004-8d2d-3fe41af46a1f
Content-Length: 145

{"id":"pur_d517dcd8-c77f-4004-8d2d-3fe41af46a1f","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-25T09:11:24.812738732Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-861210dc-c39a-4571-aab2-58026241ed69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-861210dc-c39a-4571-aab2-58026241ed69
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-861210dc-c39a-4571-aab2-58026241ed69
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7e9d8e8c-1733-4a5f-9943-690b6d0bc4a8"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b1ed5fce-836d-48ac-98d6-b6437c09df80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1ed5fce-836d-48ac-98d6-b6437c09df80
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1ed5fce-836d-48ac-98d6-b6437c09df80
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
Content-Length: 763

{"items":[{"id":"led_e9c414d6-0caf-4e32-9e10-93a00fd21a97","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-25T09:11:24.299286498Z"},{"id":"led_9aca9f00-902f-41e5-94f6-989e01c52632","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_7d272e8a-7ed5-40da-95de-2265fb747274","createdAt":"2026-12-25T09:11:24.777026884Z"},{"id":"led_dc1e37cc-3a5e-442b-9b97-9e3794c49cc6","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_fc967987-a063-4e7e-87e6-004d6fcf7f6e","createdAt":"2026-12-25T09:11:24.780073141Z"},{"id":"led_1062a0ff-acae-4996-9c84-a910e0d44f38","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_1cd1c5a2-75ef-43dc-876f-8856c7889800","createdAt":"2026-12-25T09:11:24.785107375Z"},{"id":"led_79079ee4-cabf-4881-a9ef-b27d438e41cd","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_dc49e858-a777-4782-b1e0-b8d451fc1b9c","createdAt":"2026-12-25T09:11:24.785320359Z"},{"id":"led_3415ba91-9467-4b87-bdb8-9d6cb2f96756","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_9e4523d6-9c03-4ca3-8aa3-52e7bcd80245","createdAt":"2026-12-25T09:11:24.791158868Z"},{"id":"led_aac2570c-1815-4540-9a9b-ddec6261f191","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_9c294808-dc30-4d56-a106-23567b07ab3c","createdAt":"2026-12-25T09:11:24.796564105Z"},{"id":"led_db1bf403-ff03-4ef7-8c65-aa9abb36a25c","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_bd20a0e9-8e03-41d8-afcd-5f338752a42d","createdAt":"2026-12-25T09:11:24.798567111Z"},{"id":"led_1bfb71ed-29ae-489b-9ffb-0cb4675d822c","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_1090e523-0137-43f3-a324-1f2c052b374d","createdAt":"2026-12-25T09:11:24.806126072Z"},{"id":"led_fee5fd55-1b26-483a-a342-9a119ae3c97e","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_4dc96b89-c939-4e3c-8c1e-2d3f10275f9a","createdAt":"2026-12-25T09:11:24.810267759Z"},{"id":"led_bc88d4c8-4f6e-4286-b402-2476eecbe17f","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_d517dcd8-c77f-4004-8d2d-3fe41af46a1f","createdAt":"2026-12-25T09:11:24.812738732Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e17e0ba-ffd0-46f7-9994-a39489427856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e17e0ba-ffd0-46f7-9994-a39489427856
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e17e0ba-ffd0-46f7-9994-a39489427856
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
correlation: qa-53d3273d-08b8-4098-b928-7b905617eb12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53d3273d-08b8-4098-b928-7b905617eb12
Content-Type: application/json

--- request body ---
{"handle":"qa-bf17255f6d92","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53d3273d-08b8-4098-b928-7b905617eb12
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53d3273d-08b8-4098-b928-7b905617eb12"}
```
