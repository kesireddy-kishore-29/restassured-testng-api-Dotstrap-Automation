# Transcript: A lost response is retried with the same key and the purchase is charged once

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#lostResponseIsRetriedWithoutDoubleCharging` |
| Features | FEAT-RES-01, FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 373 | `qa-da21b52c-1392-4103-8426-bb96160d6551` |
| 2 | `POST /v1/auth/token` | 200 | 63 | `qa-85e128a1-28a4-4d20-ab52-8e4c06f6f452` |
| 3 | `POST /v1/credits/purchases` | 503 | 77 | `qa-d1e4e55a-c134-49ad-90e0-4de955f2bef9` |
| 4 | `POST /v1/credits/purchases` | 200 | 12 | `qa-7b729599-351c-481b-aff2-bbc4937bfdc6` |
| 5 | `GET /v1/credits/ledger` | 200 | 15 | `qa-a0ebdaf6-c335-4eda-bee1-c81a6c86c719` |
| 6 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-0da450e3-105e-4e2c-aaf9-0c79cde76728` |
| 7 | `POST /v1/auth/token` | 401 | 10 | `qa-0f1a90b6-798a-4913-92ff-3db426e97ee1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-da21b52c-1392-4103-8426-bb96160d6551

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da21b52c-1392-4103-8426-bb96160d6551
Content-Type: application/json

--- request body ---
{"handle":"qa-29f5b98a9157","displayName":"QA 29f5b98a9157","password":"****","region":"eu"}

--- response: 201 in 373 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-da21b52c-1392-4103-8426-bb96160d6551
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
Location: /v1/accounts/qa-29f5b98a9157
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c1d19818-cb68-435f-8733-a60224949525","handle":"qa-29f5b98a9157","displayName":"QA 29f5b98a9157","region":"eu","role":"user","createdAt":"2026-12-30T09:31:20.730308043Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-85e128a1-28a4-4d20-ab52-8e4c06f6f452

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85e128a1-28a4-4d20-ab52-8e4c06f6f452
Content-Type: application/json

--- request body ---
{"handle":"qa-29f5b98a9157","password":"****"}

--- response: 200 in 63 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-85e128a1-28a4-4d20-ab52-8e4c06f6f452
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1d19818-cb68-435f-8733-a60224949525"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d1e4e55a-c134-49ad-90e0-4de955f2bef9

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-3cba66860b34496ebb9da0b6f4906467
X-Fault-Key: c9b9fd53-ddcb-4881-a4f8-49c3c8877d26
X-Correlation-Id: qa-d1e4e55a-c134-49ad-90e0-4de955f2bef9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 77 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-d1e4e55a-c134-49ad-90e0-4de955f2bef9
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
Location: /v1/credits/purchases/pur_a9f584cb-8c71-4550-924f-b0332a79c4f9
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-d1e4e55a-c134-49ad-90e0-4de955f2bef9"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7b729599-351c-481b-aff2-bbc4937bfdc6

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-3cba66860b34496ebb9da0b6f4906467
X-Fault-Key: c9b9fd53-ddcb-4881-a4f8-49c3c8877d26
X-Correlation-Id: qa-7b729599-351c-481b-aff2-bbc4937bfdc6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b729599-351c-481b-aff2-bbc4937bfdc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
Location: /v1/credits/purchases/pur_a9f584cb-8c71-4550-924f-b0332a79c4f9
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_a9f584cb-8c71-4550-924f-b0332a79c4f9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.331224323Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a0ebdaf6-c335-4eda-bee1-c81a6c86c719

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0ebdaf6-c335-4eda-bee1-c81a6c86c719
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0ebdaf6-c335-4eda-bee1-c81a6c86c719
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 398

{"items":[{"id":"led_14bd5acb-599c-4df2-b187-3df65bed3e96","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-30T09:31:20.730324726Z"},{"id":"led_2a43b1e6-bcff-41f5-a888-ad18c2f08196","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_a9f584cb-8c71-4550-924f-b0332a79c4f9","createdAt":"2026-12-30T09:31:21.331224323Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0da450e3-105e-4e2c-aaf9-0c79cde76728

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0da450e3-105e-4e2c-aaf9-0c79cde76728
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0da450e3-105e-4e2c-aaf9-0c79cde76728
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 9
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-0f1a90b6-798a-4913-92ff-3db426e97ee1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f1a90b6-798a-4913-92ff-3db426e97ee1
Content-Type: application/json

--- request body ---
{"handle":"qa-29f5b98a9157","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f1a90b6-798a-4913-92ff-3db426e97ee1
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f1a90b6-798a-4913-92ff-3db426e97ee1"}
```
