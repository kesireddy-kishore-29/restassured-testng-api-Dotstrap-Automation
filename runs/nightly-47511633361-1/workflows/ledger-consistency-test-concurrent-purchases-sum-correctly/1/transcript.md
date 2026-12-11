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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-fc259468-f7a9-439b-a605-6f465f36b97a` |
| 2 | `POST /v1/auth/token` | 200 | 25 | `qa-c9d54d07-7e67-4eed-9f14-5ec422df8e8e` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-ed852fdb-5f94-4e71-9804-b50d96d26fb6` |
| 10 | `POST /v1/auth/token` | 200 | 28 | `qa-c4c6c413-4c98-483a-9909-96413d997ec2` |
| 8 | `POST /v1/auth/token` | 200 | 37 | `qa-f314f2cb-e1f8-42e0-bb7f-3f320be135de` |
| 11 | `POST /v1/auth/token` | 200 | 30 | `qa-ade91d2a-295f-4ea0-9e36-634a4975b7f3` |
| 5 | `POST /v1/auth/token` | 200 | 42 | `qa-85b3fe98-7bb4-482e-b336-20bf2bba0f4f` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-0dc80706-19cd-42f5-851e-84bfecba0fb9` |
| 7 | `POST /v1/auth/token` | 200 | 56 | `qa-7369ffa9-6dc7-4e44-81fe-0ec8d035090c` |
| 9 | `POST /v1/auth/token` | 200 | 37 | `qa-6290e7a2-5122-4d6c-b3e5-bbfe03a0f93f` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-5351fd63-8fe0-481b-b8dd-5dd95bf8fc89` |
| 14 | `POST /v1/credits/purchases` | 201 | 27 | `qa-6f6ef17d-e39d-412d-a0cf-84873c2a79fc` |
| 18 | `POST /v1/credits/purchases` | 201 | 17 | `qa-dec46f12-24c3-444a-ba8b-d88b2e00c48b` |
| 19 | `POST /v1/credits/purchases` | 201 | 10 | `qa-eb35c393-f2a7-464e-b286-2bcffb1365ba` |
| 13 | `POST /v1/credits/purchases` | 201 | 29 | `qa-2b617e77-177f-4c9c-af5c-e00db36f1767` |
| 16 | `POST /v1/credits/purchases` | 201 | 25 | `qa-c4e90427-e320-4d76-8a61-2b9ddc359841` |
| 17 | `POST /v1/credits/purchases` | 201 | 24 | `qa-31f0627d-ff20-4880-9103-99b450911e6c` |
| 12 | `POST /v1/credits/purchases` | 201 | 47 | `qa-5d372f31-0135-4609-941b-c3de2416346d` |
| 15 | `POST /v1/credits/purchases` | 201 | 39 | `qa-55165e98-c3c9-409d-8728-e2e4129950a6` |
| 21 | `POST /v1/credits/purchases` | 201 | 19 | `qa-8d6bba2f-cd0a-42dd-ac84-54f2fcf2eedf` |
| 20 | `POST /v1/credits/purchases` | 201 | 24 | `qa-65301acf-6199-496e-9311-51ef0cda1064` |
| 22 | `POST /v1/auth/token` | 200 | 10 | `qa-34c9a42a-0d53-49e1-a26a-f9952158e4bf` |
| 23 | `GET /v1/credits/ledger` | 200 | 13 | `qa-bb143ddf-511e-48d8-ab5e-bf43cec729c9` |
| 24 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b4ea7d51-bb36-401b-a09f-0dcc12156ec7` |
| 25 | `POST /v1/auth/token` | 401 | 26 | `qa-b0540ea3-0e61-4395-babc-ac7c53addc22` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fc259468-f7a9-439b-a605-6f465f36b97a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc259468-f7a9-439b-a605-6f465f36b97a
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","displayName":"QA 610a8093d893","password":"****","region":"us"}

--- response: 201 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc259468-f7a9-439b-a605-6f465f36b97a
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
Location: /v1/accounts/qa-610a8093d893
X-Served-Region: us
Content-Length: 181

{"id":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2","handle":"qa-610a8093d893","displayName":"QA 610a8093d893","region":"us","role":"user","createdAt":"2026-12-05T10:53:38.118522121Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c9d54d07-7e67-4eed-9f14-5ec422df8e8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9d54d07-7e67-4eed-9f14-5ec422df8e8e
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9d54d07-7e67-4eed-9f14-5ec422df8e8e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ed852fdb-5f94-4e71-9804-b50d96d26fb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed852fdb-5f94-4e71-9804-b50d96d26fb6
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed852fdb-5f94-4e71-9804-b50d96d26fb6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c4c6c413-4c98-483a-9909-96413d997ec2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4c6c413-4c98-483a-9909-96413d997ec2
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4c6c413-4c98-483a-9909-96413d997ec2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-f314f2cb-e1f8-42e0-bb7f-3f320be135de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f314f2cb-e1f8-42e0-bb7f-3f320be135de
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-f314f2cb-e1f8-42e0-bb7f-3f320be135de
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-ade91d2a-295f-4ea0-9e36-634a4975b7f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ade91d2a-295f-4ea0-9e36-634a4975b7f3
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-ade91d2a-295f-4ea0-9e36-634a4975b7f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-85b3fe98-7bb4-482e-b336-20bf2bba0f4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85b3fe98-7bb4-482e-b336-20bf2bba0f4f
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 42 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-85b3fe98-7bb4-482e-b336-20bf2bba0f4f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0dc80706-19cd-42f5-851e-84bfecba0fb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0dc80706-19cd-42f5-851e-84bfecba0fb9
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 54 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-0dc80706-19cd-42f5-851e-84bfecba0fb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-7369ffa9-6dc7-4e44-81fe-0ec8d035090c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7369ffa9-6dc7-4e44-81fe-0ec8d035090c
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 56 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-7369ffa9-6dc7-4e44-81fe-0ec8d035090c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-6290e7a2-5122-4d6c-b3e5-bbfe03a0f93f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6290e7a2-5122-4d6c-b3e5-bbfe03a0f93f
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-6290e7a2-5122-4d6c-b3e5-bbfe03a0f93f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5351fd63-8fe0-481b-b8dd-5dd95bf8fc89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5351fd63-8fe0-481b-b8dd-5dd95bf8fc89
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 54 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5351fd63-8fe0-481b-b8dd-5dd95bf8fc89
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6f6ef17d-e39d-412d-a0cf-84873c2a79fc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-61ade73c374d4873966972865639a036
X-Correlation-Id: qa-6f6ef17d-e39d-412d-a0cf-84873c2a79fc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f6ef17d-e39d-412d-a0cf-84873c2a79fc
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
Location: /v1/credits/purchases/pur_4f0ced11-26ae-4410-b602-60411fc93592
Content-Length: 144

{"id":"pur_4f0ced11-26ae-4410-b602-60411fc93592","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2026-12-05T10:53:38.259923971Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dec46f12-24c3-444a-ba8b-d88b2e00c48b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e23642092c244d1087bbb59143db2112
X-Correlation-Id: qa-dec46f12-24c3-444a-ba8b-d88b2e00c48b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-dec46f12-24c3-444a-ba8b-d88b2e00c48b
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
Location: /v1/credits/purchases/pur_0a58ed07-280c-483d-accf-b15fb6004f4e
Content-Length: 144

{"id":"pur_0a58ed07-280c-483d-accf-b15fb6004f4e","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2026-12-05T10:53:38.257894579Z"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-eb35c393-f2a7-464e-b286-2bcffb1365ba

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f14b5f40d9e346c5a5766330ab1a8c50
X-Correlation-Id: qa-eb35c393-f2a7-464e-b286-2bcffb1365ba
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb35c393-f2a7-464e-b286-2bcffb1365ba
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
Location: /v1/credits/purchases/pur_cce06c25-021d-4471-871f-6f85a4efed27
Content-Length: 144

{"id":"pur_cce06c25-021d-4471-871f-6f85a4efed27","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:38.257441113Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2b617e77-177f-4c9c-af5c-e00db36f1767

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7303616c8b5a49eaa7927521ca25c3bf
X-Correlation-Id: qa-2b617e77-177f-4c9c-af5c-e00db36f1767
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b617e77-177f-4c9c-af5c-e00db36f1767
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
Location: /v1/credits/purchases/pur_1ee8b080-f442-4324-8e8b-1cc3561cc60e
Content-Length: 144

{"id":"pur_1ee8b080-f442-4324-8e8b-1cc3561cc60e","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2026-12-05T10:53:38.262231181Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c4e90427-e320-4d76-8a61-2b9ddc359841

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8bdfb9ba4beb440e9c5f24d35cdb8f81
X-Correlation-Id: qa-c4e90427-e320-4d76-8a61-2b9ddc359841
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4e90427-e320-4d76-8a61-2b9ddc359841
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
Location: /v1/credits/purchases/pur_bfb2b984-22e5-4bab-926b-b1e31dd997c1
Content-Length: 144

{"id":"pur_bfb2b984-22e5-4bab-926b-b1e31dd997c1","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2026-12-05T10:53:38.260932122Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-31f0627d-ff20-4880-9103-99b450911e6c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5a81cc00b86c4b84b8ff1c65222fb3a3
X-Correlation-Id: qa-31f0627d-ff20-4880-9103-99b450911e6c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-31f0627d-ff20-4880-9103-99b450911e6c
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
Location: /v1/credits/purchases/pur_19d2a7fb-781c-4344-83bc-9e50e0ec1596
Content-Length: 144

{"id":"pur_19d2a7fb-781c-4344-83bc-9e50e0ec1596","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2026-12-05T10:53:38.262673771Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5d372f31-0135-4609-941b-c3de2416346d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4a8932a2b6114889836851659e58a577
X-Correlation-Id: qa-5d372f31-0135-4609-941b-c3de2416346d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d372f31-0135-4609-941b-c3de2416346d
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
Location: /v1/credits/purchases/pur_85083418-521b-4274-ac1a-06b0cdd869f9
Content-Length: 144

{"id":"pur_85083418-521b-4274-ac1a-06b0cdd869f9","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2026-12-05T10:53:38.267995622Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-55165e98-c3c9-409d-8728-e2e4129950a6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4946a20b47874e8e988c51aa4d028cb5
X-Correlation-Id: qa-55165e98-c3c9-409d-8728-e2e4129950a6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-55165e98-c3c9-409d-8728-e2e4129950a6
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
Location: /v1/credits/purchases/pur_75c655c6-6732-44e4-b052-da5b2d87b1d8
Content-Length: 144

{"id":"pur_75c655c6-6732-44e4-b052-da5b2d87b1d8","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2026-12-05T10:53:38.267656283Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8d6bba2f-cd0a-42dd-ac84-54f2fcf2eedf

--- request headers ---
Accept: application/json
Idempotency-Key: qa-86ea6b55c9eb4229901e521268cba829
X-Correlation-Id: qa-8d6bba2f-cd0a-42dd-ac84-54f2fcf2eedf
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d6bba2f-cd0a-42dd-ac84-54f2fcf2eedf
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
Location: /v1/credits/purchases/pur_2185827f-2efe-445f-a152-1aa2d2b97592
Content-Length: 144

{"id":"pur_2185827f-2efe-445f-a152-1aa2d2b97592","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2026-12-05T10:53:38.271204006Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-65301acf-6199-496e-9311-51ef0cda1064

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d965ced3b5734cc3a0240bc4cdedb091
X-Correlation-Id: qa-65301acf-6199-496e-9311-51ef0cda1064
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-65301acf-6199-496e-9311-51ef0cda1064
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
Location: /v1/credits/purchases/pur_f8938b2e-0e52-433b-b077-22a0e1483089
Content-Length: 145

{"id":"pur_f8938b2e-0e52-433b-b077-22a0e1483089","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2026-12-05T10:53:38.278371558Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-34c9a42a-0d53-49e1-a26a-f9952158e4bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34c9a42a-0d53-49e1-a26a-f9952158e4bf
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-34c9a42a-0d53-49e1-a26a-f9952158e4bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a909ca02-5587-4e3a-bfc6-54da145d31b2"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-bb143ddf-511e-48d8-ab5e-bf43cec729c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb143ddf-511e-48d8-ab5e-bf43cec729c9
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb143ddf-511e-48d8-ab5e-bf43cec729c9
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
Content-Length: 760

{"items":[{"id":"led_dd00cc2c-d86c-4157-bc3e-eabb4d2075f4","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-05T10:53:38.118534079Z"},{"id":"led_145c95cb-cb3d-4ab6-a573-814b80706a6d","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_cce06c25-021d-4471-871f-6f85a4efed27","createdAt":"2026-12-05T10:53:38.257441113Z"},{"id":"led_891ca877-81c8-4707-844a-e9d28ec018d3","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_0a58ed07-280c-483d-accf-b15fb6004f4e","createdAt":"2026-12-05T10:53:38.257894579Z"},{"id":"led_e0affcd7-2526-4cda-a46a-41efb117170c","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_4f0ced11-26ae-4410-b602-60411fc93592","createdAt":"2026-12-05T10:53:38.259923971Z"},{"id":"led_9576de75-4857-4902-b745-ba7efbf83025","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_bfb2b984-22e5-4bab-926b-b1e31dd997c1","createdAt":"2026-12-05T10:53:38.260932122Z"},{"id":"led_9d627956-5c84-4c3b-8394-e624eb864832","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_1ee8b080-f442-4324-8e8b-1cc3561cc60e","createdAt":"2026-12-05T10:53:38.262231181Z"},{"id":"led_a74d0803-2483-4ae2-bd9e-a9f4b1d3c136","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_19d2a7fb-781c-4344-83bc-9e50e0ec1596","createdAt":"2026-12-05T10:53:38.262673771Z"},{"id":"led_981225ac-ea0a-430c-9744-c2806f3d4459","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_75c655c6-6732-44e4-b052-da5b2d87b1d8","createdAt":"2026-12-05T10:53:38.267656283Z"},{"id":"led_68d0b2fe-c2ab-45c9-adee-4676ae6cf4b8","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_85083418-521b-4274-ac1a-06b0cdd869f9","createdAt":"2026-12-05T10:53:38.267995622Z"},{"id":"led_33411dc5-9e2c-413d-9c00-934774302585","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_2185827f-2efe-445f-a152-1aa2d2b97592","createdAt":"2026-12-05T10:53:38.271204006Z"},{"id":"led_24e93d0f-a8eb-464a-9dd5-b5f6ac947761","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_f8938b2e-0e52-433b-b077-22a0e1483089","createdAt":"2026-12-05T10:53:38.278371558Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4ea7d51-bb36-401b-a09f-0dcc12156ec7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ea7d51-bb36-401b-a09f-0dcc12156ec7
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4ea7d51-bb36-401b-a09f-0dcc12156ec7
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
correlation: qa-b0540ea3-0e61-4395-babc-ac7c53addc22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0540ea3-0e61-4395-babc-ac7c53addc22
Content-Type: application/json

--- request body ---
{"handle":"qa-610a8093d893","password":"****"}

--- response: 401 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0540ea3-0e61-4395-babc-ac7c53addc22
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0540ea3-0e61-4395-babc-ac7c53addc22"}
```
