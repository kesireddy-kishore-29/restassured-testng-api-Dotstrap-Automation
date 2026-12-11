# Transcript: A lost response is retried with the same key and the purchase is charged once

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#lostResponseIsRetriedWithoutDoubleCharging` |
| Features | FEAT-RES-01, FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-262c5859-83c3-4c99-ad86-76c36d108e78` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-0963d28b-b468-4f06-9a5b-d19967aaed6c` |
| 3 | `POST /v1/credits/purchases` | 503 | 12 | `qa-9d681104-3bad-4d42-b87e-b3c468971f67` |
| 4 | `POST /v1/credits/purchases` | 200 | 12 | `qa-39c7d5ad-7b17-493b-b3e7-032f35db6f81` |
| 5 | `GET /v1/credits/ledger` | 200 | 23 | `qa-e2ab6246-5c08-4261-a648-bdf0abed437d` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0df8306b-d1af-456c-8d6c-29f700a15b05` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-5efdc3f7-2181-4d9e-ad3e-08b50be8cbdb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-262c5859-83c3-4c99-ad86-76c36d108e78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-262c5859-83c3-4c99-ad86-76c36d108e78
Content-Type: application/json

--- request body ---
{"handle":"qa-a9c4a90cc9ba","displayName":"QA a9c4a90cc9ba","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-262c5859-83c3-4c99-ad86-76c36d108e78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-a9c4a90cc9ba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a7e6f00-c710-4b86-af3d-9425ad0de7a0","handle":"qa-a9c4a90cc9ba","displayName":"QA a9c4a90cc9ba","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.000467260Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0963d28b-b468-4f06-9a5b-d19967aaed6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0963d28b-b468-4f06-9a5b-d19967aaed6c
Content-Type: application/json

--- request body ---
{"handle":"qa-a9c4a90cc9ba","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0963d28b-b468-4f06-9a5b-d19967aaed6c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a7e6f00-c710-4b86-af3d-9425ad0de7a0"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9d681104-3bad-4d42-b87e-b3c468971f67

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7df47af54b3842cea185231b7791d3e8
X-Fault-Key: 613a3939-4a53-4a09-819b-f3e779c9954a
X-Fault: drop-response
X-Correlation-Id: qa-9d681104-3bad-4d42-b87e-b3c468971f67
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-9d681104-3bad-4d42-b87e-b3c468971f67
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
Location: /v1/credits/purchases/pur_55048b3d-4d8f-464d-8b97-4a387e3776db
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-9d681104-3bad-4d42-b87e-b3c468971f67"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-39c7d5ad-7b17-493b-b3e7-032f35db6f81

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7df47af54b3842cea185231b7791d3e8
X-Fault-Key: 613a3939-4a53-4a09-819b-f3e779c9954a
X-Fault: drop-response
X-Correlation-Id: qa-39c7d5ad-7b17-493b-b3e7-032f35db6f81
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-39c7d5ad-7b17-493b-b3e7-032f35db6f81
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
Location: /v1/credits/purchases/pur_55048b3d-4d8f-464d-8b97-4a387e3776db
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_55048b3d-4d8f-464d-8b97-4a387e3776db","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:16.068251451Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-e2ab6246-5c08-4261-a648-bdf0abed437d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2ab6246-5c08-4261-a648-bdf0abed437d
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2ab6246-5c08-4261-a648-bdf0abed437d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 398

{"items":[{"id":"led_56250213-0f34-4235-bd4b-49cae8c40a36","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-11T18:22:16.000475475Z"},{"id":"led_88595279-74b7-46f7-b966-90bdf204efee","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_55048b3d-4d8f-464d-8b97-4a387e3776db","createdAt":"2026-12-11T18:22:16.068251451Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0df8306b-d1af-456c-8d6c-29f700a15b05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df8306b-d1af-456c-8d6c-29f700a15b05
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0df8306b-d1af-456c-8d6c-29f700a15b05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 9
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-5efdc3f7-2181-4d9e-ad3e-08b50be8cbdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5efdc3f7-2181-4d9e-ad3e-08b50be8cbdb
Content-Type: application/json

--- request body ---
{"handle":"qa-a9c4a90cc9ba","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5efdc3f7-2181-4d9e-ad3e-08b50be8cbdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5efdc3f7-2181-4d9e-ad3e-08b50be8cbdb"}
```
