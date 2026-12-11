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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-6b20a324-aa27-4714-8f77-7730ea6a87bf` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-d0ad5454-3d21-4724-9032-c27ac3cb4c46` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-e737a7be-e924-4827-95f0-2c0e0c8bb718` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-a3545d31-3e85-4625-91aa-55a29a9c8e90` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 19 | `qa-091d087b-f710-425f-9f58-c8044c0cd895` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-4f01b83e-c832-4a0c-88b9-6f5e105b097e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-7e637d3e-5a62-439d-aa89-1fc350893db2` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-6622e21c-7d61-42e0-9689-cdde481a3b0b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-f2ec0ba9-da15-4d9a-99d0-bd8060047449` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-97b7b710-4cc9-45ba-9351-548e56a5eaf8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6b20a324-aa27-4714-8f77-7730ea6a87bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b20a324-aa27-4714-8f77-7730ea6a87bf
Content-Type: application/json

--- request body ---
{"handle":"qa-73a964ad9e49","displayName":"QA 73a964ad9e49","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b20a324-aa27-4714-8f77-7730ea6a87bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Location: /v1/accounts/qa-73a964ad9e49
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5420bd45-80a3-4a6b-a3b2-4b66626eeff9","handle":"qa-73a964ad9e49","displayName":"QA 73a964ad9e49","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.527650317Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d0ad5454-3d21-4724-9032-c27ac3cb4c46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0ad5454-3d21-4724-9032-c27ac3cb4c46
Content-Type: application/json

--- request body ---
{"handle":"qa-16a1685a9a52","displayName":"QA 16a1685a9a52","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0ad5454-3d21-4724-9032-c27ac3cb4c46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Location: /v1/accounts/qa-16a1685a9a52
X-Served-Region: eu
Content-Length: 181

{"id":"acc_655d0728-1a53-47c1-82cf-11474f521ce7","handle":"qa-16a1685a9a52","displayName":"QA 16a1685a9a52","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.574683765Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e737a7be-e924-4827-95f0-2c0e0c8bb718

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e737a7be-e924-4827-95f0-2c0e0c8bb718
Content-Type: application/json

--- request body ---
{"handle":"qa-73a964ad9e49","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e737a7be-e924-4827-95f0-2c0e0c8bb718
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5420bd45-80a3-4a6b-a3b2-4b66626eeff9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a3545d31-3e85-4625-91aa-55a29a9c8e90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3545d31-3e85-4625-91aa-55a29a9c8e90
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-16a1685a9a52","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3545d31-3e85-4625-91aa-55a29a9c8e90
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
Location: /v1/conversations/cnv_b52f5d09-295c-4593-ae0f-07c7ca383920
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b52f5d09-295c-4593-ae0f-07c7ca383920","subject":"Error contract","status":"open","region":"eu","participants":["qa-73a964ad9e49","qa-16a1685a9a52"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.680928297Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b52f5d09-295c-4593-ae0f-07c7ca383920/read
correlation: qa-091d087b-f710-425f-9f58-c8044c0cd895

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b2c1856a-de0b-4e91-9e6b-8d14f11b6c1d
X-Correlation-Id: qa-091d087b-f710-425f-9f58-c8044c0cd895
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-091d087b-f710-425f-9f58-c8044c0cd895
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_b52f5d09-295c-4593-ae0f-07c7ca383920/read","correlationId":"qa-091d087b-f710-425f-9f58-c8044c0cd895"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4f01b83e-c832-4a0c-88b9-6f5e105b097e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f01b83e-c832-4a0c-88b9-6f5e105b097e
Content-Type: application/json

--- request body ---
{"handle":"qa-16a1685a9a52","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f01b83e-c832-4a0c-88b9-6f5e105b097e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_655d0728-1a53-47c1-82cf-11474f521ce7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e637d3e-5a62-439d-aa89-1fc350893db2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e637d3e-5a62-439d-aa89-1fc350893db2
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e637d3e-5a62-439d-aa89-1fc350893db2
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
correlation: qa-6622e21c-7d61-42e0-9689-cdde481a3b0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6622e21c-7d61-42e0-9689-cdde481a3b0b
Content-Type: application/json

--- request body ---
{"handle":"qa-16a1685a9a52","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6622e21c-7d61-42e0-9689-cdde481a3b0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6622e21c-7d61-42e0-9689-cdde481a3b0b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2ec0ba9-da15-4d9a-99d0-bd8060047449

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2ec0ba9-da15-4d9a-99d0-bd8060047449
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2ec0ba9-da15-4d9a-99d0-bd8060047449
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
correlation: qa-97b7b710-4cc9-45ba-9351-548e56a5eaf8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97b7b710-4cc9-45ba-9351-548e56a5eaf8
Content-Type: application/json

--- request body ---
{"handle":"qa-73a964ad9e49","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97b7b710-4cc9-45ba-9351-548e56a5eaf8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-97b7b710-4cc9-45ba-9351-548e56a5eaf8"}
```
