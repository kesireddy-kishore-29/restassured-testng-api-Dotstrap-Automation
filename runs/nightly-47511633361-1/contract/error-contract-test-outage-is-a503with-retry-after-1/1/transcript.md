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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-8dfb0de6-c084-4b9c-8409-b39251000d55` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-42e1b0af-e48f-42c8-bfe0-8270bd6de74d` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-f5b50a38-1fdd-4976-8e63-994c5074de49` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-deea90fe-eaf9-4c93-aec7-6bb3a9f16a30` |
| 5 | `POST /v1/accounts` | 503 | 8 | `qa-544fcb2c-1ffa-48cf-be2a-2d82307edc74` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-e9cda824-23bf-4d7d-9a24-12a946562f2c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-85880a5a-8a83-4201-a3e2-7c2272eb34b1` |
| 8 | `POST /v1/auth/token` | 401 | 36 | `qa-806d50f2-48d0-4e26-b4ae-e878d0f05272` |
| 9 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-e1978934-1345-4632-96c9-086a60db5584` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-7cf4a190-55fa-4e8b-8674-880f44b3717e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8dfb0de6-c084-4b9c-8409-b39251000d55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dfb0de6-c084-4b9c-8409-b39251000d55
Content-Type: application/json

--- request body ---
{"handle":"qa-1bdc14d7d675","displayName":"QA 1bdc14d7d675","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dfb0de6-c084-4b9c-8409-b39251000d55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-1bdc14d7d675
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c591b66-b952-4e91-8eb3-4b6934cd612a","handle":"qa-1bdc14d7d675","displayName":"QA 1bdc14d7d675","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.248851655Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-42e1b0af-e48f-42c8-bfe0-8270bd6de74d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42e1b0af-e48f-42c8-bfe0-8270bd6de74d
Content-Type: application/json

--- request body ---
{"handle":"qa-08972a173a2b","displayName":"QA 08972a173a2b","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-42e1b0af-e48f-42c8-bfe0-8270bd6de74d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 10
Location: /v1/accounts/qa-08972a173a2b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_23d86331-b2f7-4d33-a160-5ff62bcf9190","handle":"qa-08972a173a2b","displayName":"QA 08972a173a2b","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.305231136Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f5b50a38-1fdd-4976-8e63-994c5074de49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5b50a38-1fdd-4976-8e63-994c5074de49
Content-Type: application/json

--- request body ---
{"handle":"qa-1bdc14d7d675","password":"****"}

--- response: 200 in 42 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5b50a38-1fdd-4976-8e63-994c5074de49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c591b66-b952-4e91-8eb3-4b6934cd612a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-deea90fe-eaf9-4c93-aec7-6bb3a9f16a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deea90fe-eaf9-4c93-aec7-6bb3a9f16a30
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-08972a173a2b","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-deea90fe-eaf9-4c93-aec7-6bb3a9f16a30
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
Location: /v1/conversations/cnv_b2d56e92-0978-4eda-8d44-844eb9aa6c40
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b2d56e92-0978-4eda-8d44-844eb9aa6c40","subject":"Error contract","status":"open","region":"eu","participants":["qa-1bdc14d7d675","qa-08972a173a2b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.389624345Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-544fcb2c-1ffa-48cf-be2a-2d82307edc74

--- request headers ---
Accept: application/json
X-Fault-Key: 6360daf7-ee80-4947-9290-e4f38d2bfc90
X-Fault: unavailable-once
X-Correlation-Id: qa-544fcb2c-1ffa-48cf-be2a-2d82307edc74
Content-Type: application/json

--- request body ---
{"handle":"qa-c8c54f2b1c77","displayName":"QA c8c54f2b1c77","password":"****","region":"eu"}

--- response: 503 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-544fcb2c-1ffa-48cf-be2a-2d82307edc74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-544fcb2c-1ffa-48cf-be2a-2d82307edc74"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e9cda824-23bf-4d7d-9a24-12a946562f2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9cda824-23bf-4d7d-9a24-12a946562f2c
Content-Type: application/json

--- request body ---
{"handle":"qa-08972a173a2b","password":"****"}

--- response: 200 in 34 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9cda824-23bf-4d7d-9a24-12a946562f2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_23d86331-b2f7-4d33-a160-5ff62bcf9190"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85880a5a-8a83-4201-a3e2-7c2272eb34b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85880a5a-8a83-4201-a3e2-7c2272eb34b1
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85880a5a-8a83-4201-a3e2-7c2272eb34b1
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
correlation: qa-806d50f2-48d0-4e26-b4ae-e878d0f05272

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-806d50f2-48d0-4e26-b4ae-e878d0f05272
Content-Type: application/json

--- request body ---
{"handle":"qa-08972a173a2b","password":"****"}

--- response: 401 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-806d50f2-48d0-4e26-b4ae-e878d0f05272
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-806d50f2-48d0-4e26-b4ae-e878d0f05272"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1978934-1345-4632-96c9-086a60db5584

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1978934-1345-4632-96c9-086a60db5584
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1978934-1345-4632-96c9-086a60db5584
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
correlation: qa-7cf4a190-55fa-4e8b-8674-880f44b3717e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cf4a190-55fa-4e8b-8674-880f44b3717e
Content-Type: application/json

--- request body ---
{"handle":"qa-1bdc14d7d675","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7cf4a190-55fa-4e8b-8674-880f44b3717e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7cf4a190-55fa-4e8b-8674-880f44b3717e"}
```
