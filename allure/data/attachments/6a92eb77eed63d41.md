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
| 1 | `POST /v1/accounts` | 201 | 7 | `qa-2a3c946c-36d0-491d-b8f7-2e11443ae366` |
| 2 | `POST /v1/auth/token` | 200 | 6 | `qa-fd33c635-04b5-4a57-9533-095faca67e3c` |
| 3 | `POST /v1/credits/purchases` | 201 | 4 | `qa-2d5c7574-e3be-42c5-a676-0e270f9c4f03` |
| 4 | `POST /v1/credits/purchases` | 200 | 3 | `qa-9d9df537-ba9d-488c-8dd6-521bc9acd1d8` |
| 5 | `GET /v1/credits/balance` | 200 | 4 | `qa-a3d84182-aa5a-4f05-96ed-cff32c33f84d` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f2090713-2ac4-4348-b9dc-f9dc5f6ada1a` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-792bfd93-76f0-4b13-8f2e-3855a5cca3af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2a3c946c-36d0-491d-b8f7-2e11443ae366

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a3c946c-36d0-491d-b8f7-2e11443ae366
Content-Type: application/json

--- request body ---
{"handle":"qa-bebce2b1b0de","displayName":"QA bebce2b1b0de","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a3c946c-36d0-491d-b8f7-2e11443ae366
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
Location: /v1/accounts/qa-bebce2b1b0de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd7ac4e4-f5cd-426f-9c57-7f13ce579c8b","handle":"qa-bebce2b1b0de","displayName":"QA bebce2b1b0de","region":"eu","role":"user","createdAt":"2027-01-02T09:19:47.054722203Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fd33c635-04b5-4a57-9533-095faca67e3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd33c635-04b5-4a57-9533-095faca67e3c
Content-Type: application/json

--- request body ---
{"handle":"qa-bebce2b1b0de","password":"****"}

--- response: 200 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd33c635-04b5-4a57-9533-095faca67e3c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd7ac4e4-f5cd-426f-9c57-7f13ce579c8b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2d5c7574-e3be-42c5-a676-0e270f9c4f03

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4b8b484f4f2949e18ddb843d4b1af04b
X-Correlation-Id: qa-2d5c7574-e3be-42c5-a676-0e270f9c4f03
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d5c7574-e3be-42c5-a676-0e270f9c4f03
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
Location: /v1/credits/purchases/pur_0cebb260-b3ba-46cf-9a7a-abf7bf7eb849
Content-Length: 144

{"id":"pur_0cebb260-b3ba-46cf-9a7a-abf7bf7eb849","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:47.074946932Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9d9df537-ba9d-488c-8dd6-521bc9acd1d8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4b8b484f4f2949e18ddb843d4b1af04b
X-Correlation-Id: qa-9d9df537-ba9d-488c-8dd6-521bc9acd1d8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d9df537-ba9d-488c-8dd6-521bc9acd1d8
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
Location: /v1/credits/purchases/pur_0cebb260-b3ba-46cf-9a7a-abf7bf7eb849
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_0cebb260-b3ba-46cf-9a7a-abf7bf7eb849","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-02T09:19:47.074946932Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-a3d84182-aa5a-4f05-96ed-cff32c33f84d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3d84182-aa5a-4f05-96ed-cff32c33f84d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3d84182-aa5a-4f05-96ed-cff32c33f84d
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

{"balance":15,"currency":"credits","accountId":"acc_dd7ac4e4-f5cd-426f-9c57-7f13ce579c8b"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2090713-2ac4-4348-b9dc-f9dc5f6ada1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2090713-2ac4-4348-b9dc-f9dc5f6ada1a
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2090713-2ac4-4348-b9dc-f9dc5f6ada1a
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
correlation: qa-792bfd93-76f0-4b13-8f2e-3855a5cca3af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-792bfd93-76f0-4b13-8f2e-3855a5cca3af
Content-Type: application/json

--- request body ---
{"handle":"qa-bebce2b1b0de","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-792bfd93-76f0-4b13-8f2e-3855a5cca3af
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-792bfd93-76f0-4b13-8f2e-3855a5cca3af"}
```
