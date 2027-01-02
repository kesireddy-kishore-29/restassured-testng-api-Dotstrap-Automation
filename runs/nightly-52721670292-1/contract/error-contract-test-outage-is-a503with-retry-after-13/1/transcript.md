# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-bb03856a-0634-4034-9129-5fd6fbb4f2dc` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-59af87cf-6f9c-4341-a1d2-bf6e7d73e955` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-a96bd1c0-c32c-4685-9223-7145eaa3b199` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-e5886700-7245-4124-9fed-c56b4c10c7b4` |
| 5 | `GET /v1/credits/balance` | 503 | 20 | `qa-8e8d3ec6-e688-48ee-beee-5be6ddcfe0de` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-96999d73-21ef-4c8c-acdc-88bdc9dc7688` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-848c9858-b6b1-4a2e-ac7a-57381a23d2e1` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-181ff885-0a82-4474-9b5e-5af1f627e50b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-c5415359-3c0e-45d5-a60b-834029802f35` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-4a97e309-6a0b-485e-a2cc-c8af814bd9bd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bb03856a-0634-4034-9129-5fd6fbb4f2dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb03856a-0634-4034-9129-5fd6fbb4f2dc
Content-Type: application/json

--- request body ---
{"handle":"qa-a6a1f7beb157","displayName":"QA a6a1f7beb157","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb03856a-0634-4034-9129-5fd6fbb4f2dc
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
Location: /v1/accounts/qa-a6a1f7beb157
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30c71d1b-7b8e-4345-8594-72918a5be4ce","handle":"qa-a6a1f7beb157","displayName":"QA a6a1f7beb157","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.961476175Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-59af87cf-6f9c-4341-a1d2-bf6e7d73e955

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59af87cf-6f9c-4341-a1d2-bf6e7d73e955
Content-Type: application/json

--- request body ---
{"handle":"qa-7f60562ccdc0","displayName":"QA 7f60562ccdc0","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-59af87cf-6f9c-4341-a1d2-bf6e7d73e955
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
Location: /v1/accounts/qa-7f60562ccdc0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0a00c7d-8c57-4aa6-a385-e01160c96a5d","handle":"qa-7f60562ccdc0","displayName":"QA 7f60562ccdc0","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.987131119Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a96bd1c0-c32c-4685-9223-7145eaa3b199

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a96bd1c0-c32c-4685-9223-7145eaa3b199
Content-Type: application/json

--- request body ---
{"handle":"qa-a6a1f7beb157","password":"****"}

--- response: 200 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a96bd1c0-c32c-4685-9223-7145eaa3b199
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30c71d1b-7b8e-4345-8594-72918a5be4ce"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e5886700-7245-4124-9fed-c56b4c10c7b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5886700-7245-4124-9fed-c56b4c10c7b4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7f60562ccdc0","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5886700-7245-4124-9fed-c56b4c10c7b4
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
Location: /v1/conversations/cnv_284b3d97-1bab-4627-abe9-533d87647d22
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_284b3d97-1bab-4627-abe9-533d87647d22","subject":"Error contract","status":"open","region":"eu","participants":["qa-a6a1f7beb157","qa-7f60562ccdc0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.072643987Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-8e8d3ec6-e688-48ee-beee-5be6ddcfe0de

--- request headers ---
Accept: application/json
X-Fault-Key: a355853c-47e3-4236-be44-baf5625ed02a
X-Fault: unavailable-once
X-Correlation-Id: qa-8e8d3ec6-e688-48ee-beee-5be6ddcfe0de
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e8d3ec6-e688-48ee-beee-5be6ddcfe0de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-8e8d3ec6-e688-48ee-beee-5be6ddcfe0de"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-96999d73-21ef-4c8c-acdc-88bdc9dc7688

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96999d73-21ef-4c8c-acdc-88bdc9dc7688
Content-Type: application/json

--- request body ---
{"handle":"qa-7f60562ccdc0","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-96999d73-21ef-4c8c-acdc-88bdc9dc7688
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0a00c7d-8c57-4aa6-a385-e01160c96a5d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-848c9858-b6b1-4a2e-ac7a-57381a23d2e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-848c9858-b6b1-4a2e-ac7a-57381a23d2e1
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-848c9858-b6b1-4a2e-ac7a-57381a23d2e1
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
correlation: qa-181ff885-0a82-4474-9b5e-5af1f627e50b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-181ff885-0a82-4474-9b5e-5af1f627e50b
Content-Type: application/json

--- request body ---
{"handle":"qa-7f60562ccdc0","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-181ff885-0a82-4474-9b5e-5af1f627e50b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-181ff885-0a82-4474-9b5e-5af1f627e50b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5415359-3c0e-45d5-a60b-834029802f35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5415359-3c0e-45d5-a60b-834029802f35
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c5415359-3c0e-45d5-a60b-834029802f35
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
correlation: qa-4a97e309-6a0b-485e-a2cc-c8af814bd9bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a97e309-6a0b-485e-a2cc-c8af814bd9bd
Content-Type: application/json

--- request body ---
{"handle":"qa-a6a1f7beb157","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a97e309-6a0b-485e-a2cc-c8af814bd9bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4a97e309-6a0b-485e-a2cc-c8af814bd9bd"}
```
