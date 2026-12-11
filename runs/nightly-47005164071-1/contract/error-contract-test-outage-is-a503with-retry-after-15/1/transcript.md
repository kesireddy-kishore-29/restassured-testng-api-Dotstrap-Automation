# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-2d994387-7a53-4a8a-b300-3b34ea138ecd` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-f181e5ed-7ff6-4ba7-acd7-999b4d251d51` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-244a0ece-43bb-42b3-8c0b-7a5fb366ca0a` |
| 4 | `POST /v1/conversations` | 201 | 35 | `qa-7f78d70c-db9d-470f-9963-aff50c703cc7` |
| 5 | `POST /v1/credits/purchases` | 503 | 4 | `qa-785c9093-c5ad-4551-aeae-2f74f93d9be1` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-a8c806f8-1feb-4a51-98cf-e963b82fff30` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-d30b2324-9190-44fe-b33b-874e0403e188` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-852b9fca-fe2c-4e14-9ddb-fa0a6d5a9ce5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-a7e00cdf-7fde-4937-beba-01b95f0ce160` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-f1b10aea-cccc-455d-9f8e-51540ab66b76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2d994387-7a53-4a8a-b300-3b34ea138ecd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d994387-7a53-4a8a-b300-3b34ea138ecd
Content-Type: application/json

--- request body ---
{"handle":"qa-5548f1161785","displayName":"QA 5548f1161785","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d994387-7a53-4a8a-b300-3b34ea138ecd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 8
Location: /v1/accounts/qa-5548f1161785
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3cffe61f-5845-472c-8a3d-4827bc665f57","handle":"qa-5548f1161785","displayName":"QA 5548f1161785","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.956031634Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f181e5ed-7ff6-4ba7-acd7-999b4d251d51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f181e5ed-7ff6-4ba7-acd7-999b4d251d51
Content-Type: application/json

--- request body ---
{"handle":"qa-7c54efa64648","displayName":"QA 7c54efa64648","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f181e5ed-7ff6-4ba7-acd7-999b4d251d51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 8
Location: /v1/accounts/qa-7c54efa64648
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55c5c794-b163-4d1d-8be7-b2a6a4762d52","handle":"qa-7c54efa64648","displayName":"QA 7c54efa64648","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.010852412Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-244a0ece-43bb-42b3-8c0b-7a5fb366ca0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-244a0ece-43bb-42b3-8c0b-7a5fb366ca0a
Content-Type: application/json

--- request body ---
{"handle":"qa-5548f1161785","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-244a0ece-43bb-42b3-8c0b-7a5fb366ca0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3cffe61f-5845-472c-8a3d-4827bc665f57"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7f78d70c-db9d-470f-9963-aff50c703cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f78d70c-db9d-470f-9963-aff50c703cc7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7c54efa64648","subject":"Error contract","message":"Hi"}

--- response: 201 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f78d70c-db9d-470f-9963-aff50c703cc7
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
Location: /v1/conversations/cnv_bb795fb0-4aad-4d08-8e3a-b16468612d83
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bb795fb0-4aad-4d08-8e3a-b16468612d83","subject":"Error contract","status":"open","region":"eu","participants":["qa-5548f1161785","qa-7c54efa64648"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:42.085434904Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-785c9093-c5ad-4551-aeae-2f74f93d9be1

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 04daab53-38c6-4326-b578-410e89444afc
Idempotency-Key: qa-37c6ee4e7c8141c585bfc43434dad93c
X-Correlation-Id: qa-785c9093-c5ad-4551-aeae-2f74f93d9be1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-785c9093-c5ad-4551-aeae-2f74f93d9be1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-785c9093-c5ad-4551-aeae-2f74f93d9be1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a8c806f8-1feb-4a51-98cf-e963b82fff30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8c806f8-1feb-4a51-98cf-e963b82fff30
Content-Type: application/json

--- request body ---
{"handle":"qa-7c54efa64648","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8c806f8-1feb-4a51-98cf-e963b82fff30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55c5c794-b163-4d1d-8be7-b2a6a4762d52"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d30b2324-9190-44fe-b33b-874e0403e188

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d30b2324-9190-44fe-b33b-874e0403e188
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d30b2324-9190-44fe-b33b-874e0403e188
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
correlation: qa-852b9fca-fe2c-4e14-9ddb-fa0a6d5a9ce5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-852b9fca-fe2c-4e14-9ddb-fa0a6d5a9ce5
Content-Type: application/json

--- request body ---
{"handle":"qa-7c54efa64648","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-852b9fca-fe2c-4e14-9ddb-fa0a6d5a9ce5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-852b9fca-fe2c-4e14-9ddb-fa0a6d5a9ce5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a7e00cdf-7fde-4937-beba-01b95f0ce160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7e00cdf-7fde-4937-beba-01b95f0ce160
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a7e00cdf-7fde-4937-beba-01b95f0ce160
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
correlation: qa-f1b10aea-cccc-455d-9f8e-51540ab66b76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1b10aea-cccc-455d-9f8e-51540ab66b76
Content-Type: application/json

--- request body ---
{"handle":"qa-5548f1161785","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1b10aea-cccc-455d-9f8e-51540ab66b76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1b10aea-cccc-455d-9f8e-51540ab66b76"}
```
