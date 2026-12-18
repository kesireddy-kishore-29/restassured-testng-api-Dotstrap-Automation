# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-62c93067-306e-42aa-8436-577f80a07fe6` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-04369782-4376-4ed4-ad3b-8c244bc09a87` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-b3a2df1d-a7dc-4c1a-a239-cea3111c3269` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-ce8a6a97-06b7-4390-af66-aa79e7297b58` |
| 5 | `GET /v1/admin/stats` | 503 | 8 | `qa-b0c083f9-c071-4dbc-88b3-22063c4a5ac0` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-e616f847-8379-4674-938f-554755923f5e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-945b7bf4-5121-435d-892a-16718660783a` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-38ade05b-cbea-425a-9767-bae147972dfd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-527895ee-d386-4eaa-bf72-1033b7d5dea2` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-8efa46b7-3e5e-4afe-92eb-0806a4e14037` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-62c93067-306e-42aa-8436-577f80a07fe6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62c93067-306e-42aa-8436-577f80a07fe6
Content-Type: application/json

--- request body ---
{"handle":"qa-5f24b499f4f0","displayName":"QA 5f24b499f4f0","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-62c93067-306e-42aa-8436-577f80a07fe6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Location: /v1/accounts/qa-5f24b499f4f0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae503ad7-8072-49f7-ae4d-d4ae3cd262b4","handle":"qa-5f24b499f4f0","displayName":"QA 5f24b499f4f0","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.116568577Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-04369782-4376-4ed4-ad3b-8c244bc09a87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04369782-4376-4ed4-ad3b-8c244bc09a87
Content-Type: application/json

--- request body ---
{"handle":"qa-e6be54257a7b","displayName":"QA e6be54257a7b","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-04369782-4376-4ed4-ad3b-8c244bc09a87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Location: /v1/accounts/qa-e6be54257a7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c49eeab3-cd07-4aac-bfa0-088bcad938da","handle":"qa-e6be54257a7b","displayName":"QA e6be54257a7b","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.190518076Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b3a2df1d-a7dc-4c1a-a239-cea3111c3269

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3a2df1d-a7dc-4c1a-a239-cea3111c3269
Content-Type: application/json

--- request body ---
{"handle":"qa-5f24b499f4f0","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3a2df1d-a7dc-4c1a-a239-cea3111c3269
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae503ad7-8072-49f7-ae4d-d4ae3cd262b4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ce8a6a97-06b7-4390-af66-aa79e7297b58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce8a6a97-06b7-4390-af66-aa79e7297b58
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e6be54257a7b","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce8a6a97-06b7-4390-af66-aa79e7297b58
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
Location: /v1/conversations/cnv_a9c142d2-75bd-42b8-86bc-a21b06d48ed3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a9c142d2-75bd-42b8-86bc-a21b06d48ed3","subject":"Error contract","status":"open","region":"eu","participants":["qa-5f24b499f4f0","qa-e6be54257a7b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:33.241010156Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-b0c083f9-c071-4dbc-88b3-22063c4a5ac0

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 5d3940a4-8d37-4515-88f0-a54b3b744d63
X-Correlation-Id: qa-b0c083f9-c071-4dbc-88b3-22063c4a5ac0
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0c083f9-c071-4dbc-88b3-22063c4a5ac0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-b0c083f9-c071-4dbc-88b3-22063c4a5ac0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e616f847-8379-4674-938f-554755923f5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e616f847-8379-4674-938f-554755923f5e
Content-Type: application/json

--- request body ---
{"handle":"qa-e6be54257a7b","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e616f847-8379-4674-938f-554755923f5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c49eeab3-cd07-4aac-bfa0-088bcad938da"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-945b7bf4-5121-435d-892a-16718660783a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-945b7bf4-5121-435d-892a-16718660783a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-945b7bf4-5121-435d-892a-16718660783a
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
correlation: qa-38ade05b-cbea-425a-9767-bae147972dfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38ade05b-cbea-425a-9767-bae147972dfd
Content-Type: application/json

--- request body ---
{"handle":"qa-e6be54257a7b","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38ade05b-cbea-425a-9767-bae147972dfd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-38ade05b-cbea-425a-9767-bae147972dfd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-527895ee-d386-4eaa-bf72-1033b7d5dea2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-527895ee-d386-4eaa-bf72-1033b7d5dea2
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-527895ee-d386-4eaa-bf72-1033b7d5dea2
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
correlation: qa-8efa46b7-3e5e-4afe-92eb-0806a4e14037

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8efa46b7-3e5e-4afe-92eb-0806a4e14037
Content-Type: application/json

--- request body ---
{"handle":"qa-5f24b499f4f0","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8efa46b7-3e5e-4afe-92eb-0806a4e14037
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8efa46b7-3e5e-4afe-92eb-0806a4e14037"}
```
