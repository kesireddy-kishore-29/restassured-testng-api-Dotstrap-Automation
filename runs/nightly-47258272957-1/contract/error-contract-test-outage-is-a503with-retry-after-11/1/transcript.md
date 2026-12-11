# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-98bba85d-eab8-4003-8753-c6a6b8ff9b60` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-3730806d-4b2a-4a5d-974b-763c575025c9` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-4c02f036-501c-4b42-8ff0-1cc381b45699` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-61ec65a0-9340-4480-8a0f-1a1a71e26d5c` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 12 | `qa-43140323-2025-40c0-9fee-19719b25b775` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-05c26196-20ce-439a-9594-9c80db6b5235` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-35423f5b-3356-4b34-a368-32e296629725` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-d3a48cdc-9bcf-48e9-9735-f81f6dd4c283` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-182f57a0-510b-4e04-b4cd-393983a077a6` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-603f86ca-56ee-42ac-aeb0-9c8674f09c05` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98bba85d-eab8-4003-8753-c6a6b8ff9b60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98bba85d-eab8-4003-8753-c6a6b8ff9b60
Content-Type: application/json

--- request body ---
{"handle":"qa-d8e315d9d2c1","displayName":"QA d8e315d9d2c1","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-98bba85d-eab8-4003-8753-c6a6b8ff9b60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 6
Location: /v1/accounts/qa-d8e315d9d2c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ed73a9eb-daae-4a83-af18-e5b442e66f96","handle":"qa-d8e315d9d2c1","displayName":"QA d8e315d9d2c1","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.432933471Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3730806d-4b2a-4a5d-974b-763c575025c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3730806d-4b2a-4a5d-974b-763c575025c9
Content-Type: application/json

--- request body ---
{"handle":"qa-34b84bc4004e","displayName":"QA 34b84bc4004e","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3730806d-4b2a-4a5d-974b-763c575025c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 6
Location: /v1/accounts/qa-34b84bc4004e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eed3a24b-2c6f-4f6f-995d-b64920f9220d","handle":"qa-34b84bc4004e","displayName":"QA 34b84bc4004e","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.509362498Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4c02f036-501c-4b42-8ff0-1cc381b45699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c02f036-501c-4b42-8ff0-1cc381b45699
Content-Type: application/json

--- request body ---
{"handle":"qa-d8e315d9d2c1","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c02f036-501c-4b42-8ff0-1cc381b45699
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed73a9eb-daae-4a83-af18-e5b442e66f96"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-61ec65a0-9340-4480-8a0f-1a1a71e26d5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61ec65a0-9340-4480-8a0f-1a1a71e26d5c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-34b84bc4004e","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-61ec65a0-9340-4480-8a0f-1a1a71e26d5c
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
Location: /v1/conversations/cnv_fe3a2f74-cf37-43d6-9007-6f564aa218aa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fe3a2f74-cf37-43d6-9007-6f564aa218aa","subject":"Error contract","status":"open","region":"eu","participants":["qa-d8e315d9d2c1","qa-34b84bc4004e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.585210625Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_fe3a2f74-cf37-43d6-9007-6f564aa218aa/read
correlation: qa-43140323-2025-40c0-9fee-19719b25b775

--- request headers ---
Accept: application/json
X-Fault-Key: 9d322db8-102d-49a6-b051-e90debbc8eb3
X-Fault: unavailable-once
X-Correlation-Id: qa-43140323-2025-40c0-9fee-19719b25b775
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43140323-2025-40c0-9fee-19719b25b775
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_fe3a2f74-cf37-43d6-9007-6f564aa218aa/read","correlationId":"qa-43140323-2025-40c0-9fee-19719b25b775"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-05c26196-20ce-439a-9594-9c80db6b5235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05c26196-20ce-439a-9594-9c80db6b5235
Content-Type: application/json

--- request body ---
{"handle":"qa-34b84bc4004e","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-05c26196-20ce-439a-9594-9c80db6b5235
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eed3a24b-2c6f-4f6f-995d-b64920f9220d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35423f5b-3356-4b34-a368-32e296629725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35423f5b-3356-4b34-a368-32e296629725
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35423f5b-3356-4b34-a368-32e296629725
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
correlation: qa-d3a48cdc-9bcf-48e9-9735-f81f6dd4c283

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3a48cdc-9bcf-48e9-9735-f81f6dd4c283
Content-Type: application/json

--- request body ---
{"handle":"qa-34b84bc4004e","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3a48cdc-9bcf-48e9-9735-f81f6dd4c283
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3a48cdc-9bcf-48e9-9735-f81f6dd4c283"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-182f57a0-510b-4e04-b4cd-393983a077a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-182f57a0-510b-4e04-b4cd-393983a077a6
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-182f57a0-510b-4e04-b4cd-393983a077a6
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
correlation: qa-603f86ca-56ee-42ac-aeb0-9c8674f09c05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-603f86ca-56ee-42ac-aeb0-9c8674f09c05
Content-Type: application/json

--- request body ---
{"handle":"qa-d8e315d9d2c1","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-603f86ca-56ee-42ac-aeb0-9c8674f09c05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-603f86ca-56ee-42ac-aeb0-9c8674f09c05"}
```
