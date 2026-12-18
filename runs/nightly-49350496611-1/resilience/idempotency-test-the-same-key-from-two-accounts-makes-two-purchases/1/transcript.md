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
| 1 | `POST /v1/accounts` | 201 | 449 | `qa-dda18a41-5a48-44e8-b030-fb885aeab611` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-40043643-44b9-4704-b0d1-6c88ab27fa39` |
| 3 | `POST /v1/auth/token` | 200 | 59 | `qa-07392783-3bf9-4083-9309-ccb0173f0f95` |
| 4 | `POST /v1/credits/purchases` | 201 | 54 | `qa-368dd55f-88a4-46fb-af99-a0f24acb0c80` |
| 5 | `POST /v1/auth/token` | 200 | 30 | `qa-68ac56cc-d9cc-454e-a44a-7868ea132981` |
| 6 | `POST /v1/credits/purchases` | 201 | 18 | `qa-743b36a8-823a-4b57-b570-dc5ca9203257` |
| 7 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-dba842c3-f042-4fea-af1a-2d0f9f4cb822` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-7a43fd72-61d6-420d-8cee-b4036face69a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-c8b2e219-99fe-47c5-9427-ba906836ac03` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-c0afb652-655e-47c5-a158-e113ccc1e7f8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dda18a41-5a48-44e8-b030-fb885aeab611

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dda18a41-5a48-44e8-b030-fb885aeab611
Content-Type: application/json

--- request body ---
{"handle":"qa-f62686a1b596","displayName":"QA f62686a1b596","password":"****","region":"eu"}

--- response: 201 in 449 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-dda18a41-5a48-44e8-b030-fb885aeab611
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-f62686a1b596
X-Served-Region: eu
Content-Length: 181

{"id":"acc_50866f6e-9531-45d4-ac89-9a39b51e618d","handle":"qa-f62686a1b596","displayName":"QA f62686a1b596","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.229074184Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-40043643-44b9-4704-b0d1-6c88ab27fa39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40043643-44b9-4704-b0d1-6c88ab27fa39
Content-Type: application/json

--- request body ---
{"handle":"qa-b5a65281fa5a","displayName":"QA b5a65281fa5a","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-40043643-44b9-4704-b0d1-6c88ab27fa39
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
Location: /v1/accounts/qa-b5a65281fa5a
X-Served-Region: us
Content-Length: 181

{"id":"acc_bc1ff2e7-8aad-4b37-be0a-09e630d063f6","handle":"qa-b5a65281fa5a","displayName":"QA b5a65281fa5a","region":"us","role":"user","createdAt":"2026-12-14T17:40:32.694270166Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-07392783-3bf9-4083-9309-ccb0173f0f95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07392783-3bf9-4083-9309-ccb0173f0f95
Content-Type: application/json

--- request body ---
{"handle":"qa-f62686a1b596","password":"****"}

--- response: 200 in 59 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-07392783-3bf9-4083-9309-ccb0173f0f95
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_50866f6e-9531-45d4-ac89-9a39b51e618d"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-368dd55f-88a4-46fb-af99-a0f24acb0c80

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6f8b7382dc684ff1ae943286f80779fe
X-Correlation-Id: qa-368dd55f-88a4-46fb-af99-a0f24acb0c80
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 54 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-368dd55f-88a4-46fb-af99-a0f24acb0c80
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
Location: /v1/credits/purchases/pur_6cd762c6-c864-4e74-a37f-9d9070cd895f
Content-Length: 144

{"id":"pur_6cd762c6-c864-4e74-a37f-9d9070cd895f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.866986082Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-68ac56cc-d9cc-454e-a44a-7868ea132981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68ac56cc-d9cc-454e-a44a-7868ea132981
Content-Type: application/json

--- request body ---
{"handle":"qa-b5a65281fa5a","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-68ac56cc-d9cc-454e-a44a-7868ea132981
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc1ff2e7-8aad-4b37-be0a-09e630d063f6"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-743b36a8-823a-4b57-b570-dc5ca9203257

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6f8b7382dc684ff1ae943286f80779fe
X-Correlation-Id: qa-743b36a8-823a-4b57-b570-dc5ca9203257
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-743b36a8-823a-4b57-b570-dc5ca9203257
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
Location: /v1/credits/purchases/pur_ff09ec96-7231-494c-a43a-068ed7bbef3b
Content-Length: 144

{"id":"pur_ff09ec96-7231-494c-a43a-068ed7bbef3b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.991642915Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dba842c3-f042-4fea-af1a-2d0f9f4cb822

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dba842c3-f042-4fea-af1a-2d0f9f4cb822
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dba842c3-f042-4fea-af1a-2d0f9f4cb822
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
correlation: qa-7a43fd72-61d6-420d-8cee-b4036face69a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a43fd72-61d6-420d-8cee-b4036face69a
Content-Type: application/json

--- request body ---
{"handle":"qa-b5a65281fa5a","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a43fd72-61d6-420d-8cee-b4036face69a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a43fd72-61d6-420d-8cee-b4036face69a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8b2e219-99fe-47c5-9427-ba906836ac03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8b2e219-99fe-47c5-9427-ba906836ac03
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8b2e219-99fe-47c5-9427-ba906836ac03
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
correlation: qa-c0afb652-655e-47c5-a158-e113ccc1e7f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0afb652-655e-47c5-a158-e113ccc1e7f8
Content-Type: application/json

--- request body ---
{"handle":"qa-f62686a1b596","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0afb652-655e-47c5-a158-e113ccc1e7f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0afb652-655e-47c5-a158-e113ccc1e7f8"}
```
