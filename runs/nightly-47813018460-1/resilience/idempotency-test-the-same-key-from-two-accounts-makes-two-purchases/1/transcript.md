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
| 1 | `POST /v1/accounts` | 201 | 445 | `qa-7be46baf-17fb-4983-b0ae-7adea8fb6dac` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-e20f19b5-fd3d-4d23-a888-a93f4e73421e` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-6b01cd6e-adac-41b4-b267-ffd843d9c815` |
| 4 | `POST /v1/credits/purchases` | 201 | 45 | `qa-dd2253b8-17bf-4ca8-87d3-c9c21f7e1a28` |
| 5 | `POST /v1/auth/token` | 200 | 26 | `qa-58e3fae2-32f3-4779-ab77-dcfc981b9a70` |
| 6 | `POST /v1/credits/purchases` | 201 | 15 | `qa-632aa919-779e-4faf-8618-7c27f022e965` |
| 7 | `DELETE /v1/accounts/me` | 204 | 50 | `qa-e4cbf4b6-0d5b-4454-b3b2-15883735efb8` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-10a79ac6-3d61-4af5-b755-4d30af47334d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-0a17737c-4496-4f5a-9246-daa1ebd21d39` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-4c53d1c9-3def-4f66-a159-3859bdc1968d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7be46baf-17fb-4983-b0ae-7adea8fb6dac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7be46baf-17fb-4983-b0ae-7adea8fb6dac
Content-Type: application/json

--- request body ---
{"handle":"qa-65597db4c44d","displayName":"QA 65597db4c44d","password":"****","region":"eu"}

--- response: 201 in 445 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7be46baf-17fb-4983-b0ae-7adea8fb6dac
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
Location: /v1/accounts/qa-65597db4c44d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_17cad558-012e-42f4-9ee4-48008699703a","handle":"qa-65597db4c44d","displayName":"QA 65597db4c44d","region":"eu","role":"user","createdAt":"2026-12-07T11:44:44.687016344Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e20f19b5-fd3d-4d23-a888-a93f4e73421e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e20f19b5-fd3d-4d23-a888-a93f4e73421e
Content-Type: application/json

--- request body ---
{"handle":"qa-453e8159575a","displayName":"QA 453e8159575a","password":"****","region":"us"}

--- response: 201 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-e20f19b5-fd3d-4d23-a888-a93f4e73421e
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
Location: /v1/accounts/qa-453e8159575a
X-Served-Region: us
Content-Length: 181

{"id":"acc_b68d731e-2e12-4e64-9f5d-b8d283c65a25","handle":"qa-453e8159575a","displayName":"QA 453e8159575a","region":"us","role":"user","createdAt":"2026-12-07T11:44:45.151384414Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6b01cd6e-adac-41b4-b267-ffd843d9c815

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b01cd6e-adac-41b4-b267-ffd843d9c815
Content-Type: application/json

--- request body ---
{"handle":"qa-65597db4c44d","password":"****"}

--- response: 200 in 55 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b01cd6e-adac-41b4-b267-ffd843d9c815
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_17cad558-012e-42f4-9ee4-48008699703a"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dd2253b8-17bf-4ca8-87d3-c9c21f7e1a28

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b65cea143dc94db0bc3c105660d6ea45
X-Correlation-Id: qa-dd2253b8-17bf-4ca8-87d3-c9c21f7e1a28
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd2253b8-17bf-4ca8-87d3-c9c21f7e1a28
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
Location: /v1/credits/purchases/pur_441826ca-6bf7-4e6c-a593-054d837c5982
Content-Length: 144

{"id":"pur_441826ca-6bf7-4e6c-a593-054d837c5982","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.349357373Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-58e3fae2-32f3-4779-ab77-dcfc981b9a70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e3fae2-32f3-4779-ab77-dcfc981b9a70
Content-Type: application/json

--- request body ---
{"handle":"qa-453e8159575a","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e3fae2-32f3-4779-ab77-dcfc981b9a70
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b68d731e-2e12-4e64-9f5d-b8d283c65a25"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-632aa919-779e-4faf-8618-7c27f022e965

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b65cea143dc94db0bc3c105660d6ea45
X-Correlation-Id: qa-632aa919-779e-4faf-8618-7c27f022e965
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-632aa919-779e-4faf-8618-7c27f022e965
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
Location: /v1/credits/purchases/pur_9c7cfa3e-b795-4d3c-96b4-d96ca206963c
Content-Length: 144

{"id":"pur_9c7cfa3e-b795-4d3c-96b4-d96ca206963c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.452829628Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4cbf4b6-0d5b-4454-b3b2-15883735efb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4cbf4b6-0d5b-4454-b3b2-15883735efb8
Content-Type: application/json

--- response: 204 in 50 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4cbf4b6-0d5b-4454-b3b2-15883735efb8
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
correlation: qa-10a79ac6-3d61-4af5-b755-4d30af47334d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10a79ac6-3d61-4af5-b755-4d30af47334d
Content-Type: application/json

--- request body ---
{"handle":"qa-453e8159575a","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10a79ac6-3d61-4af5-b755-4d30af47334d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-10a79ac6-3d61-4af5-b755-4d30af47334d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a17737c-4496-4f5a-9246-daa1ebd21d39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a17737c-4496-4f5a-9246-daa1ebd21d39
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a17737c-4496-4f5a-9246-daa1ebd21d39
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
correlation: qa-4c53d1c9-3def-4f66-a159-3859bdc1968d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c53d1c9-3def-4f66-a159-3859bdc1968d
Content-Type: application/json

--- request body ---
{"handle":"qa-65597db4c44d","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c53d1c9-3def-4f66-a159-3859bdc1968d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c53d1c9-3def-4f66-a159-3859bdc1968d"}
```
