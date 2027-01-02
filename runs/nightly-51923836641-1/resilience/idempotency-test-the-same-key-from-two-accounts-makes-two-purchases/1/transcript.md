# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 6 | `qa-d43b95f7-8a52-438b-9940-cc9b6d9467ba` |
| 2 | `POST /v1/accounts` | 201 | 5 | `qa-3bc456f0-40c9-4dce-8e7c-55048939ea62` |
| 3 | `POST /v1/auth/token` | 200 | 6 | `qa-fa733151-b526-4e31-9a4a-9f3632efc4fb` |
| 4 | `POST /v1/credits/purchases` | 201 | 4 | `qa-102b76b0-87ce-4edc-935a-e0560c9b0c90` |
| 5 | `POST /v1/auth/token` | 200 | 5 | `qa-b026ca78-c68c-486d-9272-b87e856db3a3` |
| 6 | `POST /v1/credits/purchases` | 201 | 3 | `qa-11a5cc15-3fca-45e7-8f77-29ffc91f7288` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-0c0f91dd-6f11-4f8e-befd-cf059849a68f` |
| 8 | `POST /v1/auth/token` | 401 | 3 | `qa-40d42fb5-5508-428e-b2f3-9b33366c7d26` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-ff8c659a-5ac8-4342-abd5-a8d0b5581fbb` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-e210c49f-2c55-4413-8149-89ef9400cc11` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d43b95f7-8a52-438b-9940-cc9b6d9467ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d43b95f7-8a52-438b-9940-cc9b6d9467ba
Content-Type: application/json

--- request body ---
{"handle":"qa-7b1abd1bb90a","displayName":"QA 7b1abd1bb90a","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d43b95f7-8a52-438b-9940-cc9b6d9467ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-7b1abd1bb90a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b0dff8c-1a24-471a-b908-d7881629bca1","handle":"qa-7b1abd1bb90a","displayName":"QA 7b1abd1bb90a","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.380674958Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3bc456f0-40c9-4dce-8e7c-55048939ea62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bc456f0-40c9-4dce-8e7c-55048939ea62
Content-Type: application/json

--- request body ---
{"handle":"qa-49e7fedeff48","displayName":"QA 49e7fedeff48","password":"****","region":"us"}

--- response: 201 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bc456f0-40c9-4dce-8e7c-55048939ea62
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
Location: /v1/accounts/qa-49e7fedeff48
X-Served-Region: us
Content-Length: 181

{"id":"acc_6a2dd90c-400c-4399-acd2-8da835b81f0e","handle":"qa-49e7fedeff48","displayName":"QA 49e7fedeff48","region":"us","role":"user","createdAt":"2026-12-26T08:47:56.391952425Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa733151-b526-4e31-9a4a-9f3632efc4fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa733151-b526-4e31-9a4a-9f3632efc4fb
Content-Type: application/json

--- request body ---
{"handle":"qa-7b1abd1bb90a","password":"****"}

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa733151-b526-4e31-9a4a-9f3632efc4fb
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b0dff8c-1a24-471a-b908-d7881629bca1"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-102b76b0-87ce-4edc-935a-e0560c9b0c90

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d79ab9f061b947adb6121c4b2699df4c
X-Correlation-Id: qa-102b76b0-87ce-4edc-935a-e0560c9b0c90
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-102b76b0-87ce-4edc-935a-e0560c9b0c90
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
Location: /v1/credits/purchases/pur_7b3ac613-6ef8-4e07-8182-42a1d287f657
Content-Length: 144

{"id":"pur_7b3ac613-6ef8-4e07-8182-42a1d287f657","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:56.411385442Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b026ca78-c68c-486d-9272-b87e856db3a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b026ca78-c68c-486d-9272-b87e856db3a3
Content-Type: application/json

--- request body ---
{"handle":"qa-49e7fedeff48","password":"****"}

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b026ca78-c68c-486d-9272-b87e856db3a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6a2dd90c-400c-4399-acd2-8da835b81f0e"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-11a5cc15-3fca-45e7-8f77-29ffc91f7288

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d79ab9f061b947adb6121c4b2699df4c
X-Correlation-Id: qa-11a5cc15-3fca-45e7-8f77-29ffc91f7288
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-11a5cc15-3fca-45e7-8f77-29ffc91f7288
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
Location: /v1/credits/purchases/pur_e54bee81-13b8-41d7-b69c-1d74bed9d54d
Content-Length: 144

{"id":"pur_e54bee81-13b8-41d7-b69c-1d74bed9d54d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:56.426985307Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c0f91dd-6f11-4f8e-befd-cf059849a68f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c0f91dd-6f11-4f8e-befd-cf059849a68f
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c0f91dd-6f11-4f8e-befd-cf059849a68f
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-40d42fb5-5508-428e-b2f3-9b33366c7d26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40d42fb5-5508-428e-b2f3-9b33366c7d26
Content-Type: application/json

--- request body ---
{"handle":"qa-49e7fedeff48","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40d42fb5-5508-428e-b2f3-9b33366c7d26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40d42fb5-5508-428e-b2f3-9b33366c7d26"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff8c659a-5ac8-4342-abd5-a8d0b5581fbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff8c659a-5ac8-4342-abd5-a8d0b5581fbb
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff8c659a-5ac8-4342-abd5-a8d0b5581fbb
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-e210c49f-2c55-4413-8149-89ef9400cc11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e210c49f-2c55-4413-8149-89ef9400cc11
Content-Type: application/json

--- request body ---
{"handle":"qa-7b1abd1bb90a","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e210c49f-2c55-4413-8149-89ef9400cc11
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e210c49f-2c55-4413-8149-89ef9400cc11"}
```
