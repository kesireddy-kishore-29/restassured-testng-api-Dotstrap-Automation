# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-dfa06fe0-29a3-4792-b976-2913195b3bfc` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-21186a66-f5ee-42d6-9a3e-d9d5609ee73e` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-dc6a3b4d-cb95-4c90-b95f-0375ac4f42f7` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-c87047cc-70f0-4d51-9540-e0e93f662e11` |
| 5 | `PATCH /v1/accounts/me` | 503 | 14 | `qa-9d9a7d35-f56f-464c-8ecf-58e1cba3845f` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-11da389c-f45c-4982-9824-ee8a587c1d18` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-258aa2d5-a1f2-4ee4-bcae-015410cbb105` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-5e652e90-5627-4e79-9ab2-f7e831e9369b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 54 | `qa-007e5105-4fe5-43d7-ad9c-b53b770d7de1` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-a602b540-32ca-4f82-a8cb-6d926dbb7a44` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dfa06fe0-29a3-4792-b976-2913195b3bfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfa06fe0-29a3-4792-b976-2913195b3bfc
Content-Type: application/json

--- request body ---
{"handle":"qa-10c1ff35ec93","displayName":"QA 10c1ff35ec93","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfa06fe0-29a3-4792-b976-2913195b3bfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-10c1ff35ec93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f14de3f3-7776-4892-a32f-279820140e71","handle":"qa-10c1ff35ec93","displayName":"QA 10c1ff35ec93","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.864943107Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-21186a66-f5ee-42d6-9a3e-d9d5609ee73e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21186a66-f5ee-42d6-9a3e-d9d5609ee73e
Content-Type: application/json

--- request body ---
{"handle":"qa-756efcfb635d","displayName":"QA 756efcfb635d","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-21186a66-f5ee-42d6-9a3e-d9d5609ee73e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Location: /v1/accounts/qa-756efcfb635d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1be86775-ac4c-41af-a41d-a3f6a7bd5b45","handle":"qa-756efcfb635d","displayName":"QA 756efcfb635d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.924249567Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dc6a3b4d-cb95-4c90-b95f-0375ac4f42f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc6a3b4d-cb95-4c90-b95f-0375ac4f42f7
Content-Type: application/json

--- request body ---
{"handle":"qa-10c1ff35ec93","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc6a3b4d-cb95-4c90-b95f-0375ac4f42f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f14de3f3-7776-4892-a32f-279820140e71"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c87047cc-70f0-4d51-9540-e0e93f662e11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c87047cc-70f0-4d51-9540-e0e93f662e11
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-756efcfb635d","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c87047cc-70f0-4d51-9540-e0e93f662e11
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
Location: /v1/conversations/cnv_030a8d2d-69ec-45bc-87ca-0456ffbff876
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_030a8d2d-69ec-45bc-87ca-0456ffbff876","subject":"Error contract","status":"open","region":"eu","participants":["qa-10c1ff35ec93","qa-756efcfb635d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.037360843Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-9d9a7d35-f56f-464c-8ecf-58e1cba3845f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f40a854a-133a-4580-95e4-6740aee19b12
X-Correlation-Id: qa-9d9a7d35-f56f-464c-8ecf-58e1cba3845f
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d9a7d35-f56f-464c-8ecf-58e1cba3845f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-9d9a7d35-f56f-464c-8ecf-58e1cba3845f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-11da389c-f45c-4982-9824-ee8a587c1d18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11da389c-f45c-4982-9824-ee8a587c1d18
Content-Type: application/json

--- request body ---
{"handle":"qa-756efcfb635d","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-11da389c-f45c-4982-9824-ee8a587c1d18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1be86775-ac4c-41af-a41d-a3f6a7bd5b45"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-258aa2d5-a1f2-4ee4-bcae-015410cbb105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-258aa2d5-a1f2-4ee4-bcae-015410cbb105
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-258aa2d5-a1f2-4ee4-bcae-015410cbb105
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
correlation: qa-5e652e90-5627-4e79-9ab2-f7e831e9369b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e652e90-5627-4e79-9ab2-f7e831e9369b
Content-Type: application/json

--- request body ---
{"handle":"qa-756efcfb635d","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e652e90-5627-4e79-9ab2-f7e831e9369b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e652e90-5627-4e79-9ab2-f7e831e9369b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-007e5105-4fe5-43d7-ad9c-b53b770d7de1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-007e5105-4fe5-43d7-ad9c-b53b770d7de1
Content-Type: application/json

--- response: 204 in 54 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-007e5105-4fe5-43d7-ad9c-b53b770d7de1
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
correlation: qa-a602b540-32ca-4f82-a8cb-6d926dbb7a44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a602b540-32ca-4f82-a8cb-6d926dbb7a44
Content-Type: application/json

--- request body ---
{"handle":"qa-10c1ff35ec93","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a602b540-32ca-4f82-a8cb-6d926dbb7a44
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a602b540-32ca-4f82-a8cb-6d926dbb7a44"}
```
