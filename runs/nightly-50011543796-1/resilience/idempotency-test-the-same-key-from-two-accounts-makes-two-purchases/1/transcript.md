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
| 1 | `POST /v1/accounts` | 201 | 444 | `qa-61fa27be-8da6-4d95-9a90-65e715751ee4` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-b379a74b-cd7b-46e6-bc76-927682160ed3` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-6fb85bce-c5ea-4dd8-b9f3-a730ecd7074a` |
| 4 | `POST /v1/credits/purchases` | 201 | 76 | `qa-47a395ac-6179-4b3c-a277-8f9731de6e6b` |
| 5 | `POST /v1/auth/token` | 200 | 36 | `qa-4cee2fb8-d9cd-4c37-b04e-d6af834a00de` |
| 6 | `POST /v1/credits/purchases` | 201 | 15 | `qa-1e3f6e7f-6a7c-4d04-a4a6-940a8f74b8e4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-825f2bee-e6f5-41e0-be28-9d782c3dad5f` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-979d78d6-cd33-41da-890d-2bedfa2088aa` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-3a779e1a-4a41-4365-b08e-055dc6fd8a9a` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-49e5194a-3a9a-4079-a9ab-cf0858723cb9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-61fa27be-8da6-4d95-9a90-65e715751ee4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61fa27be-8da6-4d95-9a90-65e715751ee4
Content-Type: application/json

--- request body ---
{"handle":"qa-3cb8f5c2182f","displayName":"QA 3cb8f5c2182f","password":"****","region":"eu"}

--- response: 201 in 444 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-61fa27be-8da6-4d95-9a90-65e715751ee4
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
Location: /v1/accounts/qa-3cb8f5c2182f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_97c8d541-f773-4593-8b17-404627aa98f1","handle":"qa-3cb8f5c2182f","displayName":"QA 3cb8f5c2182f","region":"eu","role":"user","createdAt":"2026-12-17T08:35:44.695363918Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b379a74b-cd7b-46e6-bc76-927682160ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b379a74b-cd7b-46e6-bc76-927682160ed3
Content-Type: application/json

--- request body ---
{"handle":"qa-8561b8a9384b","displayName":"QA 8561b8a9384b","password":"****","region":"us"}

--- response: 201 in 54 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-b379a74b-cd7b-46e6-bc76-927682160ed3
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
Location: /v1/accounts/qa-8561b8a9384b
X-Served-Region: us
Content-Length: 181

{"id":"acc_cb015ff8-2c59-4d0d-895e-3f49750a5137","handle":"qa-8561b8a9384b","displayName":"QA 8561b8a9384b","region":"us","role":"user","createdAt":"2026-12-17T08:35:45.152651300Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6fb85bce-c5ea-4dd8-b9f3-a730ecd7074a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fb85bce-c5ea-4dd8-b9f3-a730ecd7074a
Content-Type: application/json

--- request body ---
{"handle":"qa-3cb8f5c2182f","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fb85bce-c5ea-4dd8-b9f3-a730ecd7074a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97c8d541-f773-4593-8b17-404627aa98f1"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-47a395ac-6179-4b3c-a277-8f9731de6e6b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6f047aa0a48749f3a3e8d7591d891553
X-Correlation-Id: qa-47a395ac-6179-4b3c-a277-8f9731de6e6b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 76 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-47a395ac-6179-4b3c-a277-8f9731de6e6b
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
Location: /v1/credits/purchases/pur_49e8b7ff-8266-4879-bd6e-8a224be77636
Content-Length: 144

{"id":"pur_49e8b7ff-8266-4879-bd6e-8a224be77636","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.319198043Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4cee2fb8-d9cd-4c37-b04e-d6af834a00de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cee2fb8-d9cd-4c37-b04e-d6af834a00de
Content-Type: application/json

--- request body ---
{"handle":"qa-8561b8a9384b","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cee2fb8-d9cd-4c37-b04e-d6af834a00de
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb015ff8-2c59-4d0d-895e-3f49750a5137"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1e3f6e7f-6a7c-4d04-a4a6-940a8f74b8e4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6f047aa0a48749f3a3e8d7591d891553
X-Correlation-Id: qa-1e3f6e7f-6a7c-4d04-a4a6-940a8f74b8e4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e3f6e7f-6a7c-4d04-a4a6-940a8f74b8e4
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
Location: /v1/credits/purchases/pur_b0938fe8-f295-4e21-9fb8-26ad29b3cf30
Content-Length: 144

{"id":"pur_b0938fe8-f295-4e21-9fb8-26ad29b3cf30","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:45.461221470Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-825f2bee-e6f5-41e0-be28-9d782c3dad5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-825f2bee-e6f5-41e0-be28-9d782c3dad5f
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-825f2bee-e6f5-41e0-be28-9d782c3dad5f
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
correlation: qa-979d78d6-cd33-41da-890d-2bedfa2088aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-979d78d6-cd33-41da-890d-2bedfa2088aa
Content-Type: application/json

--- request body ---
{"handle":"qa-8561b8a9384b","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-979d78d6-cd33-41da-890d-2bedfa2088aa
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-979d78d6-cd33-41da-890d-2bedfa2088aa"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a779e1a-4a41-4365-b08e-055dc6fd8a9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a779e1a-4a41-4365-b08e-055dc6fd8a9a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a779e1a-4a41-4365-b08e-055dc6fd8a9a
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
correlation: qa-49e5194a-3a9a-4079-a9ab-cf0858723cb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49e5194a-3a9a-4079-a9ab-cf0858723cb9
Content-Type: application/json

--- request body ---
{"handle":"qa-3cb8f5c2182f","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49e5194a-3a9a-4079-a9ab-cf0858723cb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-49e5194a-3a9a-4079-a9ab-cf0858723cb9"}
```
