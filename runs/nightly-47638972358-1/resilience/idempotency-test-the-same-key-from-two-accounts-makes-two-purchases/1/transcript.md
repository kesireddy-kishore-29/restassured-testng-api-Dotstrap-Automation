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
| 1 | `POST /v1/accounts` | 201 | 392 | `qa-8e5e9870-e87c-4574-ab40-e1c3f9685f4b` |
| 2 | `POST /v1/accounts` | 201 | 58 | `qa-e454351c-8f91-4cd2-b935-f847b12172a4` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-9f17f548-5968-4d72-a311-31ad9d297fb0` |
| 4 | `POST /v1/credits/purchases` | 201 | 13 | `qa-2d894636-71a0-4e59-ac11-dc5be6b6cc35` |
| 5 | `POST /v1/auth/token` | 200 | 14 | `qa-e575fef3-d751-49d3-a969-dc0237fe1472` |
| 6 | `POST /v1/credits/purchases` | 201 | 25 | `qa-60079595-d4ee-4a12-9fb7-71f2d8ac9f1c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-aa2e945c-1806-4965-9d74-9e09a7397a3c` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-73f7acae-a2ae-4ffe-a2bf-62c391ea994d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-2dc0c1a5-b131-4539-adcd-b5b292cecc39` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-63a14f2b-16a3-4f15-a003-dfb25cde169c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8e5e9870-e87c-4574-ab40-e1c3f9685f4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e5e9870-e87c-4574-ab40-e1c3f9685f4b
Content-Type: application/json

--- request body ---
{"handle":"qa-58c6047deaec","displayName":"QA 58c6047deaec","password":"****","region":"eu"}

--- response: 201 in 392 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e5e9870-e87c-4574-ab40-e1c3f9685f4b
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
Location: /v1/accounts/qa-58c6047deaec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fdee88db-5622-4104-bebd-51f74701b1ed","handle":"qa-58c6047deaec","displayName":"QA 58c6047deaec","region":"eu","role":"user","createdAt":"2026-12-06T10:32:53.861770627Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e454351c-8f91-4cd2-b935-f847b12172a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e454351c-8f91-4cd2-b935-f847b12172a4
Content-Type: application/json

--- request body ---
{"handle":"qa-bdbaae8f3e3a","displayName":"QA bdbaae8f3e3a","password":"****","region":"us"}

--- response: 201 in 58 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e454351c-8f91-4cd2-b935-f847b12172a4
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
Location: /v1/accounts/qa-bdbaae8f3e3a
X-Served-Region: us
Content-Length: 181

{"id":"acc_6f2ce937-ce38-4bca-a1fc-a5d7f538f21d","handle":"qa-bdbaae8f3e3a","displayName":"QA bdbaae8f3e3a","region":"us","role":"user","createdAt":"2026-12-06T10:32:54.175015423Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9f17f548-5968-4d72-a311-31ad9d297fb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f17f548-5968-4d72-a311-31ad9d297fb0
Content-Type: application/json

--- request body ---
{"handle":"qa-58c6047deaec","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f17f548-5968-4d72-a311-31ad9d297fb0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fdee88db-5622-4104-bebd-51f74701b1ed"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2d894636-71a0-4e59-ac11-dc5be6b6cc35

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1ba088d3311e46438021323192b376bd
X-Correlation-Id: qa-2d894636-71a0-4e59-ac11-dc5be6b6cc35
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d894636-71a0-4e59-ac11-dc5be6b6cc35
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
Location: /v1/credits/purchases/pur_4dfb6d49-5e02-4672-9fd0-5ab54a236a2b
Content-Length: 144

{"id":"pur_4dfb6d49-5e02-4672-9fd0-5ab54a236a2b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.255770051Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e575fef3-d751-49d3-a969-dc0237fe1472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e575fef3-d751-49d3-a969-dc0237fe1472
Content-Type: application/json

--- request body ---
{"handle":"qa-bdbaae8f3e3a","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e575fef3-d751-49d3-a969-dc0237fe1472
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f2ce937-ce38-4bca-a1fc-a5d7f538f21d"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-60079595-d4ee-4a12-9fb7-71f2d8ac9f1c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1ba088d3311e46438021323192b376bd
X-Correlation-Id: qa-60079595-d4ee-4a12-9fb7-71f2d8ac9f1c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-60079595-d4ee-4a12-9fb7-71f2d8ac9f1c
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
Location: /v1/credits/purchases/pur_5a399c88-e90f-46ce-8d4d-b8a0685bb9ee
Content-Length: 144

{"id":"pur_5a399c88-e90f-46ce-8d4d-b8a0685bb9ee","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.323188646Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa2e945c-1806-4965-9d74-9e09a7397a3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa2e945c-1806-4965-9d74-9e09a7397a3c
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa2e945c-1806-4965-9d74-9e09a7397a3c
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
correlation: qa-73f7acae-a2ae-4ffe-a2bf-62c391ea994d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73f7acae-a2ae-4ffe-a2bf-62c391ea994d
Content-Type: application/json

--- request body ---
{"handle":"qa-bdbaae8f3e3a","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73f7acae-a2ae-4ffe-a2bf-62c391ea994d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-73f7acae-a2ae-4ffe-a2bf-62c391ea994d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2dc0c1a5-b131-4539-adcd-b5b292cecc39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dc0c1a5-b131-4539-adcd-b5b292cecc39
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2dc0c1a5-b131-4539-adcd-b5b292cecc39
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
correlation: qa-63a14f2b-16a3-4f15-a003-dfb25cde169c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63a14f2b-16a3-4f15-a003-dfb25cde169c
Content-Type: application/json

--- request body ---
{"handle":"qa-58c6047deaec","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63a14f2b-16a3-4f15-a003-dfb25cde169c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-63a14f2b-16a3-4f15-a003-dfb25cde169c"}
```
