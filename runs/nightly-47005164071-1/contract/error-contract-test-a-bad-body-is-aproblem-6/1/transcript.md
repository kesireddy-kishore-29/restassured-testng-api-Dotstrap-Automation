# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-869113a6-91e7-47f7-b49c-b09084b0a99a` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-56632392-d7d1-419f-bfac-c63794d598f1` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-a360fd97-a34a-4dcf-b4f7-c53c2440ed58` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-3c3a8ba9-cff6-4e6f-94a8-6bef2a1afe11` |
| 5 | `PATCH /v1/accounts/me` | 400 | 20 | `qa-36875550-e56a-4e76-b142-216e7c1fdc16` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-71777a7f-2c1c-46e9-81e2-9f736bc525aa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d5c92477-96ce-4ae8-8531-4454ec21e4a6` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-6c896e70-6dc8-42a2-a1ee-4d00bd6debb3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-83240ec8-cb8d-4908-b19f-a9f6510aeda4` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-42b88ffc-d296-4d67-9d66-8f41641c2193` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-869113a6-91e7-47f7-b49c-b09084b0a99a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-869113a6-91e7-47f7-b49c-b09084b0a99a
Content-Type: application/json

--- request body ---
{"handle":"qa-339af0e3a536","displayName":"QA 339af0e3a536","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-869113a6-91e7-47f7-b49c-b09084b0a99a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Location: /v1/accounts/qa-339af0e3a536
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60247ad8-c45e-437c-b993-877c2e53cd97","handle":"qa-339af0e3a536","displayName":"QA 339af0e3a536","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.100501085Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-56632392-d7d1-419f-bfac-c63794d598f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56632392-d7d1-419f-bfac-c63794d598f1
Content-Type: application/json

--- request body ---
{"handle":"qa-56fcdaaf410b","displayName":"QA 56fcdaaf410b","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-56632392-d7d1-419f-bfac-c63794d598f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-56fcdaaf410b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac6ede80-1c71-4073-9562-ebe4fe0b05f3","handle":"qa-56fcdaaf410b","displayName":"QA 56fcdaaf410b","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.153510532Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a360fd97-a34a-4dcf-b4f7-c53c2440ed58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a360fd97-a34a-4dcf-b4f7-c53c2440ed58
Content-Type: application/json

--- request body ---
{"handle":"qa-339af0e3a536","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a360fd97-a34a-4dcf-b4f7-c53c2440ed58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60247ad8-c45e-437c-b993-877c2e53cd97"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3c3a8ba9-cff6-4e6f-94a8-6bef2a1afe11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c3a8ba9-cff6-4e6f-94a8-6bef2a1afe11
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-56fcdaaf410b","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c3a8ba9-cff6-4e6f-94a8-6bef2a1afe11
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
Location: /v1/conversations/cnv_e30552d3-a693-48ef-be98-e5b028220757
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e30552d3-a693-48ef-be98-e5b028220757","subject":"Error contract","status":"open","region":"eu","participants":["qa-339af0e3a536","qa-56fcdaaf410b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.209712623Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-36875550-e56a-4e76-b142-216e7c1fdc16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36875550-e56a-4e76-b142-216e7c1fdc16
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36875550-e56a-4e76-b142-216e7c1fdc16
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-36875550-e56a-4e76-b142-216e7c1fdc16"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-71777a7f-2c1c-46e9-81e2-9f736bc525aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71777a7f-2c1c-46e9-81e2-9f736bc525aa
Content-Type: application/json

--- request body ---
{"handle":"qa-56fcdaaf410b","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-71777a7f-2c1c-46e9-81e2-9f736bc525aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac6ede80-1c71-4073-9562-ebe4fe0b05f3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5c92477-96ce-4ae8-8531-4454ec21e4a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5c92477-96ce-4ae8-8531-4454ec21e4a6
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5c92477-96ce-4ae8-8531-4454ec21e4a6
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
correlation: qa-6c896e70-6dc8-42a2-a1ee-4d00bd6debb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c896e70-6dc8-42a2-a1ee-4d00bd6debb3
Content-Type: application/json

--- request body ---
{"handle":"qa-56fcdaaf410b","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c896e70-6dc8-42a2-a1ee-4d00bd6debb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c896e70-6dc8-42a2-a1ee-4d00bd6debb3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83240ec8-cb8d-4908-b19f-a9f6510aeda4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83240ec8-cb8d-4908-b19f-a9f6510aeda4
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83240ec8-cb8d-4908-b19f-a9f6510aeda4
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
correlation: qa-42b88ffc-d296-4d67-9d66-8f41641c2193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42b88ffc-d296-4d67-9d66-8f41641c2193
Content-Type: application/json

--- request body ---
{"handle":"qa-339af0e3a536","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42b88ffc-d296-4d67-9d66-8f41641c2193
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42b88ffc-d296-4d67-9d66-8f41641c2193"}
```
