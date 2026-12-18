# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-b1824b2a-d345-4835-a58f-c1078a7f2a0d` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-00c33752-5690-4d42-82a6-974380fb704c` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-3dca5136-847a-41fa-9b96-9c173ad9b523` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-a8c48dc6-247c-4638-8d58-41f3535fb649` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 18 | `qa-060ac14c-6469-4325-b8ce-1fedb2f2f03b` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-51857165-e016-4295-a45c-d0dd59d1f18f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-5dc7820a-404e-4a0f-8219-d3e19b6ca6cf` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-2fe3abae-e0a7-4cd9-8828-7a92342dd40b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-c88b89c9-9d38-452c-a6e9-670c7220c884` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-04025448-ac55-44a6-862f-db9b8639dfb8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b1824b2a-d345-4835-a58f-c1078a7f2a0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1824b2a-d345-4835-a58f-c1078a7f2a0d
Content-Type: application/json

--- request body ---
{"handle":"qa-f72019a380b2","displayName":"QA f72019a380b2","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1824b2a-d345-4835-a58f-c1078a7f2a0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Location: /v1/accounts/qa-f72019a380b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88689c12-e26a-49da-af8b-3e3b7e3058de","handle":"qa-f72019a380b2","displayName":"QA f72019a380b2","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.574464435Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-00c33752-5690-4d42-82a6-974380fb704c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00c33752-5690-4d42-82a6-974380fb704c
Content-Type: application/json

--- request body ---
{"handle":"qa-bdd1b7bf46e6","displayName":"QA bdd1b7bf46e6","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-00c33752-5690-4d42-82a6-974380fb704c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Location: /v1/accounts/qa-bdd1b7bf46e6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9d6fcd49-fb44-4bf7-a012-64315e994357","handle":"qa-bdd1b7bf46e6","displayName":"QA bdd1b7bf46e6","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.618759356Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3dca5136-847a-41fa-9b96-9c173ad9b523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dca5136-847a-41fa-9b96-9c173ad9b523
Content-Type: application/json

--- request body ---
{"handle":"qa-f72019a380b2","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3dca5136-847a-41fa-9b96-9c173ad9b523
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88689c12-e26a-49da-af8b-3e3b7e3058de"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a8c48dc6-247c-4638-8d58-41f3535fb649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8c48dc6-247c-4638-8d58-41f3535fb649
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bdd1b7bf46e6","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8c48dc6-247c-4638-8d58-41f3535fb649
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
Location: /v1/conversations/cnv_f3f74149-ff1b-4a8b-bff6-81fbb3bba60f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f3f74149-ff1b-4a8b-bff6-81fbb3bba60f","subject":"Error contract","status":"open","region":"eu","participants":["qa-f72019a380b2","qa-bdd1b7bf46e6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.728019618Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f3f74149-ff1b-4a8b-bff6-81fbb3bba60f/messages
correlation: qa-060ac14c-6469-4325-b8ce-1fedb2f2f03b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-060ac14c-6469-4325-b8ce-1fedb2f2f03b
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-060ac14c-6469-4325-b8ce-1fedb2f2f03b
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_f3f74149-ff1b-4a8b-bff6-81fbb3bba60f/messages","correlationId":"qa-060ac14c-6469-4325-b8ce-1fedb2f2f03b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-51857165-e016-4295-a45c-d0dd59d1f18f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51857165-e016-4295-a45c-d0dd59d1f18f
Content-Type: application/json

--- request body ---
{"handle":"qa-bdd1b7bf46e6","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-51857165-e016-4295-a45c-d0dd59d1f18f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9d6fcd49-fb44-4bf7-a012-64315e994357"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5dc7820a-404e-4a0f-8219-d3e19b6ca6cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dc7820a-404e-4a0f-8219-d3e19b6ca6cf
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5dc7820a-404e-4a0f-8219-d3e19b6ca6cf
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
correlation: qa-2fe3abae-e0a7-4cd9-8828-7a92342dd40b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe3abae-e0a7-4cd9-8828-7a92342dd40b
Content-Type: application/json

--- request body ---
{"handle":"qa-bdd1b7bf46e6","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2fe3abae-e0a7-4cd9-8828-7a92342dd40b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2fe3abae-e0a7-4cd9-8828-7a92342dd40b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c88b89c9-9d38-452c-a6e9-670c7220c884

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c88b89c9-9d38-452c-a6e9-670c7220c884
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c88b89c9-9d38-452c-a6e9-670c7220c884
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-04025448-ac55-44a6-862f-db9b8639dfb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04025448-ac55-44a6-862f-db9b8639dfb8
Content-Type: application/json

--- request body ---
{"handle":"qa-f72019a380b2","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04025448-ac55-44a6-862f-db9b8639dfb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04025448-ac55-44a6-862f-db9b8639dfb8"}
```
