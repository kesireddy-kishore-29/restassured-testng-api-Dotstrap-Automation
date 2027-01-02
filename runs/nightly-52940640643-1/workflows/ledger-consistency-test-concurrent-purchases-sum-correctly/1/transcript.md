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
| 1 | `POST /v1/accounts` | 201 | 437 | `qa-d5e01717-f6ea-434d-b13d-efa8cd31297b` |
| 2 | `POST /v1/auth/token` | 200 | 109 | `qa-bf6310b1-511e-418d-bc42-6482429d6d72` |
| 5 | `POST /v1/auth/token` | 200 | 100 | `qa-39b0dbd8-0f1a-4a05-a74a-3c5c8c2910e6` |
| 7 | `POST /v1/auth/token` | 200 | 97 | `qa-ca952ee4-1775-4e6b-a510-721423d83d04` |
| 4 | `POST /v1/auth/token` | 200 | 107 | `qa-a4d8e3e0-aaf3-43ad-b334-53b8b03cbbc6` |
| 8 | `POST /v1/auth/token` | 200 | 100 | `qa-71e14b5a-bca1-4aec-a19f-cf403e0e4444` |
| 3 | `POST /v1/auth/token` | 200 | 110 | `qa-4ff0066b-277f-4e6c-aa22-d3eaeefcad2f` |
| 11 | `POST /v1/auth/token` | 200 | 83 | `qa-29e9d705-d073-462b-81b3-b246627ed817` |
| 6 | `POST /v1/auth/token` | 200 | 108 | `qa-5233fe48-341f-4c39-837f-671ed1fb7daa` |
| 9 | `POST /v1/auth/token` | 200 | 95 | `qa-9b37650b-d6d9-4234-9e20-ac895baf71c5` |
| 10 | `POST /v1/auth/token` | 200 | 94 | `qa-0f04adbd-9de0-4076-ab9f-792387bf07d0` |
| 20 | `POST /v1/credits/purchases` | 201 | 27 | `qa-611c56d2-fdba-4fb4-b790-13278038c995` |
| 15 | `POST /v1/credits/purchases` | 201 | 56 | `qa-e65847ba-e995-4204-835a-9b072bc3cbab` |
| 18 | `POST /v1/credits/purchases` | 201 | 45 | `qa-094ac51d-5c85-4acd-84fd-b4c231861778` |
| 14 | `POST /v1/credits/purchases` | 201 | 62 | `qa-7b765c60-2820-49a1-a7fe-c0a2406a4e93` |
| 12 | `POST /v1/credits/purchases` | 201 | 79 | `qa-6ed2c577-32cb-44aa-b115-cfc31f58a53f` |
| 13 | `POST /v1/credits/purchases` | 201 | 79 | `qa-311963bd-b404-4f3e-b1ba-85d967d73320` |
| 19 | `POST /v1/credits/purchases` | 201 | 51 | `qa-4b442ad1-950d-4e44-aeaa-a96301f038ef` |
| 17 | `POST /v1/credits/purchases` | 201 | 70 | `qa-06058f06-5298-4411-9ebf-cb53efd16e88` |
| 16 | `POST /v1/credits/purchases` | 201 | 61 | `qa-a9c87d88-8754-4812-aecc-a59265516fae` |
| 21 | `POST /v1/credits/purchases` | 201 | 24 | `qa-93cb49ee-9856-478c-9758-d23070055638` |
| 22 | `POST /v1/auth/token` | 200 | 39 | `qa-b2f97230-8bb6-4a62-b09a-172f6020be2f` |
| 23 | `GET /v1/credits/ledger` | 200 | 69 | `qa-53b73b35-315f-4cf6-aefc-aeed06623d15` |
| 24 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-8b8d8358-bf7d-42f9-bd77-9f695692a1b4` |
| 25 | `POST /v1/auth/token` | 401 | 16 | `qa-056a747e-9c08-406d-afa1-f4bf7b842120` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5e01717-f6ea-434d-b13d-efa8cd31297b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5e01717-f6ea-434d-b13d-efa8cd31297b
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","displayName":"QA 8e135228664f","password":"****","region":"us"}

--- response: 201 in 437 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5e01717-f6ea-434d-b13d-efa8cd31297b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-8e135228664f
X-Served-Region: us
Content-Length: 181

{"id":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b","handle":"qa-8e135228664f","displayName":"QA 8e135228664f","region":"us","role":"user","createdAt":"2026-12-31T09:35:30.925440923Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bf6310b1-511e-418d-bc42-6482429d6d72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf6310b1-511e-418d-bc42-6482429d6d72
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 109 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf6310b1-511e-418d-bc42-6482429d6d72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-39b0dbd8-0f1a-4a05-a74a-3c5c8c2910e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39b0dbd8-0f1a-4a05-a74a-3c5c8c2910e6
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 100 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-39b0dbd8-0f1a-4a05-a74a-3c5c8c2910e6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-ca952ee4-1775-4e6b-a510-721423d83d04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca952ee4-1775-4e6b-a510-721423d83d04
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 97 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca952ee4-1775-4e6b-a510-721423d83d04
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a4d8e3e0-aaf3-43ad-b334-53b8b03cbbc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4d8e3e0-aaf3-43ad-b334-53b8b03cbbc6
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 107 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4d8e3e0-aaf3-43ad-b334-53b8b03cbbc6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-71e14b5a-bca1-4aec-a19f-cf403e0e4444

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71e14b5a-bca1-4aec-a19f-cf403e0e4444
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 100 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-71e14b5a-bca1-4aec-a19f-cf403e0e4444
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4ff0066b-277f-4e6c-aa22-d3eaeefcad2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ff0066b-277f-4e6c-aa22-d3eaeefcad2f
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 110 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ff0066b-277f-4e6c-aa22-d3eaeefcad2f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-29e9d705-d073-462b-81b3-b246627ed817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29e9d705-d073-462b-81b3-b246627ed817
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 83 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-29e9d705-d073-462b-81b3-b246627ed817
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5233fe48-341f-4c39-837f-671ed1fb7daa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5233fe48-341f-4c39-837f-671ed1fb7daa
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 108 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-5233fe48-341f-4c39-837f-671ed1fb7daa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-9b37650b-d6d9-4234-9e20-ac895baf71c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b37650b-d6d9-4234-9e20-ac895baf71c5
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 95 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b37650b-d6d9-4234-9e20-ac895baf71c5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0f04adbd-9de0-4076-ab9f-792387bf07d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f04adbd-9de0-4076-ab9f-792387bf07d0
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 94 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f04adbd-9de0-4076-ab9f-792387bf07d0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-611c56d2-fdba-4fb4-b790-13278038c995

--- request headers ---
Accept: application/json
Idempotency-Key: qa-be030273db9c480e95f3b447a6c26b8f
X-Correlation-Id: qa-611c56d2-fdba-4fb4-b790-13278038c995
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-611c56d2-fdba-4fb4-b790-13278038c995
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
Location: /v1/credits/purchases/pur_a90f66ac-24ce-45b1-ba97-7901697bc9de
Content-Length: 144

{"id":"pur_a90f66ac-24ce-45b1-ba97-7901697bc9de","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-31T09:35:31.585355033Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e65847ba-e995-4204-835a-9b072bc3cbab

--- request headers ---
Accept: application/json
Idempotency-Key: qa-318bbed6d2254496afa84c540efe72e3
X-Correlation-Id: qa-e65847ba-e995-4204-835a-9b072bc3cbab
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 56 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e65847ba-e995-4204-835a-9b072bc3cbab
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
Location: /v1/credits/purchases/pur_6e244542-90fc-46d3-8402-ababb1299d4c
Content-Length: 144

{"id":"pur_6e244542-90fc-46d3-8402-ababb1299d4c","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-31T09:35:31.589333639Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-094ac51d-5c85-4acd-84fd-b4c231861778

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b5e2599d2a454a3e91212a63c979d61e
X-Correlation-Id: qa-094ac51d-5c85-4acd-84fd-b4c231861778
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 45 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-094ac51d-5c85-4acd-84fd-b4c231861778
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
Location: /v1/credits/purchases/pur_adfcda5e-864e-4852-a40c-7a85d21b9f7d
Content-Length: 144

{"id":"pur_adfcda5e-864e-4852-a40c-7a85d21b9f7d","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-31T09:35:31.585441863Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7b765c60-2820-49a1-a7fe-c0a2406a4e93

--- request headers ---
Accept: application/json
Idempotency-Key: qa-17e55b8241814d4dbb86dd7a1334b297
X-Correlation-Id: qa-7b765c60-2820-49a1-a7fe-c0a2406a4e93
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 62 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b765c60-2820-49a1-a7fe-c0a2406a4e93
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
Location: /v1/credits/purchases/pur_ee180fd0-493e-4e10-a74e-965ab74236ed
Content-Length: 144

{"id":"pur_ee180fd0-493e-4e10-a74e-965ab74236ed","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-31T09:35:31.592347637Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6ed2c577-32cb-44aa-b115-cfc31f58a53f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7d8b85aade724f2ba303142739402df8
X-Correlation-Id: qa-6ed2c577-32cb-44aa-b115-cfc31f58a53f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 79 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ed2c577-32cb-44aa-b115-cfc31f58a53f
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
Location: /v1/credits/purchases/pur_1054d818-fbd5-4a63-891c-b9d3ee16d716
Content-Length: 144

{"id":"pur_1054d818-fbd5-4a63-891c-b9d3ee16d716","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-31T09:35:31.588499907Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-311963bd-b404-4f3e-b1ba-85d967d73320

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bdf23b812d614965b6a70c2fda5e3f08
X-Correlation-Id: qa-311963bd-b404-4f3e-b1ba-85d967d73320
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 79 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-311963bd-b404-4f3e-b1ba-85d967d73320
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
Location: /v1/credits/purchases/pur_d8135ae6-0a83-444e-a987-7d6b7e78f144
Content-Length: 144

{"id":"pur_d8135ae6-0a83-444e-a987-7d6b7e78f144","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-31T09:35:31.594688534Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4b442ad1-950d-4e44-aeaa-a96301f038ef

--- request headers ---
Accept: application/json
Idempotency-Key: qa-692030e1c2e5475d9c2c5a5e443d82f1
X-Correlation-Id: qa-4b442ad1-950d-4e44-aeaa-a96301f038ef
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 51 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b442ad1-950d-4e44-aeaa-a96301f038ef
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
Location: /v1/credits/purchases/pur_08ab40ee-b07d-4e81-83f4-c077d3d71898
Content-Length: 145

{"id":"pur_08ab40ee-b07d-4e81-83f4-c077d3d71898","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-31T09:35:31.596217913Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06058f06-5298-4411-9ebf-cb53efd16e88

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3020883655b849ddbe98d775d714c337
X-Correlation-Id: qa-06058f06-5298-4411-9ebf-cb53efd16e88
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 70 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-06058f06-5298-4411-9ebf-cb53efd16e88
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
Location: /v1/credits/purchases/pur_48ade9b8-c5c0-432d-b1b2-875e812ced7e
Content-Length: 144

{"id":"pur_48ade9b8-c5c0-432d-b1b2-875e812ced7e","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-31T09:35:31.590647719Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a9c87d88-8754-4812-aecc-a59265516fae

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e42cc7e088ea4c20bb32879dabf38582
X-Correlation-Id: qa-a9c87d88-8754-4812-aecc-a59265516fae
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 61 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9c87d88-8754-4812-aecc-a59265516fae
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
Location: /v1/credits/purchases/pur_71343d95-c7f8-4383-8334-9858333a95f8
Content-Length: 144

{"id":"pur_71343d95-c7f8-4383-8334-9858333a95f8","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:31.584112270Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-93cb49ee-9856-478c-9758-d23070055638

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3aa54b639caa466b9fd357eee4ec4471
X-Correlation-Id: qa-93cb49ee-9856-478c-9758-d23070055638
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-93cb49ee-9856-478c-9758-d23070055638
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
Location: /v1/credits/purchases/pur_eb120731-6419-49aa-9033-7b33f389df38
Content-Length: 144

{"id":"pur_eb120731-6419-49aa-9033-7b33f389df38","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-31T09:35:31.593228521Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-b2f97230-8bb6-4a62-b09a-172f6020be2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2f97230-8bb6-4a62-b09a-172f6020be2f
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2f97230-8bb6-4a62-b09a-172f6020be2f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e8a9d25-3d11-4e4d-83b5-9799e7ae190b"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-53b73b35-315f-4cf6-aefc-aeed06623d15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53b73b35-315f-4cf6-aefc-aeed06623d15
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-53b73b35-315f-4cf6-aefc-aeed06623d15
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
Content-Length: 767

{"items":[{"id":"led_683b5a45-9f4c-4fca-99e7-58d05d72fe58","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-31T09:35:30.925449340Z"},{"id":"led_bb6701c8-2c82-4f0f-8705-6216b27a9957","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_71343d95-c7f8-4383-8334-9858333a95f8","createdAt":"2026-12-31T09:35:31.584112270Z"},{"id":"led_ea9d7da5-227d-4cf2-86e9-8c2c53e41ce2","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_a90f66ac-24ce-45b1-ba97-7901697bc9de","createdAt":"2026-12-31T09:35:31.585355033Z"},{"id":"led_bd5dafd3-29cf-41b2-8f1d-fcffd3833a5f","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_adfcda5e-864e-4852-a40c-7a85d21b9f7d","createdAt":"2026-12-31T09:35:31.585441863Z"},{"id":"led_a6e2e8ae-ef93-406f-9141-62e6e9ee1867","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_1054d818-fbd5-4a63-891c-b9d3ee16d716","createdAt":"2026-12-31T09:35:31.588499907Z"},{"id":"led_6dbf9f94-af27-4acb-b17b-6e216c9f6c46","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_6e244542-90fc-46d3-8402-ababb1299d4c","createdAt":"2026-12-31T09:35:31.589333639Z"},{"id":"led_a003ddd4-dec3-42b4-bfc7-15be6ca0eb29","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_48ade9b8-c5c0-432d-b1b2-875e812ced7e","createdAt":"2026-12-31T09:35:31.590647719Z"},{"id":"led_6c694a45-2ee6-41ef-81ec-d5804d026b44","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_ee180fd0-493e-4e10-a74e-965ab74236ed","createdAt":"2026-12-31T09:35:31.592347637Z"},{"id":"led_88b3d46f-3a48-4cf5-853c-ec1b78ff5e10","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_eb120731-6419-49aa-9033-7b33f389df38","createdAt":"2026-12-31T09:35:31.593228521Z"},{"id":"led_9df40382-6811-4516-a34b-73ea5c4cfc98","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_d8135ae6-0a83-444e-a987-7d6b7e78f144","createdAt":"2026-12-31T09:35:31.594688534Z"},{"id":"led_fa5ed627-dfa7-4274-8dae-9ca4968d7f8f","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_08ab40ee-b07d-4e81-83f4-c077d3d71898","createdAt":"2026-12-31T09:35:31.596217913Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b8d8358-bf7d-42f9-bd77-9f695692a1b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b8d8358-bf7d-42f9-bd77-9f695692a1b4
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b8d8358-bf7d-42f9-bd77-9f695692a1b4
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
correlation: qa-056a747e-9c08-406d-afa1-f4bf7b842120

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-056a747e-9c08-406d-afa1-f4bf7b842120
Content-Type: application/json

--- request body ---
{"handle":"qa-8e135228664f","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-056a747e-9c08-406d-afa1-f4bf7b842120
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-056a747e-9c08-406d-afa1-f4bf7b842120"}
```
