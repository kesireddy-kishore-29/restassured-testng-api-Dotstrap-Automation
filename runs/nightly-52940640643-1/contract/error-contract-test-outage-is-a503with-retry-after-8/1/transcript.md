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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-1da71810-7ac1-4992-9917-ee1c98936d0d` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-a8893bbf-edef-453c-a4e6-9b885fcc7987` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-7b7e20a4-7de2-4ebf-8dc3-8b0b1bd24241` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-5f54b666-89bf-4744-89f3-a6b8041920d9` |
| 5 | `GET /v1/conversations/{id}` | 503 | 16 | `qa-7798528d-9cc4-4bfb-a8b8-1eb8d18e25b8` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-09242850-e181-41ea-ab6d-84b0de68d060` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-dd6f6431-83d1-4a44-a5d5-45e80cf5320e` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-a722ae6c-48e0-4f66-95fd-8983d7d39eb8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-b06262f7-02b2-4095-ac3e-93a0e52a4b19` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-eb046709-aaf4-4454-8488-3ba1f99863a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1da71810-7ac1-4992-9917-ee1c98936d0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1da71810-7ac1-4992-9917-ee1c98936d0d
Content-Type: application/json

--- request body ---
{"handle":"qa-02241ebaa3f1","displayName":"QA 02241ebaa3f1","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1da71810-7ac1-4992-9917-ee1c98936d0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 7
Location: /v1/accounts/qa-02241ebaa3f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_db06c38f-e55d-47d8-a2ef-9fea95ff0007","handle":"qa-02241ebaa3f1","displayName":"QA 02241ebaa3f1","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.470913082Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a8893bbf-edef-453c-a4e6-9b885fcc7987

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8893bbf-edef-453c-a4e6-9b885fcc7987
Content-Type: application/json

--- request body ---
{"handle":"qa-36487e6fdf4e","displayName":"QA 36487e6fdf4e","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8893bbf-edef-453c-a4e6-9b885fcc7987
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Location: /v1/accounts/qa-36487e6fdf4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e50b61e0-b973-448f-87ce-10bbf6e9eaa1","handle":"qa-36487e6fdf4e","displayName":"QA 36487e6fdf4e","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.555408425Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7b7e20a4-7de2-4ebf-8dc3-8b0b1bd24241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b7e20a4-7de2-4ebf-8dc3-8b0b1bd24241
Content-Type: application/json

--- request body ---
{"handle":"qa-02241ebaa3f1","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b7e20a4-7de2-4ebf-8dc3-8b0b1bd24241
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_db06c38f-e55d-47d8-a2ef-9fea95ff0007"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5f54b666-89bf-4744-89f3-a6b8041920d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f54b666-89bf-4744-89f3-a6b8041920d9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-36487e6fdf4e","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f54b666-89bf-4744-89f3-a6b8041920d9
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
Location: /v1/conversations/cnv_1d921494-81b9-408a-9926-75cd8c65db8b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1d921494-81b9-408a-9926-75cd8c65db8b","subject":"Error contract","status":"open","region":"eu","participants":["qa-02241ebaa3f1","qa-36487e6fdf4e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.670449382Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_1d921494-81b9-408a-9926-75cd8c65db8b
correlation: qa-7798528d-9cc4-4bfb-a8b8-1eb8d18e25b8

--- request headers ---
Accept: application/json
X-Fault-Key: eaea5d3c-8180-43c7-b481-2409e804b8ee
X-Fault: unavailable-once
X-Correlation-Id: qa-7798528d-9cc4-4bfb-a8b8-1eb8d18e25b8
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7798528d-9cc4-4bfb-a8b8-1eb8d18e25b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_1d921494-81b9-408a-9926-75cd8c65db8b","correlationId":"qa-7798528d-9cc4-4bfb-a8b8-1eb8d18e25b8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-09242850-e181-41ea-ab6d-84b0de68d060

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09242850-e181-41ea-ab6d-84b0de68d060
Content-Type: application/json

--- request body ---
{"handle":"qa-36487e6fdf4e","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-09242850-e181-41ea-ab6d-84b0de68d060
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e50b61e0-b973-448f-87ce-10bbf6e9eaa1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd6f6431-83d1-4a44-a5d5-45e80cf5320e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd6f6431-83d1-4a44-a5d5-45e80cf5320e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd6f6431-83d1-4a44-a5d5-45e80cf5320e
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
correlation: qa-a722ae6c-48e0-4f66-95fd-8983d7d39eb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a722ae6c-48e0-4f66-95fd-8983d7d39eb8
Content-Type: application/json

--- request body ---
{"handle":"qa-36487e6fdf4e","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a722ae6c-48e0-4f66-95fd-8983d7d39eb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a722ae6c-48e0-4f66-95fd-8983d7d39eb8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b06262f7-02b2-4095-ac3e-93a0e52a4b19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b06262f7-02b2-4095-ac3e-93a0e52a4b19
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b06262f7-02b2-4095-ac3e-93a0e52a4b19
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
correlation: qa-eb046709-aaf4-4454-8488-3ba1f99863a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb046709-aaf4-4454-8488-3ba1f99863a4
Content-Type: application/json

--- request body ---
{"handle":"qa-02241ebaa3f1","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb046709-aaf4-4454-8488-3ba1f99863a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb046709-aaf4-4454-8488-3ba1f99863a4"}
```
