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
| 1 | `POST /v1/accounts` | 201 | 526 | `qa-6da93045-b088-4cac-8ee8-cceb0ba08cd6` |
| 6 | `POST /v1/auth/token` | 200 | 67 | `qa-a29ece13-ae55-4986-b1ea-82748159da07` |
| 4 | `POST /v1/auth/token` | 200 | 91 | `qa-505ea497-1b64-4896-9af3-6e46dbb2e672` |
| 3 | `POST /v1/auth/token` | 200 | 97 | `qa-ac538bd5-f95a-4ac4-b45c-82082f776ea3` |
| 9 | `POST /v1/auth/token` | 200 | 74 | `qa-0c796779-5c4b-4cb4-9e8e-1ebdfd865a97` |
| 2 | `POST /v1/auth/token` | 200 | 111 | `qa-ba2ad154-6a29-4cc0-8338-b6f9c4d5411e` |
| 7 | `POST /v1/auth/token` | 200 | 97 | `qa-8e30ddc5-762f-45da-995e-b34f1675e46b` |
| 5 | `POST /v1/auth/token` | 200 | 111 | `qa-6abf6276-fccf-46df-9062-e3d95587ce6e` |
| 10 | `POST /v1/auth/token` | 200 | 82 | `qa-5e51c351-f6b6-4bca-a6e7-d2b3154ca237` |
| 11 | `POST /v1/auth/token` | 200 | 73 | `qa-e84d7bb1-f77b-488f-9558-2e0f2f49c83f` |
| 8 | `POST /v1/auth/token` | 200 | 118 | `qa-94b07330-b448-4ee6-8fa3-b71641a6cb92` |
| 19 | `POST /v1/credits/purchases` | 201 | 68 | `qa-10296a17-19a3-4ed1-b546-88530ed2d37d` |
| 14 | `POST /v1/credits/purchases` | 201 | 88 | `qa-14332212-2b4a-40c9-be52-fbdd9c58c2cd` |
| 20 | `POST /v1/credits/purchases` | 201 | 63 | `qa-f3666044-d2b1-4f8f-bb78-57e917117470` |
| 16 | `POST /v1/credits/purchases` | 201 | 90 | `qa-b14e5c39-ef1e-42a2-ac7f-d95bf60394a8` |
| 21 | `POST /v1/credits/purchases` | 201 | 62 | `qa-e3193ddf-ae20-4c83-a4ff-3f4fae9fc0c8` |
| 12 | `POST /v1/credits/purchases` | 201 | 97 | `qa-910a240c-5d44-4151-8294-a86ab9a418ac` |
| 17 | `POST /v1/credits/purchases` | 201 | 89 | `qa-9e1f3ed4-1862-4158-a71e-8bd33816a750` |
| 13 | `POST /v1/credits/purchases` | 201 | 100 | `qa-32e9878e-05fa-4012-97cf-8da716ffb16c` |
| 18 | `POST /v1/credits/purchases` | 201 | 88 | `qa-ed75c004-2b87-4616-9fa6-fdc3d872f7be` |
| 15 | `POST /v1/credits/purchases` | 201 | 101 | `qa-ec5e151e-3e15-4d59-bb58-cb343b6a978e` |
| 22 | `POST /v1/auth/token` | 200 | 46 | `qa-b54ce604-18e0-4817-902e-1ed314796f07` |
| 23 | `GET /v1/credits/ledger` | 200 | 29 | `qa-ac3229a0-9f06-45c1-a335-50bf8fd3e4d6` |
| 24 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-99addb4f-1ecb-42c2-84d1-c6b829e5233c` |
| 25 | `POST /v1/auth/token` | 401 | 16 | `qa-4ef19769-2f59-4330-9cda-4b3300874f61` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6da93045-b088-4cac-8ee8-cceb0ba08cd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6da93045-b088-4cac-8ee8-cceb0ba08cd6
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","displayName":"QA 16c90b14468a","password":"****","region":"us"}

--- response: 201 in 526 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6da93045-b088-4cac-8ee8-cceb0ba08cd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-16c90b14468a
X-Served-Region: us
Content-Length: 181

{"id":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b","handle":"qa-16c90b14468a","displayName":"QA 16c90b14468a","region":"us","role":"user","createdAt":"2027-01-02T09:19:41.108525887Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a29ece13-ae55-4986-b1ea-82748159da07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a29ece13-ae55-4986-b1ea-82748159da07
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 67 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a29ece13-ae55-4986-b1ea-82748159da07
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-505ea497-1b64-4896-9af3-6e46dbb2e672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-505ea497-1b64-4896-9af3-6e46dbb2e672
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 91 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-505ea497-1b64-4896-9af3-6e46dbb2e672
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ac538bd5-f95a-4ac4-b45c-82082f776ea3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac538bd5-f95a-4ac4-b45c-82082f776ea3
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 97 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac538bd5-f95a-4ac4-b45c-82082f776ea3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-0c796779-5c4b-4cb4-9e8e-1ebdfd865a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c796779-5c4b-4cb4-9e8e-1ebdfd865a97
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 74 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c796779-5c4b-4cb4-9e8e-1ebdfd865a97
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ba2ad154-6a29-4cc0-8338-b6f9c4d5411e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba2ad154-6a29-4cc0-8338-b6f9c4d5411e
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 111 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba2ad154-6a29-4cc0-8338-b6f9c4d5411e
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-8e30ddc5-762f-45da-995e-b34f1675e46b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e30ddc5-762f-45da-995e-b34f1675e46b
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 97 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e30ddc5-762f-45da-995e-b34f1675e46b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6abf6276-fccf-46df-9062-e3d95587ce6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6abf6276-fccf-46df-9062-e3d95587ce6e
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 111 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6abf6276-fccf-46df-9062-e3d95587ce6e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-5e51c351-f6b6-4bca-a6e7-d2b3154ca237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e51c351-f6b6-4bca-a6e7-d2b3154ca237
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 82 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e51c351-f6b6-4bca-a6e7-d2b3154ca237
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-e84d7bb1-f77b-488f-9558-2e0f2f49c83f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e84d7bb1-f77b-488f-9558-2e0f2f49c83f
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 73 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e84d7bb1-f77b-488f-9558-2e0f2f49c83f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-94b07330-b448-4ee6-8fa3-b71641a6cb92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94b07330-b448-4ee6-8fa3-b71641a6cb92
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 118 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-94b07330-b448-4ee6-8fa3-b71641a6cb92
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 19. POST /v1/credits/purchases

```text
#19 POST http://localhost:7070/v1/credits/purchases
correlation: qa-10296a17-19a3-4ed1-b546-88530ed2d37d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ff7bd98d11024dd2b156cf2b451108ed
X-Correlation-Id: qa-10296a17-19a3-4ed1-b546-88530ed2d37d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 68 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-10296a17-19a3-4ed1-b546-88530ed2d37d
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
Location: /v1/credits/purchases/pur_428c998c-6de9-4118-b42b-fb55a6c53d78
Content-Length: 144

{"id":"pur_428c998c-6de9-4118-b42b-fb55a6c53d78","packId":"pack-10","credits":10,"balanceAfter":75,"createdAt":"2027-01-02T09:19:41.815802917Z"}
```

## 14. POST /v1/credits/purchases

```text
#14 POST http://localhost:7070/v1/credits/purchases
correlation: qa-14332212-2b4a-40c9-be52-fbdd9c58c2cd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-84bd8ee79ecc4c42b2f980cc67b7680b
X-Correlation-Id: qa-14332212-2b4a-40c9-be52-fbdd9c58c2cd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 88 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-14332212-2b4a-40c9-be52-fbdd9c58c2cd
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
Location: /v1/credits/purchases/pur_4f671f5b-e3ea-4be0-8a99-b290f87338cd
Content-Length: 144

{"id":"pur_4f671f5b-e3ea-4be0-8a99-b290f87338cd","packId":"pack-10","credits":10,"balanceAfter":35,"createdAt":"2027-01-02T09:19:41.809600226Z"}
```

## 20. POST /v1/credits/purchases

```text
#20 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f3666044-d2b1-4f8f-bb78-57e917117470

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6d5c9fdfe6f9414b9367df4963826c27
X-Correlation-Id: qa-f3666044-d2b1-4f8f-bb78-57e917117470
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 63 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3666044-d2b1-4f8f-bb78-57e917117470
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
Location: /v1/credits/purchases/pur_855fc246-b072-4814-b6a2-221eb8d67296
Content-Length: 144

{"id":"pur_855fc246-b072-4814-b6a2-221eb8d67296","packId":"pack-10","credits":10,"balanceAfter":45,"createdAt":"2027-01-02T09:19:41.809770928Z"}
```

## 16. POST /v1/credits/purchases

```text
#16 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b14e5c39-ef1e-42a2-ac7f-d95bf60394a8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0ee85b70121846b2805abd4647f35060
X-Correlation-Id: qa-b14e5c39-ef1e-42a2-ac7f-d95bf60394a8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 90 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b14e5c39-ef1e-42a2-ac7f-d95bf60394a8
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
Location: /v1/credits/purchases/pur_b1d8485d-9165-47ff-87fb-7f39be1de8d4
Content-Length: 144

{"id":"pur_b1d8485d-9165-47ff-87fb-7f39be1de8d4","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:41.806319656Z"}
```

## 21. POST /v1/credits/purchases

```text
#21 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e3193ddf-ae20-4c83-a4ff-3f4fae9fc0c8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2ec46e443fd04d4f97e063b05681d68b
X-Correlation-Id: qa-e3193ddf-ae20-4c83-a4ff-3f4fae9fc0c8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 62 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3193ddf-ae20-4c83-a4ff-3f4fae9fc0c8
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
Location: /v1/credits/purchases/pur_f8e21d88-5556-43e2-8d58-c39d1d855747
Content-Length: 144

{"id":"pur_f8e21d88-5556-43e2-8d58-c39d1d855747","packId":"pack-10","credits":10,"balanceAfter":95,"createdAt":"2027-01-02T09:19:41.818781097Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-910a240c-5d44-4151-8294-a86ab9a418ac

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9003d9f10be4417499dce12b40a8f07a
X-Correlation-Id: qa-910a240c-5d44-4151-8294-a86ab9a418ac
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 97 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-910a240c-5d44-4151-8294-a86ab9a418ac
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
Location: /v1/credits/purchases/pur_712934d3-a12e-4e82-aec2-f21be7a81958
Content-Length: 144

{"id":"pur_712934d3-a12e-4e82-aec2-f21be7a81958","packId":"pack-10","credits":10,"balanceAfter":65,"createdAt":"2027-01-02T09:19:41.812830420Z"}
```

## 17. POST /v1/credits/purchases

```text
#17 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9e1f3ed4-1862-4158-a71e-8bd33816a750

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f164a15d80834bf2ac43865c5c1d9b3c
X-Correlation-Id: qa-9e1f3ed4-1862-4158-a71e-8bd33816a750
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 89 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e1f3ed4-1862-4158-a71e-8bd33816a750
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
Location: /v1/credits/purchases/pur_daad9331-0124-495f-aa51-d784c227a950
Content-Length: 145

{"id":"pur_daad9331-0124-495f-aa51-d784c227a950","packId":"pack-10","credits":10,"balanceAfter":105,"createdAt":"2027-01-02T09:19:41.819493452Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-32e9878e-05fa-4012-97cf-8da716ffb16c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b867a3e172b04b31b1a113e281d0c5ca
X-Correlation-Id: qa-32e9878e-05fa-4012-97cf-8da716ffb16c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 100 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-32e9878e-05fa-4012-97cf-8da716ffb16c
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
Location: /v1/credits/purchases/pur_892b8cac-8d5b-43a1-8d87-3b6137cb5d3c
Content-Length: 144

{"id":"pur_892b8cac-8d5b-43a1-8d87-3b6137cb5d3c","packId":"pack-10","credits":10,"balanceAfter":85,"createdAt":"2027-01-02T09:19:41.817179082Z"}
```

## 18. POST /v1/credits/purchases

```text
#18 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ed75c004-2b87-4616-9fa6-fdc3d872f7be

--- request headers ---
Accept: application/json
Idempotency-Key: qa-80587293918848a1ad02d732936aa019
X-Correlation-Id: qa-ed75c004-2b87-4616-9fa6-fdc3d872f7be
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 88 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed75c004-2b87-4616-9fa6-fdc3d872f7be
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
Location: /v1/credits/purchases/pur_05b5467f-fd5c-4c60-b612-953574e456ee
Content-Length: 144

{"id":"pur_05b5467f-fd5c-4c60-b612-953574e456ee","packId":"pack-10","credits":10,"balanceAfter":25,"createdAt":"2027-01-02T09:19:41.808848305Z"}
```

## 15. POST /v1/credits/purchases

```text
#15 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ec5e151e-3e15-4d59-bb58-cb343b6a978e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a01903c4d0d8403b8700f8e8b52a5d25
X-Correlation-Id: qa-ec5e151e-3e15-4d59-bb58-cb343b6a978e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 101 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec5e151e-3e15-4d59-bb58-cb343b6a978e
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
Location: /v1/credits/purchases/pur_8b7d6dd2-971c-44a9-ac1a-ab91c163ea34
Content-Length: 144

{"id":"pur_8b7d6dd2-971c-44a9-ac1a-ab91c163ea34","packId":"pack-10","credits":10,"balanceAfter":55,"createdAt":"2027-01-02T09:19:41.810619912Z"}
```

## 22. POST /v1/auth/token

```text
#22 POST http://localhost:7070/v1/auth/token
correlation: qa-b54ce604-18e0-4817-902e-1ed314796f07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b54ce604-18e0-4817-902e-1ed314796f07
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b54ce604-18e0-4817-902e-1ed314796f07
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3979a19e-86b0-4f03-95b6-9988d9fc795b"}
```

## 23. GET /v1/credits/ledger

```text
#23 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ac3229a0-9f06-45c1-a335-50bf8fd3e4d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac3229a0-9f06-45c1-a335-50bf8fd3e4d6
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac3229a0-9f06-45c1-a335-50bf8fd3e4d6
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
Content-Length: 759

{"items":[{"id":"led_adbddb5f-885b-4693-9815-158381a9a09e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-02T09:19:41.108540394Z"},{"id":"led_2c3411ff-5ea0-4c4f-8afa-b401e6bd6f24","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_b1d8485d-9165-47ff-87fb-7f39be1de8d4","createdAt":"2027-01-02T09:19:41.806319656Z"},{"id":"led_a736e6f6-8ad2-4cd4-a1ce-519e565e786c","type":"purchase","amount":10,"balanceAfter":25,"reference":"pur_05b5467f-fd5c-4c60-b612-953574e456ee","createdAt":"2027-01-02T09:19:41.808848305Z"},{"id":"led_188dd300-bf38-44bf-a548-182c3b5da0e4","type":"purchase","amount":10,"balanceAfter":35,"reference":"pur_4f671f5b-e3ea-4be0-8a99-b290f87338cd","createdAt":"2027-01-02T09:19:41.809600226Z"},{"id":"led_e0d321c7-d97e-49ce-8682-b528cab605c3","type":"purchase","amount":10,"balanceAfter":45,"reference":"pur_855fc246-b072-4814-b6a2-221eb8d67296","createdAt":"2027-01-02T09:19:41.809770928Z"},{"id":"led_0245b543-8777-414e-89f8-beedaadee024","type":"purchase","amount":10,"balanceAfter":55,"reference":"pur_8b7d6dd2-971c-44a9-ac1a-ab91c163ea34","createdAt":"2027-01-02T09:19:41.810619912Z"},{"id":"led_6d209c88-6b2e-4046-b438-29a7cb2e8451","type":"purchase","amount":10,"balanceAfter":65,"reference":"pur_712934d3-a12e-4e82-aec2-f21be7a81958","createdAt":"2027-01-02T09:19:41.812830420Z"},{"id":"led_8e824cb5-70ca-49b0-bb61-8bc1044bae47","type":"purchase","amount":10,"balanceAfter":75,"reference":"pur_428c998c-6de9-4118-b42b-fb55a6c53d78","createdAt":"2027-01-02T09:19:41.815802917Z"},{"id":"led_0724ece5-50bc-4912-a43f-0993f3e67d4f","type":"purchase","amount":10,"balanceAfter":85,"reference":"pur_892b8cac-8d5b-43a1-8d87-3b6137cb5d3c","createdAt":"2027-01-02T09:19:41.817179082Z"},{"id":"led_fedf56a3-9d17-4e5e-82bb-0aab3ffbe7b3","type":"purchase","amount":10,"balanceAfter":95,"reference":"pur_f8e21d88-5556-43e2-8d58-c39d1d855747","createdAt":"2027-01-02T09:19:41.818781097Z"},{"id":"led_12a9b13c-e4c8-4bd4-aeaa-28c478032494","type":"purchase","amount":10,"balanceAfter":105,"reference":"pur_daad9331-0124-495f-aa51-d784c227a950","createdAt":"2027-01-02T09:19:41.819493452Z"}],"total":11,"balance":105}
```

## 24. DELETE /v1/accounts/me

```text
#24 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-99addb4f-1ecb-42c2-84d1-c6b829e5233c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99addb4f-1ecb-42c2-84d1-c6b829e5233c
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-99addb4f-1ecb-42c2-84d1-c6b829e5233c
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
correlation: qa-4ef19769-2f59-4330-9cda-4b3300874f61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ef19769-2f59-4330-9cda-4b3300874f61
Content-Type: application/json

--- request body ---
{"handle":"qa-16c90b14468a","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ef19769-2f59-4330-9cda-4b3300874f61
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4ef19769-2f59-4330-9cda-4b3300874f61"}
```
