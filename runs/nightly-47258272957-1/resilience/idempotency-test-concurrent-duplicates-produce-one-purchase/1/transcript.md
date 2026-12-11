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
| 1 | `POST /v1/accounts` | 201 | 310 | `qa-ef06cfec-73ef-450f-a515-7e2635fb9f81` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-f2eaac9e-c4e5-4e16-a3e1-15efae42e3a4` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-abbe425b-cabb-49ee-a0b6-199ff1cc5808` |
| 7 | `POST /v1/auth/token` | 200 | 44 | `qa-7b9dd5ac-a5fc-4a8c-9cd6-f6233aefc23e` |
| 5 | `POST /v1/auth/token` | 200 | 53 | `qa-1c2e513f-bb08-4946-aa89-1f83953d1e6c` |
| 2 | `POST /v1/auth/token` | 200 | 60 | `qa-774e254e-fd68-4930-8c96-41be3a0a9781` |
| 4 | `POST /v1/auth/token` | 200 | 59 | `qa-1074ee7c-e85c-47e5-be21-71f73049ee89` |
| 13 | `POST /v1/credits/purchases` | 200 | 38 | `qa-5e1579fe-1e08-45cb-9f33-4989ff773b9a` |
| 11 | `POST /v1/credits/purchases` | 200 | 41 | `qa-2ba5a73c-16d7-4a53-8cce-f32885d8f955` |
| 9 | `POST /v1/credits/purchases` | 200 | 46 | `qa-ad6575ae-bfc2-4aca-abd8-524721c448ee` |
| 8 | `POST /v1/credits/purchases` | 200 | 49 | `qa-6e634dec-435e-4d50-a42a-2acdb8d28341` |
| 10 | `POST /v1/credits/purchases` | 200 | 41 | `qa-80b875f9-1229-4fd6-83d0-767ed5399011` |
| 12 | `POST /v1/credits/purchases` | 201 | 47 | `qa-ac909268-f445-4e88-8c12-dae3361357e2` |
| 14 | `POST /v1/auth/token` | 200 | 18 | `qa-a20fd168-24c9-442e-9db4-4ee3defe796c` |
| 15 | `GET /v1/credits/balance` | 200 | 7 | `qa-cf8a05aa-5f83-442d-817a-e491022e39c2` |
| 16 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-b582f8b5-2017-4adb-a71b-d99233361ae1` |
| 17 | `POST /v1/auth/token` | 401 | 13 | `qa-2321b01b-acbc-4813-a7f8-c9f93337eff1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef06cfec-73ef-450f-a515-7e2635fb9f81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef06cfec-73ef-450f-a515-7e2635fb9f81
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","displayName":"QA 21309155f1de","password":"****","region":"eu"}

--- response: 201 in 310 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef06cfec-73ef-450f-a515-7e2635fb9f81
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
Location: /v1/accounts/qa-21309155f1de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_200763cf-3506-484d-852c-e93a3789fa53","handle":"qa-21309155f1de","displayName":"QA 21309155f1de","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.787569557Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f2eaac9e-c4e5-4e16-a3e1-15efae42e3a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2eaac9e-c4e5-4e16-a3e1-15efae42e3a4
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2eaac9e-c4e5-4e16-a3e1-15efae42e3a4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-abbe425b-cabb-49ee-a0b6-199ff1cc5808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abbe425b-cabb-49ee-a0b6-199ff1cc5808
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-abbe425b-cabb-49ee-a0b6-199ff1cc5808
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-7b9dd5ac-a5fc-4a8c-9cd6-f6233aefc23e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b9dd5ac-a5fc-4a8c-9cd6-f6233aefc23e
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 200 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b9dd5ac-a5fc-4a8c-9cd6-f6233aefc23e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-1c2e513f-bb08-4946-aa89-1f83953d1e6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c2e513f-bb08-4946-aa89-1f83953d1e6c
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c2e513f-bb08-4946-aa89-1f83953d1e6c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-774e254e-fd68-4930-8c96-41be3a0a9781

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-774e254e-fd68-4930-8c96-41be3a0a9781
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 200 in 60 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-774e254e-fd68-4930-8c96-41be3a0a9781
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-1074ee7c-e85c-47e5-be21-71f73049ee89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1074ee7c-e85c-47e5-be21-71f73049ee89
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 200 in 59 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-1074ee7c-e85c-47e5-be21-71f73049ee89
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5e1579fe-1e08-45cb-9f33-4989ff773b9a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2329ea4dddd74515b6d158ee0aa14dd7
X-Correlation-Id: qa-5e1579fe-1e08-45cb-9f33-4989ff773b9a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e1579fe-1e08-45cb-9f33-4989ff773b9a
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
Location: /v1/credits/purchases/pur_8e514ece-e20f-430d-9611-ce88bfe6626a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_8e514ece-e20f-430d-9611-ce88bfe6626a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.236622954Z"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2ba5a73c-16d7-4a53-8cce-f32885d8f955

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2329ea4dddd74515b6d158ee0aa14dd7
X-Correlation-Id: qa-2ba5a73c-16d7-4a53-8cce-f32885d8f955
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ba5a73c-16d7-4a53-8cce-f32885d8f955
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
Location: /v1/credits/purchases/pur_8e514ece-e20f-430d-9611-ce88bfe6626a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_8e514ece-e20f-430d-9611-ce88bfe6626a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.236622954Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ad6575ae-bfc2-4aca-abd8-524721c448ee

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2329ea4dddd74515b6d158ee0aa14dd7
X-Correlation-Id: qa-ad6575ae-bfc2-4aca-abd8-524721c448ee
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad6575ae-bfc2-4aca-abd8-524721c448ee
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
Location: /v1/credits/purchases/pur_8e514ece-e20f-430d-9611-ce88bfe6626a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_8e514ece-e20f-430d-9611-ce88bfe6626a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.236622954Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6e634dec-435e-4d50-a42a-2acdb8d28341

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2329ea4dddd74515b6d158ee0aa14dd7
X-Correlation-Id: qa-6e634dec-435e-4d50-a42a-2acdb8d28341
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 49 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e634dec-435e-4d50-a42a-2acdb8d28341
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
Location: /v1/credits/purchases/pur_8e514ece-e20f-430d-9611-ce88bfe6626a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_8e514ece-e20f-430d-9611-ce88bfe6626a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.236622954Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-80b875f9-1229-4fd6-83d0-767ed5399011

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2329ea4dddd74515b6d158ee0aa14dd7
X-Correlation-Id: qa-80b875f9-1229-4fd6-83d0-767ed5399011
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-80b875f9-1229-4fd6-83d0-767ed5399011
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
Location: /v1/credits/purchases/pur_8e514ece-e20f-430d-9611-ce88bfe6626a
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_8e514ece-e20f-430d-9611-ce88bfe6626a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.236622954Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ac909268-f445-4e88-8c12-dae3361357e2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-2329ea4dddd74515b6d158ee0aa14dd7
X-Correlation-Id: qa-ac909268-f445-4e88-8c12-dae3361357e2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 47 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac909268-f445-4e88-8c12-dae3361357e2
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
Location: /v1/credits/purchases/pur_8e514ece-e20f-430d-9611-ce88bfe6626a
Content-Length: 144

{"id":"pur_8e514ece-e20f-430d-9611-ce88bfe6626a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.236622954Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-a20fd168-24c9-442e-9db4-4ee3defe796c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a20fd168-24c9-442e-9db4-4ee3defe796c
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a20fd168-24c9-442e-9db4-4ee3defe796c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-cf8a05aa-5f83-442d-817a-e491022e39c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf8a05aa-5f83-442d-817a-e491022e39c2
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf8a05aa-5f83-442d-817a-e491022e39c2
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

{"balance":15,"currency":"credits","accountId":"acc_200763cf-3506-484d-852c-e93a3789fa53"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b582f8b5-2017-4adb-a71b-d99233361ae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b582f8b5-2017-4adb-a71b-d99233361ae1
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b582f8b5-2017-4adb-a71b-d99233361ae1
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
correlation: qa-2321b01b-acbc-4813-a7f8-c9f93337eff1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2321b01b-acbc-4813-a7f8-c9f93337eff1
Content-Type: application/json

--- request body ---
{"handle":"qa-21309155f1de","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2321b01b-acbc-4813-a7f8-c9f93337eff1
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2321b01b-acbc-4813-a7f8-c9f93337eff1"}
```
