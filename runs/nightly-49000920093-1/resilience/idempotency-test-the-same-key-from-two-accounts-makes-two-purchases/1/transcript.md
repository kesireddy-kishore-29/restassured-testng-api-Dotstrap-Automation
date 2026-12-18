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
| 1 | `POST /v1/accounts` | 201 | 320 | `qa-d4ebdcd9-9888-451c-866a-0d991593fc49` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-3af49aa1-8c36-49a8-8cef-c91051f7d74f` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-f18ab1af-db5e-436f-bc51-3f468c782d70` |
| 4 | `POST /v1/credits/purchases` | 201 | 48 | `qa-4066fb80-a406-4f5a-8021-c1b297ed3763` |
| 5 | `POST /v1/auth/token` | 200 | 44 | `qa-cbec41e1-21bb-4fc2-9fcb-853ace0549dc` |
| 6 | `POST /v1/credits/purchases` | 201 | 15 | `qa-ec343e33-8a91-46a2-af66-a9a7675b84ea` |
| 7 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-6d710618-74b8-4f90-9015-2cf9c5823222` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-8351909a-57b3-4edd-a687-5584e534b711` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-244d91cc-fcff-44be-8bf6-60cba8c1d19e` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-7d615ac3-dcd4-4449-96f2-1bcc9b210715` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d4ebdcd9-9888-451c-866a-0d991593fc49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4ebdcd9-9888-451c-866a-0d991593fc49
Content-Type: application/json

--- request body ---
{"handle":"qa-2f68732581d1","displayName":"QA 2f68732581d1","password":"****","region":"eu"}

--- response: 201 in 320 ms ---
Date: Sat, 12 Dec 2026 16:59:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4ebdcd9-9888-451c-866a-0d991593fc49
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
Location: /v1/accounts/qa-2f68732581d1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_717fdf4e-d04c-4633-a06f-d648bd7ce76d","handle":"qa-2f68732581d1","displayName":"QA 2f68732581d1","region":"eu","role":"user","createdAt":"2026-12-12T16:59:59.795455682Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3af49aa1-8c36-49a8-8cef-c91051f7d74f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3af49aa1-8c36-49a8-8cef-c91051f7d74f
Content-Type: application/json

--- request body ---
{"handle":"qa-57ac4cec480a","displayName":"QA 57ac4cec480a","password":"****","region":"us"}

--- response: 201 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3af49aa1-8c36-49a8-8cef-c91051f7d74f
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
Location: /v1/accounts/qa-57ac4cec480a
X-Served-Region: us
Content-Length: 181

{"id":"acc_9c31b5df-7dee-4a65-8eac-7b288686951b","handle":"qa-57ac4cec480a","displayName":"QA 57ac4cec480a","region":"us","role":"user","createdAt":"2026-12-12T17:00:00.066037332Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f18ab1af-db5e-436f-bc51-3f468c782d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f18ab1af-db5e-436f-bc51-3f468c782d70
Content-Type: application/json

--- request body ---
{"handle":"qa-2f68732581d1","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f18ab1af-db5e-436f-bc51-3f468c782d70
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_717fdf4e-d04c-4633-a06f-d648bd7ce76d"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4066fb80-a406-4f5a-8021-c1b297ed3763

--- request headers ---
Accept: application/json
Idempotency-Key: qa-403405e952334d1ba34201a5684b7548
X-Correlation-Id: qa-4066fb80-a406-4f5a-8021-c1b297ed3763
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 48 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4066fb80-a406-4f5a-8021-c1b297ed3763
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
Location: /v1/credits/purchases/pur_92f38dd6-cd99-4c1e-943f-0ae6e34deccc
Content-Length: 144

{"id":"pur_92f38dd6-cd99-4c1e-943f-0ae6e34deccc","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.197579237Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cbec41e1-21bb-4fc2-9fcb-853ace0549dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbec41e1-21bb-4fc2-9fcb-853ace0549dc
Content-Type: application/json

--- request body ---
{"handle":"qa-57ac4cec480a","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbec41e1-21bb-4fc2-9fcb-853ace0549dc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c31b5df-7dee-4a65-8eac-7b288686951b"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ec343e33-8a91-46a2-af66-a9a7675b84ea

--- request headers ---
Accept: application/json
Idempotency-Key: qa-403405e952334d1ba34201a5684b7548
X-Correlation-Id: qa-ec343e33-8a91-46a2-af66-a9a7675b84ea
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec343e33-8a91-46a2-af66-a9a7675b84ea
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
Location: /v1/credits/purchases/pur_f187a29b-ff2b-4ccb-bea9-27b84e733d2d
Content-Length: 144

{"id":"pur_f187a29b-ff2b-4ccb-bea9-27b84e733d2d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.304642191Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d710618-74b8-4f90-9015-2cf9c5823222

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d710618-74b8-4f90-9015-2cf9c5823222
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6d710618-74b8-4f90-9015-2cf9c5823222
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
correlation: qa-8351909a-57b3-4edd-a687-5584e534b711

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8351909a-57b3-4edd-a687-5584e534b711
Content-Type: application/json

--- request body ---
{"handle":"qa-57ac4cec480a","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8351909a-57b3-4edd-a687-5584e534b711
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8351909a-57b3-4edd-a687-5584e534b711"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-244d91cc-fcff-44be-8bf6-60cba8c1d19e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-244d91cc-fcff-44be-8bf6-60cba8c1d19e
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-244d91cc-fcff-44be-8bf6-60cba8c1d19e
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
correlation: qa-7d615ac3-dcd4-4449-96f2-1bcc9b210715

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d615ac3-dcd4-4449-96f2-1bcc9b210715
Content-Type: application/json

--- request body ---
{"handle":"qa-2f68732581d1","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d615ac3-dcd4-4449-96f2-1bcc9b210715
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d615ac3-dcd4-4449-96f2-1bcc9b210715"}
```
