# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-c0d57ba4-71e1-4da7-93d2-08bdcd207bd8` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-19e5de3e-991b-4fd1-b0ce-f613a91a1a5e` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-b57a00d3-7630-4c43-a90a-18fc34556c97` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-03b4d25c-4ad9-4707-b22e-e8d940f5889c` |
| 5 | `GET /v1/conversations/{id}` | 503 | 13 | `qa-37cb439e-ce8f-422c-8c16-2064cd0a22df` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-8d62dcec-03c6-4e39-aa52-5f88f63d0676` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-61269cc0-b107-4225-889d-f9c4827ff166` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-a1fe5577-96d8-47fc-83bb-a30965775c4b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-a3c0963a-bdf8-460b-b697-48897fd350de` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-340e41e1-617e-4d9e-b835-a534b7333b0d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c0d57ba4-71e1-4da7-93d2-08bdcd207bd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0d57ba4-71e1-4da7-93d2-08bdcd207bd8
Content-Type: application/json

--- request body ---
{"handle":"qa-762aead7ea0b","displayName":"QA 762aead7ea0b","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0d57ba4-71e1-4da7-93d2-08bdcd207bd8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-762aead7ea0b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba455784-ef2c-4df0-b889-50215d53d55b","handle":"qa-762aead7ea0b","displayName":"QA 762aead7ea0b","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.426059518Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-19e5de3e-991b-4fd1-b0ce-f613a91a1a5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19e5de3e-991b-4fd1-b0ce-f613a91a1a5e
Content-Type: application/json

--- request body ---
{"handle":"qa-40cdf4ed1c90","displayName":"QA 40cdf4ed1c90","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-19e5de3e-991b-4fd1-b0ce-f613a91a1a5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Location: /v1/accounts/qa-40cdf4ed1c90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f5a7a46-6a39-4df6-8768-b90ce0ba9630","handle":"qa-40cdf4ed1c90","displayName":"QA 40cdf4ed1c90","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.455615038Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b57a00d3-7630-4c43-a90a-18fc34556c97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b57a00d3-7630-4c43-a90a-18fc34556c97
Content-Type: application/json

--- request body ---
{"handle":"qa-762aead7ea0b","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b57a00d3-7630-4c43-a90a-18fc34556c97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba455784-ef2c-4df0-b889-50215d53d55b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-03b4d25c-4ad9-4707-b22e-e8d940f5889c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03b4d25c-4ad9-4707-b22e-e8d940f5889c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-40cdf4ed1c90","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-03b4d25c-4ad9-4707-b22e-e8d940f5889c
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
Location: /v1/conversations/cnv_442034ea-d914-4507-992c-ab5864a378c7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_442034ea-d914-4507-992c-ab5864a378c7","subject":"Error contract","status":"open","region":"eu","participants":["qa-762aead7ea0b","qa-40cdf4ed1c90"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.533341433Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_442034ea-d914-4507-992c-ab5864a378c7
correlation: qa-37cb439e-ce8f-422c-8c16-2064cd0a22df

--- request headers ---
Accept: application/json
X-Fault-Key: 7d0ac586-e4e9-4410-84b8-e3c5f00609c0
X-Fault: unavailable-once
X-Correlation-Id: qa-37cb439e-ce8f-422c-8c16-2064cd0a22df
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37cb439e-ce8f-422c-8c16-2064cd0a22df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_442034ea-d914-4507-992c-ab5864a378c7","correlationId":"qa-37cb439e-ce8f-422c-8c16-2064cd0a22df"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8d62dcec-03c6-4e39-aa52-5f88f63d0676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d62dcec-03c6-4e39-aa52-5f88f63d0676
Content-Type: application/json

--- request body ---
{"handle":"qa-40cdf4ed1c90","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d62dcec-03c6-4e39-aa52-5f88f63d0676
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f5a7a46-6a39-4df6-8768-b90ce0ba9630"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61269cc0-b107-4225-889d-f9c4827ff166

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61269cc0-b107-4225-889d-f9c4827ff166
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61269cc0-b107-4225-889d-f9c4827ff166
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
correlation: qa-a1fe5577-96d8-47fc-83bb-a30965775c4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1fe5577-96d8-47fc-83bb-a30965775c4b
Content-Type: application/json

--- request body ---
{"handle":"qa-40cdf4ed1c90","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1fe5577-96d8-47fc-83bb-a30965775c4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1fe5577-96d8-47fc-83bb-a30965775c4b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a3c0963a-bdf8-460b-b697-48897fd350de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3c0963a-bdf8-460b-b697-48897fd350de
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a3c0963a-bdf8-460b-b697-48897fd350de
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
correlation: qa-340e41e1-617e-4d9e-b835-a534b7333b0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-340e41e1-617e-4d9e-b835-a534b7333b0d
Content-Type: application/json

--- request body ---
{"handle":"qa-762aead7ea0b","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-340e41e1-617e-4d9e-b835-a534b7333b0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-340e41e1-617e-4d9e-b835-a534b7333b0d"}
```
