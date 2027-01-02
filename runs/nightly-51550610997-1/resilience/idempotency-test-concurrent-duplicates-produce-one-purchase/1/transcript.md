# Transcript: Six concurrent duplicates: one purchase, five replays, one charge

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#concurrentDuplicatesProduceOnePurchase` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 17 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 372 | `qa-ed4cdaed-0905-4bf0-a02f-4d471aa037ce` |
| 5 | `POST /v1/auth/token` | 200 | 47 | `qa-098811c2-221e-4ec6-a310-ddc5418a23fe` |
| 3 | `POST /v1/auth/token` | 200 | 57 | `qa-5cc29fc4-fb3c-475f-a24e-07f09baba04e` |
| 4 | `POST /v1/auth/token` | 200 | 57 | `qa-560b2f12-075d-4888-93e9-b12ea0e626ea` |
| 2 | `POST /v1/auth/token` | 200 | 83 | `qa-13b4437e-23e4-466b-a184-264e2206a8fc` |
| 7 | `POST /v1/auth/token` | 200 | 66 | `qa-07ede940-a819-4e46-a0c0-f806af32981d` |
| 6 | `POST /v1/auth/token` | 200 | 75 | `qa-490a7f25-27ba-479e-a509-c24851c19028` |
| 11 | `POST /v1/credits/purchases` | 200 | 63 | `qa-815943be-1066-40d6-906e-2d8efe02d21d` |
| 10 | `POST /v1/credits/purchases` | 200 | 65 | `qa-1e8b98d2-cec3-42cb-8d85-2419e37e93f7` |
| 12 | `POST /v1/credits/purchases` | 200 | 62 | `qa-29263323-1bf5-4c59-80df-7e0f9c5026ec` |
| 13 | `POST /v1/credits/purchases` | 200 | 65 | `qa-f61672e0-6aeb-4955-b1b5-074f9556b24a` |
| 9 | `POST /v1/credits/purchases` | 200 | 72 | `qa-575cda52-8d56-4ee3-b599-055b5a4c98a4` |
| 8 | `POST /v1/credits/purchases` | 201 | 82 | `qa-a880871a-c567-4f18-b87a-71043f929189` |
| 14 | `POST /v1/auth/token` | 200 | 10 | `qa-ea280e60-b98a-4bf9-bb6a-5b0fc7b7d505` |
| 15 | `GET /v1/credits/balance` | 200 | 7 | `qa-871bcdc2-9415-427c-a75b-992087ea27c5` |
| 16 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-29e2929a-bf9b-418b-85b5-e4a1044836d3` |
| 17 | `POST /v1/auth/token` | 401 | 7 | `qa-bd2172b2-916f-4573-a5c7-8f90e2d3fb1b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ed4cdaed-0905-4bf0-a02f-4d471aa037ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed4cdaed-0905-4bf0-a02f-4d471aa037ce
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","displayName":"QA b921e2ca7ffc","password":"****","region":"eu"}

--- response: 201 in 372 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed4cdaed-0905-4bf0-a02f-4d471aa037ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-b921e2ca7ffc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a","handle":"qa-b921e2ca7ffc","displayName":"QA b921e2ca7ffc","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.945818279Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-098811c2-221e-4ec6-a310-ddc5418a23fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-098811c2-221e-4ec6-a310-ddc5418a23fe
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-098811c2-221e-4ec6-a310-ddc5418a23fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5cc29fc4-fb3c-475f-a24e-07f09baba04e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cc29fc4-fb3c-475f-a24e-07f09baba04e
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 200 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cc29fc4-fb3c-475f-a24e-07f09baba04e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-560b2f12-075d-4888-93e9-b12ea0e626ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560b2f12-075d-4888-93e9-b12ea0e626ea
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 200 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-560b2f12-075d-4888-93e9-b12ea0e626ea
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-13b4437e-23e4-466b-a184-264e2206a8fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13b4437e-23e4-466b-a184-264e2206a8fc
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 200 in 83 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-13b4437e-23e4-466b-a184-264e2206a8fc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-07ede940-a819-4e46-a0c0-f806af32981d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ede940-a819-4e46-a0c0-f806af32981d
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 200 in 66 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-07ede940-a819-4e46-a0c0-f806af32981d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-490a7f25-27ba-479e-a509-c24851c19028

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-490a7f25-27ba-479e-a509-c24851c19028
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 200 in 75 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-490a7f25-27ba-479e-a509-c24851c19028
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-815943be-1066-40d6-906e-2d8efe02d21d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ca1c2b7a731b4ef085a1b001f0c298a1
X-Correlation-Id: qa-815943be-1066-40d6-906e-2d8efe02d21d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 63 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-815943be-1066-40d6-906e-2d8efe02d21d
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
Location: /v1/credits/purchases/pur_ff34d749-e794-4063-ad57-f5d87d7de3ef
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ff34d749-e794-4063-ad57-f5d87d7de3ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.476806468Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1e8b98d2-cec3-42cb-8d85-2419e37e93f7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ca1c2b7a731b4ef085a1b001f0c298a1
X-Correlation-Id: qa-1e8b98d2-cec3-42cb-8d85-2419e37e93f7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 65 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e8b98d2-cec3-42cb-8d85-2419e37e93f7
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
Location: /v1/credits/purchases/pur_ff34d749-e794-4063-ad57-f5d87d7de3ef
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ff34d749-e794-4063-ad57-f5d87d7de3ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.476806468Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-29263323-1bf5-4c59-80df-7e0f9c5026ec

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ca1c2b7a731b4ef085a1b001f0c298a1
X-Correlation-Id: qa-29263323-1bf5-4c59-80df-7e0f9c5026ec
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 62 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-29263323-1bf5-4c59-80df-7e0f9c5026ec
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
Location: /v1/credits/purchases/pur_ff34d749-e794-4063-ad57-f5d87d7de3ef
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ff34d749-e794-4063-ad57-f5d87d7de3ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.476806468Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f61672e0-6aeb-4955-b1b5-074f9556b24a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ca1c2b7a731b4ef085a1b001f0c298a1
X-Correlation-Id: qa-f61672e0-6aeb-4955-b1b5-074f9556b24a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 65 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-f61672e0-6aeb-4955-b1b5-074f9556b24a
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
Location: /v1/credits/purchases/pur_ff34d749-e794-4063-ad57-f5d87d7de3ef
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ff34d749-e794-4063-ad57-f5d87d7de3ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.476806468Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-575cda52-8d56-4ee3-b599-055b5a4c98a4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ca1c2b7a731b4ef085a1b001f0c298a1
X-Correlation-Id: qa-575cda52-8d56-4ee3-b599-055b5a4c98a4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 72 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-575cda52-8d56-4ee3-b599-055b5a4c98a4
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
Location: /v1/credits/purchases/pur_ff34d749-e794-4063-ad57-f5d87d7de3ef
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_ff34d749-e794-4063-ad57-f5d87d7de3ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.476806468Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a880871a-c567-4f18-b87a-71043f929189

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ca1c2b7a731b4ef085a1b001f0c298a1
X-Correlation-Id: qa-a880871a-c567-4f18-b87a-71043f929189
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 82 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a880871a-c567-4f18-b87a-71043f929189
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
Location: /v1/credits/purchases/pur_ff34d749-e794-4063-ad57-f5d87d7de3ef
Content-Length: 144

{"id":"pur_ff34d749-e794-4063-ad57-f5d87d7de3ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.476806468Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-ea280e60-b98a-4bf9-bb6a-5b0fc7b7d505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea280e60-b98a-4bf9-bb6a-5b0fc7b7d505
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea280e60-b98a-4bf9-bb6a-5b0fc7b7d505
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-871bcdc2-9415-427c-a75b-992087ea27c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-871bcdc2-9415-427c-a75b-992087ea27c5
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-871bcdc2-9415-427c-a75b-992087ea27c5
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
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_f7acdf0e-6ed1-46a4-8b65-652507d99c3a"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29e2929a-bf9b-418b-85b5-e4a1044836d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29e2929a-bf9b-418b-85b5-e4a1044836d3
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29e2929a-bf9b-418b-85b5-e4a1044836d3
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
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-bd2172b2-916f-4573-a5c7-8f90e2d3fb1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd2172b2-916f-4573-a5c7-8f90e2d3fb1b
Content-Type: application/json

--- request body ---
{"handle":"qa-b921e2ca7ffc","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bd2172b2-916f-4573-a5c7-8f90e2d3fb1b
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bd2172b2-916f-4573-a5c7-8f90e2d3fb1b"}
```
