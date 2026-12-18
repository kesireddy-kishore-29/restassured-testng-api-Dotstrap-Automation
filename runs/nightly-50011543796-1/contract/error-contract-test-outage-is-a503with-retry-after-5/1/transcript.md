# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-6e60736c-d2c8-4c3a-abb8-29babef1168f` |
| 2 | `POST /v1/accounts` | 201 | 87 | `qa-de5e2b68-a4ee-4d7b-851d-b64503ea04cb` |
| 3 | `POST /v1/auth/token` | 200 | 60 | `qa-f99c8a96-0d0a-46a8-ac66-303858986be7` |
| 4 | `POST /v1/conversations` | 201 | 54 | `qa-e7d72829-4502-410c-8b29-d12d5a94a1c4` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 69 | `qa-d69bceff-812c-44fa-9880-8d3c7898380f` |
| 6 | `POST /v1/auth/token` | 200 | 62 | `qa-4fa2a942-68c5-435a-8cad-021ce4c9f0cd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-41e15e27-a729-4644-afb2-9799334b880e` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-967a4ca9-bce3-40f9-9875-ae2b1977f800` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-ee6e073a-8739-4025-b8f0-c80fcdc75844` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-b2bc6c3f-26fd-4d13-9ffa-76afde5664e5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6e60736c-d2c8-4c3a-abb8-29babef1168f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e60736c-d2c8-4c3a-abb8-29babef1168f
Content-Type: application/json

--- request body ---
{"handle":"qa-2c57cbaac139","displayName":"QA 2c57cbaac139","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e60736c-d2c8-4c3a-abb8-29babef1168f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Location: /v1/accounts/qa-2c57cbaac139
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2eb65dc2-d0cd-42a2-85ff-a9ab18cd396c","handle":"qa-2c57cbaac139","displayName":"QA 2c57cbaac139","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.595774351Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-de5e2b68-a4ee-4d7b-851d-b64503ea04cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de5e2b68-a4ee-4d7b-851d-b64503ea04cb
Content-Type: application/json

--- request body ---
{"handle":"qa-c5141d8a9c2d","displayName":"QA c5141d8a9c2d","password":"****","region":"eu"}

--- response: 201 in 87 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-de5e2b68-a4ee-4d7b-851d-b64503ea04cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Location: /v1/accounts/qa-c5141d8a9c2d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ac3f3d1-eed7-4673-9f77-5e29df1b0f17","handle":"qa-c5141d8a9c2d","displayName":"QA c5141d8a9c2d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.719332005Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f99c8a96-0d0a-46a8-ac66-303858986be7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f99c8a96-0d0a-46a8-ac66-303858986be7
Content-Type: application/json

--- request body ---
{"handle":"qa-2c57cbaac139","password":"****"}

--- response: 200 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-f99c8a96-0d0a-46a8-ac66-303858986be7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2eb65dc2-d0cd-42a2-85ff-a9ab18cd396c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e7d72829-4502-410c-8b29-d12d5a94a1c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7d72829-4502-410c-8b29-d12d5a94a1c4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c5141d8a9c2d","subject":"Error contract","message":"Hi"}

--- response: 201 in 54 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7d72829-4502-410c-8b29-d12d5a94a1c4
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
Location: /v1/conversations/cnv_f703d1e3-5fa1-4242-b08d-e5ebe0f22141
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f703d1e3-5fa1-4242-b08d-e5ebe0f22141","subject":"Error contract","status":"open","region":"eu","participants":["qa-2c57cbaac139","qa-c5141d8a9c2d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.879300731Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-2c57cbaac139
correlation: qa-d69bceff-812c-44fa-9880-8d3c7898380f

--- request headers ---
Accept: application/json
X-Fault-Key: 4d70a3f5-c86c-4b74-b414-39313642c5f3
X-Fault: unavailable-once
X-Correlation-Id: qa-d69bceff-812c-44fa-9880-8d3c7898380f
Content-Type: application/json

--- response: 503 in 69 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d69bceff-812c-44fa-9880-8d3c7898380f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-2c57cbaac139","correlationId":"qa-d69bceff-812c-44fa-9880-8d3c7898380f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4fa2a942-68c5-435a-8cad-021ce4c9f0cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fa2a942-68c5-435a-8cad-021ce4c9f0cd
Content-Type: application/json

--- request body ---
{"handle":"qa-c5141d8a9c2d","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fa2a942-68c5-435a-8cad-021ce4c9f0cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ac3f3d1-eed7-4673-9f77-5e29df1b0f17"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41e15e27-a729-4644-afb2-9799334b880e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41e15e27-a729-4644-afb2-9799334b880e
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41e15e27-a729-4644-afb2-9799334b880e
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
correlation: qa-967a4ca9-bce3-40f9-9875-ae2b1977f800

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-967a4ca9-bce3-40f9-9875-ae2b1977f800
Content-Type: application/json

--- request body ---
{"handle":"qa-c5141d8a9c2d","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-967a4ca9-bce3-40f9-9875-ae2b1977f800
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-967a4ca9-bce3-40f9-9875-ae2b1977f800"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ee6e073a-8739-4025-b8f0-c80fcdc75844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee6e073a-8739-4025-b8f0-c80fcdc75844
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ee6e073a-8739-4025-b8f0-c80fcdc75844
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
correlation: qa-b2bc6c3f-26fd-4d13-9ffa-76afde5664e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2bc6c3f-26fd-4d13-9ffa-76afde5664e5
Content-Type: application/json

--- request body ---
{"handle":"qa-2c57cbaac139","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2bc6c3f-26fd-4d13-9ffa-76afde5664e5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2bc6c3f-26fd-4d13-9ffa-76afde5664e5"}
```
