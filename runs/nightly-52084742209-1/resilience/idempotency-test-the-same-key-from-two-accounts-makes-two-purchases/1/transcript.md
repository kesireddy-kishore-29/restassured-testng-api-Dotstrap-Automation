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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-0c656d66-a890-41bf-9e04-63b4bd9846ba` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-f2030466-de48-47e8-98ca-17a1e8361d22` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-a2049078-3af6-4de0-9bb5-82c46d98ab73` |
| 4 | `POST /v1/credits/purchases` | 201 | 12 | `qa-9e25d43c-eb9d-4785-985c-b8a60708d80d` |
| 5 | `POST /v1/auth/token` | 200 | 11 | `qa-206bb881-1db1-431b-b9ef-4363fed87230` |
| 6 | `POST /v1/credits/purchases` | 201 | 8 | `qa-36e28c80-9e1b-4ffc-b233-68e48e8b7389` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-64462361-d9e6-47a2-bb06-09d1b988a09e` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-bfcb6323-31d3-4faa-a953-eb7f619ef54e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-220bacfb-8d20-467c-b895-2507dddae717` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-dfd0ef7f-1749-4b84-952f-d3e1a8774288` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c656d66-a890-41bf-9e04-63b4bd9846ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c656d66-a890-41bf-9e04-63b4bd9846ba
Content-Type: application/json

--- request body ---
{"handle":"qa-d224d43d3fcb","displayName":"QA d224d43d3fcb","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c656d66-a890-41bf-9e04-63b4bd9846ba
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
Location: /v1/accounts/qa-d224d43d3fcb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fa9c6400-225c-40bb-ac33-457758bba62b","handle":"qa-d224d43d3fcb","displayName":"QA d224d43d3fcb","region":"eu","role":"user","createdAt":"2026-12-27T08:59:12.660807849Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f2030466-de48-47e8-98ca-17a1e8361d22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2030466-de48-47e8-98ca-17a1e8361d22
Content-Type: application/json

--- request body ---
{"handle":"qa-d68becb15717","displayName":"QA d68becb15717","password":"****","region":"us"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2030466-de48-47e8-98ca-17a1e8361d22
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
Location: /v1/accounts/qa-d68becb15717
X-Served-Region: us
Content-Length: 181

{"id":"acc_85a4f3d1-c5e9-47ce-87a6-69131ba3e2c3","handle":"qa-d68becb15717","displayName":"QA d68becb15717","region":"us","role":"user","createdAt":"2026-12-27T08:59:12.684489042Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a2049078-3af6-4de0-9bb5-82c46d98ab73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2049078-3af6-4de0-9bb5-82c46d98ab73
Content-Type: application/json

--- request body ---
{"handle":"qa-d224d43d3fcb","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2049078-3af6-4de0-9bb5-82c46d98ab73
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa9c6400-225c-40bb-ac33-457758bba62b"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9e25d43c-eb9d-4785-985c-b8a60708d80d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bf71967ce79b4e8dab859959995bb3ee
X-Correlation-Id: qa-9e25d43c-eb9d-4785-985c-b8a60708d80d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e25d43c-eb9d-4785-985c-b8a60708d80d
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
Location: /v1/credits/purchases/pur_80957114-6090-4881-8554-0346d72abc8d
Content-Length: 144

{"id":"pur_80957114-6090-4881-8554-0346d72abc8d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:12.738477169Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-206bb881-1db1-431b-b9ef-4363fed87230

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-206bb881-1db1-431b-b9ef-4363fed87230
Content-Type: application/json

--- request body ---
{"handle":"qa-d68becb15717","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-206bb881-1db1-431b-b9ef-4363fed87230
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85a4f3d1-c5e9-47ce-87a6-69131ba3e2c3"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-36e28c80-9e1b-4ffc-b233-68e48e8b7389

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bf71967ce79b4e8dab859959995bb3ee
X-Correlation-Id: qa-36e28c80-9e1b-4ffc-b233-68e48e8b7389
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-36e28c80-9e1b-4ffc-b233-68e48e8b7389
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
Location: /v1/credits/purchases/pur_d22996d5-0765-4510-84c8-eec2cad8b854
Content-Length: 144

{"id":"pur_d22996d5-0765-4510-84c8-eec2cad8b854","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:12.770031822Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-64462361-d9e6-47a2-bb06-09d1b988a09e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64462361-d9e6-47a2-bb06-09d1b988a09e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-64462361-d9e6-47a2-bb06-09d1b988a09e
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
correlation: qa-bfcb6323-31d3-4faa-a953-eb7f619ef54e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfcb6323-31d3-4faa-a953-eb7f619ef54e
Content-Type: application/json

--- request body ---
{"handle":"qa-d68becb15717","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bfcb6323-31d3-4faa-a953-eb7f619ef54e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bfcb6323-31d3-4faa-a953-eb7f619ef54e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-220bacfb-8d20-467c-b895-2507dddae717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-220bacfb-8d20-467c-b895-2507dddae717
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-220bacfb-8d20-467c-b895-2507dddae717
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
correlation: qa-dfd0ef7f-1749-4b84-952f-d3e1a8774288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfd0ef7f-1749-4b84-952f-d3e1a8774288
Content-Type: application/json

--- request body ---
{"handle":"qa-d224d43d3fcb","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfd0ef7f-1749-4b84-952f-d3e1a8774288
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfd0ef7f-1749-4b84-952f-d3e1a8774288"}
```
