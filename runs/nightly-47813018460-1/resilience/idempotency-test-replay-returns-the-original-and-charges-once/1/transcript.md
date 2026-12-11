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
| 1 | `POST /v1/accounts` | 201 | 438 | `qa-a06f4a79-dc7f-4e05-99e7-e8ab48d5f3df` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-5b773100-872e-495d-a951-2bd9db89e85a` |
| 3 | `POST /v1/credits/purchases` | 201 | 62 | `qa-5ea66c38-2ff2-4077-b669-a5802e6ddf65` |
| 4 | `POST /v1/credits/purchases` | 200 | 9 | `qa-38ce0e94-e432-4427-9de7-cef055793de9` |
| 5 | `GET /v1/credits/balance` | 200 | 47 | `qa-e7dee363-355d-45e0-a121-03477aea5b10` |
| 6 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-625dd35b-7194-4926-b25b-a88f5ad01875` |
| 7 | `POST /v1/auth/token` | 401 | 13 | `qa-f1ca8c9f-935f-4fbb-b356-a9fab2011b2d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a06f4a79-dc7f-4e05-99e7-e8ab48d5f3df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a06f4a79-dc7f-4e05-99e7-e8ab48d5f3df
Content-Type: application/json

--- request body ---
{"handle":"qa-20718d59c97d","displayName":"QA 20718d59c97d","password":"****","region":"eu"}

--- response: 201 in 438 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-a06f4a79-dc7f-4e05-99e7-e8ab48d5f3df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-20718d59c97d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_43ad608e-c0f1-4bde-821c-ad9009c056cb","handle":"qa-20718d59c97d","displayName":"QA 20718d59c97d","region":"eu","role":"user","createdAt":"2026-12-07T11:44:44.698778229Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5b773100-872e-495d-a951-2bd9db89e85a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b773100-872e-495d-a951-2bd9db89e85a
Content-Type: application/json

--- request body ---
{"handle":"qa-20718d59c97d","password":"****"}

--- response: 200 in 64 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b773100-872e-495d-a951-2bd9db89e85a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_43ad608e-c0f1-4bde-821c-ad9009c056cb"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5ea66c38-2ff2-4077-b669-a5802e6ddf65

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d26d6cad6628437da63c2d44a6e2b1b5
X-Correlation-Id: qa-5ea66c38-2ff2-4077-b669-a5802e6ddf65
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 62 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ea66c38-2ff2-4077-b669-a5802e6ddf65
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
Location: /v1/credits/purchases/pur_c1161882-de52-4baa-a33f-c73e77170f18
Content-Length: 144

{"id":"pur_c1161882-de52-4baa-a33f-c73e77170f18","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.347598980Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-38ce0e94-e432-4427-9de7-cef055793de9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d26d6cad6628437da63c2d44a6e2b1b5
X-Correlation-Id: qa-38ce0e94-e432-4427-9de7-cef055793de9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-38ce0e94-e432-4427-9de7-cef055793de9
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
Location: /v1/credits/purchases/pur_c1161882-de52-4baa-a33f-c73e77170f18
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c1161882-de52-4baa-a33f-c73e77170f18","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.347598980Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-e7dee363-355d-45e0-a121-03477aea5b10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7dee363-355d-45e0-a121-03477aea5b10
Content-Type: application/json

--- response: 200 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7dee363-355d-45e0-a121-03477aea5b10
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

{"balance":15,"currency":"credits","accountId":"acc_43ad608e-c0f1-4bde-821c-ad9009c056cb"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-625dd35b-7194-4926-b25b-a88f5ad01875

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-625dd35b-7194-4926-b25b-a88f5ad01875
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-625dd35b-7194-4926-b25b-a88f5ad01875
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
correlation: qa-f1ca8c9f-935f-4fbb-b356-a9fab2011b2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1ca8c9f-935f-4fbb-b356-a9fab2011b2d
Content-Type: application/json

--- request body ---
{"handle":"qa-20718d59c97d","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1ca8c9f-935f-4fbb-b356-a9fab2011b2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1ca8c9f-935f-4fbb-b356-a9fab2011b2d"}
```
