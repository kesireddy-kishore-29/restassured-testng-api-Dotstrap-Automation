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
| 1 | `POST /v1/accounts` | 201 | 452 | `qa-f118e451-3af5-440f-a29e-056e5986605e` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-6909bb94-630a-43be-b198-62f095fafd47` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-09ede36f-aa5b-4181-ae5e-f8c65dcf9f48` |
| 4 | `POST /v1/credits/purchases` | 201 | 50 | `qa-2dc65032-e0b5-47e8-a30b-d51444e7ad1c` |
| 5 | `POST /v1/auth/token` | 200 | 23 | `qa-a3d4dc6f-8009-4c9a-94aa-bca914ddc54e` |
| 6 | `POST /v1/credits/purchases` | 201 | 15 | `qa-21721a18-3ce2-404a-9c43-e3a57dd39e31` |
| 7 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-f611163e-b25d-4f8a-ade6-01579bafa311` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-1f8947f4-b0f8-43e6-8ae9-4af1ee66ba5e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-12908a56-9059-4eec-a2b0-12c4d39862db` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-33d9eb0e-2acf-41c6-b261-b741e4ba8be7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f118e451-3af5-440f-a29e-056e5986605e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f118e451-3af5-440f-a29e-056e5986605e
Content-Type: application/json

--- request body ---
{"handle":"qa-2f04324bdca2","displayName":"QA 2f04324bdca2","password":"****","region":"eu"}

--- response: 201 in 452 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f118e451-3af5-440f-a29e-056e5986605e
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
Location: /v1/accounts/qa-2f04324bdca2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a388e784-43ee-4325-a958-74bda4807afd","handle":"qa-2f04324bdca2","displayName":"QA 2f04324bdca2","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.475399632Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6909bb94-630a-43be-b198-62f095fafd47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6909bb94-630a-43be-b198-62f095fafd47
Content-Type: application/json

--- request body ---
{"handle":"qa-a956a598f45e","displayName":"QA a956a598f45e","password":"****","region":"us"}

--- response: 201 in 41 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6909bb94-630a-43be-b198-62f095fafd47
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
Location: /v1/accounts/qa-a956a598f45e
X-Served-Region: us
Content-Length: 181

{"id":"acc_0bcd8937-d8e5-47d1-9d05-533157b8818f","handle":"qa-a956a598f45e","displayName":"QA a956a598f45e","region":"us","role":"user","createdAt":"2026-12-08T13:25:17.932061617Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-09ede36f-aa5b-4181-ae5e-f8c65dcf9f48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09ede36f-aa5b-4181-ae5e-f8c65dcf9f48
Content-Type: application/json

--- request body ---
{"handle":"qa-2f04324bdca2","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-09ede36f-aa5b-4181-ae5e-f8c65dcf9f48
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a388e784-43ee-4325-a958-74bda4807afd"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2dc65032-e0b5-47e8-a30b-d51444e7ad1c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-842b48c357b94717943306e354a9dc33
X-Correlation-Id: qa-2dc65032-e0b5-47e8-a30b-d51444e7ad1c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2dc65032-e0b5-47e8-a30b-d51444e7ad1c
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
Location: /v1/credits/purchases/pur_bc98cc3f-0a94-4afb-ba89-b3ff128688e2
Content-Length: 144

{"id":"pur_bc98cc3f-0a94-4afb-ba89-b3ff128688e2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.075929878Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a3d4dc6f-8009-4c9a-94aa-bca914ddc54e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3d4dc6f-8009-4c9a-94aa-bca914ddc54e
Content-Type: application/json

--- request body ---
{"handle":"qa-a956a598f45e","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3d4dc6f-8009-4c9a-94aa-bca914ddc54e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0bcd8937-d8e5-47d1-9d05-533157b8818f"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-21721a18-3ce2-404a-9c43-e3a57dd39e31

--- request headers ---
Accept: application/json
Idempotency-Key: qa-842b48c357b94717943306e354a9dc33
X-Correlation-Id: qa-21721a18-3ce2-404a-9c43-e3a57dd39e31
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-21721a18-3ce2-404a-9c43-e3a57dd39e31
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
Location: /v1/credits/purchases/pur_6da63067-2a94-4524-9940-0b5dbfaa0547
Content-Length: 144

{"id":"pur_6da63067-2a94-4524-9940-0b5dbfaa0547","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.166307580Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f611163e-b25d-4f8a-ade6-01579bafa311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f611163e-b25d-4f8a-ade6-01579bafa311
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f611163e-b25d-4f8a-ade6-01579bafa311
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
correlation: qa-1f8947f4-b0f8-43e6-8ae9-4af1ee66ba5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f8947f4-b0f8-43e6-8ae9-4af1ee66ba5e
Content-Type: application/json

--- request body ---
{"handle":"qa-a956a598f45e","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f8947f4-b0f8-43e6-8ae9-4af1ee66ba5e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f8947f4-b0f8-43e6-8ae9-4af1ee66ba5e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12908a56-9059-4eec-a2b0-12c4d39862db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12908a56-9059-4eec-a2b0-12c4d39862db
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12908a56-9059-4eec-a2b0-12c4d39862db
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
correlation: qa-33d9eb0e-2acf-41c6-b261-b741e4ba8be7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33d9eb0e-2acf-41c6-b261-b741e4ba8be7
Content-Type: application/json

--- request body ---
{"handle":"qa-2f04324bdca2","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33d9eb0e-2acf-41c6-b261-b741e4ba8be7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-33d9eb0e-2acf-41c6-b261-b741e4ba8be7"}
```
