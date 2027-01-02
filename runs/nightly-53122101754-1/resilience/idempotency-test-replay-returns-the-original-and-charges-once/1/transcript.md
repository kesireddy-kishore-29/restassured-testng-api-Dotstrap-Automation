# Transcript: Same key + same body replays the original purchase

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#replayReturnsTheOriginalAndChargesOnce` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 450 | `qa-bb713e2e-64cf-4783-8357-62dcb6404fe2` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-171d9f74-0c2d-42a0-9a77-b3d2dd60c31c` |
| 3 | `POST /v1/credits/purchases` | 201 | 46 | `qa-0936c59f-d1db-4789-a463-7d0c5d7df624` |
| 4 | `POST /v1/credits/purchases` | 200 | 21 | `qa-f5303df4-1163-486e-b465-1532b002d433` |
| 5 | `GET /v1/credits/balance` | 200 | 44 | `qa-7abfcc67-566f-41cd-86e6-f9fa51f74716` |
| 6 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-30f5db80-52f4-4d1c-a4d2-cb0bdd3fc4bf` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-f0ac555d-371c-4bf8-848f-02a290ad4ff3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bb713e2e-64cf-4783-8357-62dcb6404fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb713e2e-64cf-4783-8357-62dcb6404fe2
Content-Type: application/json

--- request body ---
{"handle":"qa-16408a06da72","displayName":"QA 16408a06da72","password":"****","region":"eu"}

--- response: 201 in 450 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb713e2e-64cf-4783-8357-62dcb6404fe2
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
Location: /v1/accounts/qa-16408a06da72
X-Served-Region: eu
Content-Length: 181

{"id":"acc_245fe306-6e11-41d2-961c-e26a337890c7","handle":"qa-16408a06da72","displayName":"QA 16408a06da72","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.042012522Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-171d9f74-0c2d-42a0-9a77-b3d2dd60c31c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171d9f74-0c2d-42a0-9a77-b3d2dd60c31c
Content-Type: application/json

--- request body ---
{"handle":"qa-16408a06da72","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-171d9f74-0c2d-42a0-9a77-b3d2dd60c31c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_245fe306-6e11-41d2-961c-e26a337890c7"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0936c59f-d1db-4789-a463-7d0c5d7df624

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab5df6014ac240d2b66af9913293d782
X-Correlation-Id: qa-0936c59f-d1db-4789-a463-7d0c5d7df624
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 46 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0936c59f-d1db-4789-a463-7d0c5d7df624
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
Location: /v1/credits/purchases/pur_fe29e704-fdc1-4e31-b0ea-2ac07a3a4aca
Content-Length: 144

{"id":"pur_fe29e704-fdc1-4e31-b0ea-2ac07a3a4aca","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.613828691Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f5303df4-1163-486e-b465-1532b002d433

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab5df6014ac240d2b66af9913293d782
X-Correlation-Id: qa-f5303df4-1163-486e-b465-1532b002d433
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5303df4-1163-486e-b465-1532b002d433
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
Location: /v1/credits/purchases/pur_fe29e704-fdc1-4e31-b0ea-2ac07a3a4aca
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_fe29e704-fdc1-4e31-b0ea-2ac07a3a4aca","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.613828691Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-7abfcc67-566f-41cd-86e6-f9fa51f74716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7abfcc67-566f-41cd-86e6-f9fa51f74716
Content-Type: application/json

--- response: 200 in 44 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7abfcc67-566f-41cd-86e6-f9fa51f74716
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

{"balance":15,"currency":"credits","accountId":"acc_245fe306-6e11-41d2-961c-e26a337890c7"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30f5db80-52f4-4d1c-a4d2-cb0bdd3fc4bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30f5db80-52f4-4d1c-a4d2-cb0bdd3fc4bf
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30f5db80-52f4-4d1c-a4d2-cb0bdd3fc4bf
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
correlation: qa-f0ac555d-371c-4bf8-848f-02a290ad4ff3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0ac555d-371c-4bf8-848f-02a290ad4ff3
Content-Type: application/json

--- request body ---
{"handle":"qa-16408a06da72","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0ac555d-371c-4bf8-848f-02a290ad4ff3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0ac555d-371c-4bf8-848f-02a290ad4ff3"}
```
