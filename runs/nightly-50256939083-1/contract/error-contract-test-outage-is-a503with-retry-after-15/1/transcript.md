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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-1c5e35f8-81e0-436c-91d7-8dfcc8bc9b7c` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-d6e7cba5-7310-4c09-babe-070eb654d56b` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-4a6cb820-7066-46b3-af94-79da99a1795e` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-3c96ffb3-13e5-4e19-a6c2-d5b6a4e1cfb7` |
| 5 | `POST /v1/credits/purchases` | 503 | 17 | `qa-c62cd184-78ee-4eab-98e2-997b593def35` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-56495302-72af-4828-aee2-ad61d9679e6f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-af42aae1-8b07-4e95-8d7f-c83de24c20b1` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-e454131d-1313-4e58-a718-0fd4508cf763` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-1c90e9c0-b6a1-41fe-916e-6e90a627b19f` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-978145a3-4b81-416a-998c-849a38da0206` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1c5e35f8-81e0-436c-91d7-8dfcc8bc9b7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c5e35f8-81e0-436c-91d7-8dfcc8bc9b7c
Content-Type: application/json

--- request body ---
{"handle":"qa-3236d789404a","displayName":"QA 3236d789404a","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c5e35f8-81e0-436c-91d7-8dfcc8bc9b7c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Location: /v1/accounts/qa-3236d789404a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_95dcbf20-5780-4a87-9c45-a2181aefd58f","handle":"qa-3236d789404a","displayName":"QA 3236d789404a","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.599528746Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d6e7cba5-7310-4c09-babe-070eb654d56b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e7cba5-7310-4c09-babe-070eb654d56b
Content-Type: application/json

--- request body ---
{"handle":"qa-2ab18c94d865","displayName":"QA 2ab18c94d865","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6e7cba5-7310-4c09-babe-070eb654d56b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 8
Location: /v1/accounts/qa-2ab18c94d865
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5195316f-61b9-45c9-9231-dd39a08c40b6","handle":"qa-2ab18c94d865","displayName":"QA 2ab18c94d865","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.653680375Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4a6cb820-7066-46b3-af94-79da99a1795e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a6cb820-7066-46b3-af94-79da99a1795e
Content-Type: application/json

--- request body ---
{"handle":"qa-3236d789404a","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a6cb820-7066-46b3-af94-79da99a1795e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_95dcbf20-5780-4a87-9c45-a2181aefd58f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3c96ffb3-13e5-4e19-a6c2-d5b6a4e1cfb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c96ffb3-13e5-4e19-a6c2-d5b6a4e1cfb7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2ab18c94d865","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c96ffb3-13e5-4e19-a6c2-d5b6a4e1cfb7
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
Location: /v1/conversations/cnv_a9d7fa02-f3f7-4684-b2ca-82a04a1d6408
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a9d7fa02-f3f7-4684-b2ca-82a04a1d6408","subject":"Error contract","status":"open","region":"eu","participants":["qa-3236d789404a","qa-2ab18c94d865"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.717312900Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c62cd184-78ee-4eab-98e2-997b593def35

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
Idempotency-Key: qa-6ce5f9ae27cd48f280c043efe079a814
X-Fault-Key: 1901e01a-28d2-41b8-a235-158c6c90834d
X-Correlation-Id: qa-c62cd184-78ee-4eab-98e2-997b593def35
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c62cd184-78ee-4eab-98e2-997b593def35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-c62cd184-78ee-4eab-98e2-997b593def35"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-56495302-72af-4828-aee2-ad61d9679e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56495302-72af-4828-aee2-ad61d9679e6f
Content-Type: application/json

--- request body ---
{"handle":"qa-2ab18c94d865","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-56495302-72af-4828-aee2-ad61d9679e6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5195316f-61b9-45c9-9231-dd39a08c40b6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af42aae1-8b07-4e95-8d7f-c83de24c20b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af42aae1-8b07-4e95-8d7f-c83de24c20b1
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af42aae1-8b07-4e95-8d7f-c83de24c20b1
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
correlation: qa-e454131d-1313-4e58-a718-0fd4508cf763

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e454131d-1313-4e58-a718-0fd4508cf763
Content-Type: application/json

--- request body ---
{"handle":"qa-2ab18c94d865","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e454131d-1313-4e58-a718-0fd4508cf763
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e454131d-1313-4e58-a718-0fd4508cf763"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c90e9c0-b6a1-41fe-916e-6e90a627b19f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c90e9c0-b6a1-41fe-916e-6e90a627b19f
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c90e9c0-b6a1-41fe-916e-6e90a627b19f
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
correlation: qa-978145a3-4b81-416a-998c-849a38da0206

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-978145a3-4b81-416a-998c-849a38da0206
Content-Type: application/json

--- request body ---
{"handle":"qa-3236d789404a","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-978145a3-4b81-416a-998c-849a38da0206
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-978145a3-4b81-416a-998c-849a38da0206"}
```
