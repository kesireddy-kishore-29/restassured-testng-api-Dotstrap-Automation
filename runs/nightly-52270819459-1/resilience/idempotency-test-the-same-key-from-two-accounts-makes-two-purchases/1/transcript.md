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
| 1 | `POST /v1/accounts` | 201 | 7 | `qa-c67d69ae-7d65-4ca0-b69e-f4ce87b8c0b2` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-07cf0fa3-1766-49ca-aa3d-b4e85381e57f` |
| 3 | `POST /v1/auth/token` | 200 | 8 | `qa-9805153a-3935-4c98-a91b-fe16fe316bf0` |
| 4 | `POST /v1/credits/purchases` | 201 | 4 | `qa-71942129-22b5-48b5-ad2b-32b96acf4181` |
| 5 | `POST /v1/auth/token` | 200 | 7 | `qa-47a10aa8-9300-4b3c-9259-21bbedbfb107` |
| 6 | `POST /v1/credits/purchases` | 201 | 5 | `qa-3945b1f3-d162-4e25-beda-651d87a7e355` |
| 7 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-62419da8-254b-40b3-ad8e-c11ab35b7cc5` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-36fb27d4-d7e3-4dcd-8fee-a2efe8722731` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-dff2ddac-b6fe-4fa8-af43-d103fbcc5601` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-012b4586-c541-4599-8f2e-564738cc5b88` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c67d69ae-7d65-4ca0-b69e-f4ce87b8c0b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c67d69ae-7d65-4ca0-b69e-f4ce87b8c0b2
Content-Type: application/json

--- request body ---
{"handle":"qa-3e943900b37c","displayName":"QA 3e943900b37c","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c67d69ae-7d65-4ca0-b69e-f4ce87b8c0b2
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
Location: /v1/accounts/qa-3e943900b37c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40e954aa-7fb3-402c-aa22-f66fd0a717c3","handle":"qa-3e943900b37c","displayName":"QA 3e943900b37c","region":"eu","role":"user","createdAt":"2026-12-28T09:57:30.547315185Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-07cf0fa3-1766-49ca-aa3d-b4e85381e57f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07cf0fa3-1766-49ca-aa3d-b4e85381e57f
Content-Type: application/json

--- request body ---
{"handle":"qa-7d8518d014c2","displayName":"QA 7d8518d014c2","password":"****","region":"us"}

--- response: 201 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-07cf0fa3-1766-49ca-aa3d-b4e85381e57f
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
Location: /v1/accounts/qa-7d8518d014c2
X-Served-Region: us
Content-Length: 181

{"id":"acc_91930186-5779-478a-8d07-dcf8d2f005a0","handle":"qa-7d8518d014c2","displayName":"QA 7d8518d014c2","region":"us","role":"user","createdAt":"2026-12-28T09:57:30.562178739Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9805153a-3935-4c98-a91b-fe16fe316bf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9805153a-3935-4c98-a91b-fe16fe316bf0
Content-Type: application/json

--- request body ---
{"handle":"qa-3e943900b37c","password":"****"}

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-9805153a-3935-4c98-a91b-fe16fe316bf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40e954aa-7fb3-402c-aa22-f66fd0a717c3"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-71942129-22b5-48b5-ad2b-32b96acf4181

--- request headers ---
Accept: application/json
Idempotency-Key: qa-acdc91b66d1249ea9ddcc34241f32858
X-Correlation-Id: qa-71942129-22b5-48b5-ad2b-32b96acf4181
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-71942129-22b5-48b5-ad2b-32b96acf4181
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
Location: /v1/credits/purchases/pur_c72f5704-95c3-4db1-b508-12bbe77aa96d
Content-Length: 144

{"id":"pur_c72f5704-95c3-4db1-b508-12bbe77aa96d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:30.583893986Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-47a10aa8-9300-4b3c-9259-21bbedbfb107

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47a10aa8-9300-4b3c-9259-21bbedbfb107
Content-Type: application/json

--- request body ---
{"handle":"qa-7d8518d014c2","password":"****"}

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-47a10aa8-9300-4b3c-9259-21bbedbfb107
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_91930186-5779-478a-8d07-dcf8d2f005a0"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3945b1f3-d162-4e25-beda-651d87a7e355

--- request headers ---
Accept: application/json
Idempotency-Key: qa-acdc91b66d1249ea9ddcc34241f32858
X-Correlation-Id: qa-3945b1f3-d162-4e25-beda-651d87a7e355
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-3945b1f3-d162-4e25-beda-651d87a7e355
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
Location: /v1/credits/purchases/pur_9cfe4bd4-d044-4498-8c6a-8d4bf0ae3b78
Content-Length: 144

{"id":"pur_9cfe4bd4-d044-4498-8c6a-8d4bf0ae3b78","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:30.606228617Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-62419da8-254b-40b3-ad8e-c11ab35b7cc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62419da8-254b-40b3-ad8e-c11ab35b7cc5
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-62419da8-254b-40b3-ad8e-c11ab35b7cc5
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
correlation: qa-36fb27d4-d7e3-4dcd-8fee-a2efe8722731

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36fb27d4-d7e3-4dcd-8fee-a2efe8722731
Content-Type: application/json

--- request body ---
{"handle":"qa-7d8518d014c2","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36fb27d4-d7e3-4dcd-8fee-a2efe8722731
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36fb27d4-d7e3-4dcd-8fee-a2efe8722731"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dff2ddac-b6fe-4fa8-af43-d103fbcc5601

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dff2ddac-b6fe-4fa8-af43-d103fbcc5601
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dff2ddac-b6fe-4fa8-af43-d103fbcc5601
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
correlation: qa-012b4586-c541-4599-8f2e-564738cc5b88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-012b4586-c541-4599-8f2e-564738cc5b88
Content-Type: application/json

--- request body ---
{"handle":"qa-3e943900b37c","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-012b4586-c541-4599-8f2e-564738cc5b88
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-012b4586-c541-4599-8f2e-564738cc5b88"}
```
