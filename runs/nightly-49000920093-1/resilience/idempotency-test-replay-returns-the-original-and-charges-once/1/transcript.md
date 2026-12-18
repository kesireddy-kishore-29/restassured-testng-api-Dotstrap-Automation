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
| 1 | `POST /v1/accounts` | 201 | 323 | `qa-87b0d6f5-13e6-48a4-8917-5027e704f06d` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-04f33a42-e127-45a9-9f54-641c2e3e248d` |
| 3 | `POST /v1/credits/purchases` | 201 | 52 | `qa-21b5960b-ebd3-44f0-8940-5c4327983be1` |
| 4 | `POST /v1/credits/purchases` | 200 | 20 | `qa-ac096a55-e803-49c4-b142-5d1e0eee2120` |
| 5 | `GET /v1/credits/balance` | 200 | 34 | `qa-2b69f52e-ca50-4f5d-8737-d477a710fb43` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-538bc86a-0bf1-4934-9c06-0fffb4b8bad3` |
| 7 | `POST /v1/auth/token` | 401 | 13 | `qa-61d68438-3fe2-47dc-86b1-ad40477621ef` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-87b0d6f5-13e6-48a4-8917-5027e704f06d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87b0d6f5-13e6-48a4-8917-5027e704f06d
Content-Type: application/json

--- request body ---
{"handle":"qa-7f0d6d4fca90","displayName":"QA 7f0d6d4fca90","password":"****","region":"eu"}

--- response: 201 in 323 ms ---
Date: Sat, 12 Dec 2026 16:59:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-87b0d6f5-13e6-48a4-8917-5027e704f06d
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
Location: /v1/accounts/qa-7f0d6d4fca90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cec214f1-bc24-494c-bf8e-051161a425ee","handle":"qa-7f0d6d4fca90","displayName":"QA 7f0d6d4fca90","region":"eu","role":"user","createdAt":"2026-12-12T16:59:59.797746030Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-04f33a42-e127-45a9-9f54-641c2e3e248d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04f33a42-e127-45a9-9f54-641c2e3e248d
Content-Type: application/json

--- request body ---
{"handle":"qa-7f0d6d4fca90","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-04f33a42-e127-45a9-9f54-641c2e3e248d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cec214f1-bc24-494c-bf8e-051161a425ee"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-21b5960b-ebd3-44f0-8940-5c4327983be1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f5b9900a4365458f81a6e49168184e4e
X-Correlation-Id: qa-21b5960b-ebd3-44f0-8940-5c4327983be1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 52 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-21b5960b-ebd3-44f0-8940-5c4327983be1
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
Location: /v1/credits/purchases/pur_8dfdd35a-a5a4-4532-a84f-a4178de578bd
Content-Length: 144

{"id":"pur_8dfdd35a-a5a4-4532-a84f-a4178de578bd","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.199184140Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ac096a55-e803-49c4-b142-5d1e0eee2120

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f5b9900a4365458f81a6e49168184e4e
X-Correlation-Id: qa-ac096a55-e803-49c4-b142-5d1e0eee2120
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac096a55-e803-49c4-b142-5d1e0eee2120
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
Location: /v1/credits/purchases/pur_8dfdd35a-a5a4-4532-a84f-a4178de578bd
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_8dfdd35a-a5a4-4532-a84f-a4178de578bd","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.199184140Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-2b69f52e-ca50-4f5d-8737-d477a710fb43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b69f52e-ca50-4f5d-8737-d477a710fb43
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b69f52e-ca50-4f5d-8737-d477a710fb43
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

{"balance":15,"currency":"credits","accountId":"acc_cec214f1-bc24-494c-bf8e-051161a425ee"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-538bc86a-0bf1-4934-9c06-0fffb4b8bad3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-538bc86a-0bf1-4934-9c06-0fffb4b8bad3
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-538bc86a-0bf1-4934-9c06-0fffb4b8bad3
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
correlation: qa-61d68438-3fe2-47dc-86b1-ad40477621ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61d68438-3fe2-47dc-86b1-ad40477621ef
Content-Type: application/json

--- request body ---
{"handle":"qa-7f0d6d4fca90","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61d68438-3fe2-47dc-86b1-ad40477621ef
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-61d68438-3fe2-47dc-86b1-ad40477621ef"}
```
