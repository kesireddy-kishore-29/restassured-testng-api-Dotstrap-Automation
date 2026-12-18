# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 77 | `qa-97cc73ac-7982-44a3-82e4-9282562f79c8` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-5fe7932b-d973-469c-9f54-6bd220f89608` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-e69b825a-ea30-49e8-9104-328dbc6b55d1` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-251fe5f4-0629-4378-8f22-9aac164d41ae` |
| 5 | `POST /v1/accounts` | 503 | 12 | `qa-b6cfcf16-1faa-4d39-80ae-75d33a892d26` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-ee8edb78-39db-4584-aa78-cfdbc7ea93b3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-70d5b215-93d2-4acf-a389-c00d34700231` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-6d03c075-5fc8-4940-9f54-2fa7668682ae` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-ddb8eea3-cad8-4be6-89c4-6e18787b8c8e` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-15977fdb-4484-4f80-aa19-d23e860a0e15` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-97cc73ac-7982-44a3-82e4-9282562f79c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97cc73ac-7982-44a3-82e4-9282562f79c8
Content-Type: application/json

--- request body ---
{"handle":"qa-ea78f2c98aea","displayName":"QA ea78f2c98aea","password":"****","region":"eu"}

--- response: 201 in 77 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-97cc73ac-7982-44a3-82e4-9282562f79c8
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
Location: /v1/accounts/qa-ea78f2c98aea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1167083-e788-4846-ba64-5cf41395c1e5","handle":"qa-ea78f2c98aea","displayName":"QA ea78f2c98aea","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.832288491Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5fe7932b-d973-469c-9f54-6bd220f89608

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fe7932b-d973-469c-9f54-6bd220f89608
Content-Type: application/json

--- request body ---
{"handle":"qa-6b9df64284be","displayName":"QA 6b9df64284be","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fe7932b-d973-469c-9f54-6bd220f89608
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Location: /v1/accounts/qa-6b9df64284be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_34657e67-ec14-4866-943c-14176615a099","handle":"qa-6b9df64284be","displayName":"QA 6b9df64284be","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.898391316Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e69b825a-ea30-49e8-9104-328dbc6b55d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e69b825a-ea30-49e8-9104-328dbc6b55d1
Content-Type: application/json

--- request body ---
{"handle":"qa-ea78f2c98aea","password":"****"}

--- response: 200 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-e69b825a-ea30-49e8-9104-328dbc6b55d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1167083-e788-4846-ba64-5cf41395c1e5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-251fe5f4-0629-4378-8f22-9aac164d41ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-251fe5f4-0629-4378-8f22-9aac164d41ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6b9df64284be","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-251fe5f4-0629-4378-8f22-9aac164d41ae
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
Location: /v1/conversations/cnv_f3c2ae96-efa0-470f-bc71-2207c5317225
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f3c2ae96-efa0-470f-bc71-2207c5317225","subject":"Error contract","status":"open","region":"eu","participants":["qa-ea78f2c98aea","qa-6b9df64284be"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.005138865Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-b6cfcf16-1faa-4d39-80ae-75d33a892d26

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f156f375-1d5f-4982-aa68-f22786f55e27
X-Correlation-Id: qa-b6cfcf16-1faa-4d39-80ae-75d33a892d26
Content-Type: application/json

--- request body ---
{"handle":"qa-93506b6f6ce4","displayName":"QA 93506b6f6ce4","password":"****","region":"eu"}

--- response: 503 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6cfcf16-1faa-4d39-80ae-75d33a892d26
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-b6cfcf16-1faa-4d39-80ae-75d33a892d26"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ee8edb78-39db-4584-aa78-cfdbc7ea93b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee8edb78-39db-4584-aa78-cfdbc7ea93b3
Content-Type: application/json

--- request body ---
{"handle":"qa-6b9df64284be","password":"****"}

--- response: 200 in 58 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee8edb78-39db-4584-aa78-cfdbc7ea93b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_34657e67-ec14-4866-943c-14176615a099"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70d5b215-93d2-4acf-a389-c00d34700231

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70d5b215-93d2-4acf-a389-c00d34700231
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70d5b215-93d2-4acf-a389-c00d34700231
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-6d03c075-5fc8-4940-9f54-2fa7668682ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d03c075-5fc8-4940-9f54-2fa7668682ae
Content-Type: application/json

--- request body ---
{"handle":"qa-6b9df64284be","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d03c075-5fc8-4940-9f54-2fa7668682ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d03c075-5fc8-4940-9f54-2fa7668682ae"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ddb8eea3-cad8-4be6-89c4-6e18787b8c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddb8eea3-cad8-4be6-89c4-6e18787b8c8e
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ddb8eea3-cad8-4be6-89c4-6e18787b8c8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-15977fdb-4484-4f80-aa19-d23e860a0e15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15977fdb-4484-4f80-aa19-d23e860a0e15
Content-Type: application/json

--- request body ---
{"handle":"qa-ea78f2c98aea","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15977fdb-4484-4f80-aa19-d23e860a0e15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15977fdb-4484-4f80-aa19-d23e860a0e15"}
```
