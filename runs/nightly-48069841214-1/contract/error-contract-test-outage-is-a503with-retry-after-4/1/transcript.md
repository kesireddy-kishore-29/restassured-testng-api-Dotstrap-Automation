# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-2fd51e14-6b8a-4c1d-a4f1-e123e2dd3a0e` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-3398de19-f727-48b6-97ca-bc3eb2957a0d` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-af3edd0e-b4be-4508-bfac-707134c4475c` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-2d09c972-ac45-4e9e-a43d-4d0c6b931ffd` |
| 5 | `DELETE /v1/accounts/me` | 503 | 40 | `qa-75767208-3692-4098-b376-06ecf3c2b6bb` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-b1eff66b-cd45-4f0d-9674-62c7bc2f1c6f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-bd921140-80a8-4bcd-9137-cd09f7722205` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-4cf4b3d8-e43c-431d-ab94-3eac743d5d87` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-762548e2-c8e0-4e17-8629-35baa9bd0004` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-a8ee1522-0fbe-461b-af95-4a36cb41bc1d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2fd51e14-6b8a-4c1d-a4f1-e123e2dd3a0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fd51e14-6b8a-4c1d-a4f1-e123e2dd3a0e
Content-Type: application/json

--- request body ---
{"handle":"qa-641de7130cee","displayName":"QA 641de7130cee","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fd51e14-6b8a-4c1d-a4f1-e123e2dd3a0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Location: /v1/accounts/qa-641de7130cee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2dc1502b-5c84-42ce-936c-97333244312c","handle":"qa-641de7130cee","displayName":"QA 641de7130cee","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.279562401Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3398de19-f727-48b6-97ca-bc3eb2957a0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3398de19-f727-48b6-97ca-bc3eb2957a0d
Content-Type: application/json

--- request body ---
{"handle":"qa-961f09c0fa96","displayName":"QA 961f09c0fa96","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3398de19-f727-48b6-97ca-bc3eb2957a0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Location: /v1/accounts/qa-961f09c0fa96
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b690fbb-9ede-4df1-9dae-47c09f2c9d75","handle":"qa-961f09c0fa96","displayName":"QA 961f09c0fa96","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.381332091Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-af3edd0e-b4be-4508-bfac-707134c4475c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af3edd0e-b4be-4508-bfac-707134c4475c
Content-Type: application/json

--- request body ---
{"handle":"qa-641de7130cee","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-af3edd0e-b4be-4508-bfac-707134c4475c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2dc1502b-5c84-42ce-936c-97333244312c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2d09c972-ac45-4e9e-a43d-4d0c6b931ffd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d09c972-ac45-4e9e-a43d-4d0c6b931ffd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-961f09c0fa96","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d09c972-ac45-4e9e-a43d-4d0c6b931ffd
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
Location: /v1/conversations/cnv_0e4dda90-6573-4bae-a903-0119c6531533
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0e4dda90-6573-4bae-a903-0119c6531533","subject":"Error contract","status":"open","region":"eu","participants":["qa-641de7130cee","qa-961f09c0fa96"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.447382729Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75767208-3692-4098-b376-06ecf3c2b6bb

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 495c981b-5ad0-41bb-8656-24a74d0dcc0b
X-Correlation-Id: qa-75767208-3692-4098-b376-06ecf3c2b6bb
Content-Type: application/json

--- response: 503 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75767208-3692-4098-b376-06ecf3c2b6bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-75767208-3692-4098-b376-06ecf3c2b6bb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b1eff66b-cd45-4f0d-9674-62c7bc2f1c6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1eff66b-cd45-4f0d-9674-62c7bc2f1c6f
Content-Type: application/json

--- request body ---
{"handle":"qa-961f09c0fa96","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1eff66b-cd45-4f0d-9674-62c7bc2f1c6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b690fbb-9ede-4df1-9dae-47c09f2c9d75"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd921140-80a8-4bcd-9137-cd09f7722205

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd921140-80a8-4bcd-9137-cd09f7722205
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bd921140-80a8-4bcd-9137-cd09f7722205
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
correlation: qa-4cf4b3d8-e43c-431d-ab94-3eac743d5d87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cf4b3d8-e43c-431d-ab94-3eac743d5d87
Content-Type: application/json

--- request body ---
{"handle":"qa-961f09c0fa96","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4cf4b3d8-e43c-431d-ab94-3eac743d5d87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4cf4b3d8-e43c-431d-ab94-3eac743d5d87"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-762548e2-c8e0-4e17-8629-35baa9bd0004

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-762548e2-c8e0-4e17-8629-35baa9bd0004
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-762548e2-c8e0-4e17-8629-35baa9bd0004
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
correlation: qa-a8ee1522-0fbe-461b-af95-4a36cb41bc1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8ee1522-0fbe-461b-af95-4a36cb41bc1d
Content-Type: application/json

--- request body ---
{"handle":"qa-641de7130cee","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8ee1522-0fbe-461b-af95-4a36cb41bc1d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8ee1522-0fbe-461b-af95-4a36cb41bc1d"}
```
