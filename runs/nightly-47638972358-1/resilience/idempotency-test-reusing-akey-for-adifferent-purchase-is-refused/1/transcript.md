# Transcript: Same key + different body is a 409 and charges nothing

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#reusingAKeyForADifferentPurchaseIsRefused` |
| Features | FEAT-IDEMP-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 396 | `qa-272fea26-00bb-44e5-afd7-2fb4927c6f7f` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-94924e44-6b0a-46b8-a666-b7f3d7620ba8` |
| 3 | `POST /v1/credits/purchases` | 201 | 40 | `qa-934c8194-4645-4d53-ac9e-c524ad137f9f` |
| 4 | `POST /v1/credits/purchases` | 409 | 26 | `qa-93a97d46-e0a0-4c5b-b899-6045a846d9e1` |
| 5 | `GET /v1/credits/balance` | 200 | 9 | `qa-1a339bcc-8598-4860-b02a-8e8a5b9a0e68` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-12c06bea-ba65-439f-8850-a208233d3915` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-e0609246-acd1-4c84-b262-dfe3fbbb33ee` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-272fea26-00bb-44e5-afd7-2fb4927c6f7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272fea26-00bb-44e5-afd7-2fb4927c6f7f
Content-Type: application/json

--- request body ---
{"handle":"qa-66a1a98580da","displayName":"QA 66a1a98580da","password":"****","region":"eu"}

--- response: 201 in 396 ms ---
Date: Sun, 06 Dec 2026 10:32:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-272fea26-00bb-44e5-afd7-2fb4927c6f7f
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
Location: /v1/accounts/qa-66a1a98580da
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eee934cd-9afe-454a-a0ae-57c377fdc996","handle":"qa-66a1a98580da","displayName":"QA 66a1a98580da","region":"eu","role":"user","createdAt":"2026-12-06T10:32:53.868443511Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-94924e44-6b0a-46b8-a666-b7f3d7620ba8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94924e44-6b0a-46b8-a666-b7f3d7620ba8
Content-Type: application/json

--- request body ---
{"handle":"qa-66a1a98580da","password":"****"}

--- response: 200 in 41 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-94924e44-6b0a-46b8-a666-b7f3d7620ba8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eee934cd-9afe-454a-a0ae-57c377fdc996"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-934c8194-4645-4d53-ac9e-c524ad137f9f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0a21a3a596534a168d61c13e3b40bceb
X-Correlation-Id: qa-934c8194-4645-4d53-ac9e-c524ad137f9f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 40 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-934c8194-4645-4d53-ac9e-c524ad137f9f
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
Location: /v1/credits/purchases/pur_ea1a31c3-840c-4cea-b063-a0fbf7a70e8b
Content-Length: 144

{"id":"pur_ea1a31c3-840c-4cea-b063-a0fbf7a70e8b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.257109211Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-93a97d46-e0a0-4c5b-b899-6045a846d9e1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0a21a3a596534a168d61c13e3b40bceb
X-Correlation-Id: qa-93a97d46-e0a0-4c5b-b899-6045a846d9e1
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 26 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93a97d46-e0a0-4c5b-b899-6045a846d9e1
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
Content-Length: 334

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-93a97d46-e0a0-4c5b-b899-6045a846d9e1"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-1a339bcc-8598-4860-b02a-8e8a5b9a0e68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a339bcc-8598-4860-b02a-8e8a5b9a0e68
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a339bcc-8598-4860-b02a-8e8a5b9a0e68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_eee934cd-9afe-454a-a0ae-57c377fdc996"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-12c06bea-ba65-439f-8850-a208233d3915

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12c06bea-ba65-439f-8850-a208233d3915
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-12c06bea-ba65-439f-8850-a208233d3915
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-e0609246-acd1-4c84-b262-dfe3fbbb33ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0609246-acd1-4c84-b262-dfe3fbbb33ee
Content-Type: application/json

--- request body ---
{"handle":"qa-66a1a98580da","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0609246-acd1-4c84-b262-dfe3fbbb33ee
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0609246-acd1-4c84-b262-dfe3fbbb33ee"}
```
