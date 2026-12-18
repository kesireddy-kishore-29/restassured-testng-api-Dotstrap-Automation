# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-8714a7a4-4b92-4fff-bfc2-39bf77053369` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-a35deba6-e357-4d82-aa27-76be4f57d574` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-24b77b3c-cc6c-494f-86e2-2d2e9bb91131` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-88b1e30a-bfc2-46f8-bb5a-4596df59b1bb` |
| 5 | `POST /v1/auth/token` | 503 | 15 | `qa-42be6ff8-a342-4df4-a287-8afd5c3ee8e1` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-81aedd23-cb22-4d63-a462-6a709becee9c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-c3119186-8fbd-4527-9a56-9b75ead7a62d` |
| 8 | `POST /v1/auth/token` | 401 | 43 | `qa-e9c8a622-f286-451a-a0c7-e0d8e7be2c43` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-f248cede-8533-4e85-a204-28ea01d5dbab` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-e1e035a7-486e-4cfe-bd29-150f537a5985` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8714a7a4-4b92-4fff-bfc2-39bf77053369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8714a7a4-4b92-4fff-bfc2-39bf77053369
Content-Type: application/json

--- request body ---
{"handle":"qa-b84a543638a9","displayName":"QA b84a543638a9","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8714a7a4-4b92-4fff-bfc2-39bf77053369
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-b84a543638a9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d0fbbfc-9e5d-4d24-ae34-953bc5b0ff8d","handle":"qa-b84a543638a9","displayName":"QA b84a543638a9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.931393910Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a35deba6-e357-4d82-aa27-76be4f57d574

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a35deba6-e357-4d82-aa27-76be4f57d574
Content-Type: application/json

--- request body ---
{"handle":"qa-f0dfdfca702a","displayName":"QA f0dfdfca702a","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a35deba6-e357-4d82-aa27-76be4f57d574
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Location: /v1/accounts/qa-f0dfdfca702a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3f942059-6c74-4484-9383-a86bb4a05a9e","handle":"qa-f0dfdfca702a","displayName":"QA f0dfdfca702a","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.965055465Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-24b77b3c-cc6c-494f-86e2-2d2e9bb91131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24b77b3c-cc6c-494f-86e2-2d2e9bb91131
Content-Type: application/json

--- request body ---
{"handle":"qa-b84a543638a9","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-24b77b3c-cc6c-494f-86e2-2d2e9bb91131
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d0fbbfc-9e5d-4d24-ae34-953bc5b0ff8d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-88b1e30a-bfc2-46f8-bb5a-4596df59b1bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88b1e30a-bfc2-46f8-bb5a-4596df59b1bb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f0dfdfca702a","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-88b1e30a-bfc2-46f8-bb5a-4596df59b1bb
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
Location: /v1/conversations/cnv_8cab5fc2-1179-4f8c-81cc-1d97e460c936
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8cab5fc2-1179-4f8c-81cc-1d97e460c936","subject":"Error contract","status":"open","region":"eu","participants":["qa-b84a543638a9","qa-f0dfdfca702a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.039509973Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-42be6ff8-a342-4df4-a287-8afd5c3ee8e1

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b1d842d2-fb0f-410d-8ea4-9cac6f4b82e0
X-Correlation-Id: qa-42be6ff8-a342-4df4-a287-8afd5c3ee8e1
Content-Type: application/json

--- request body ---
{"handle":"qa-b84a543638a9","password":"****"}

--- response: 503 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42be6ff8-a342-4df4-a287-8afd5c3ee8e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-42be6ff8-a342-4df4-a287-8afd5c3ee8e1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-81aedd23-cb22-4d63-a462-6a709becee9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81aedd23-cb22-4d63-a462-6a709becee9c
Content-Type: application/json

--- request body ---
{"handle":"qa-f0dfdfca702a","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-81aedd23-cb22-4d63-a462-6a709becee9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3f942059-6c74-4484-9383-a86bb4a05a9e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3119186-8fbd-4527-9a56-9b75ead7a62d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3119186-8fbd-4527-9a56-9b75ead7a62d
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3119186-8fbd-4527-9a56-9b75ead7a62d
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
correlation: qa-e9c8a622-f286-451a-a0c7-e0d8e7be2c43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9c8a622-f286-451a-a0c7-e0d8e7be2c43
Content-Type: application/json

--- request body ---
{"handle":"qa-f0dfdfca702a","password":"****"}

--- response: 401 in 43 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9c8a622-f286-451a-a0c7-e0d8e7be2c43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e9c8a622-f286-451a-a0c7-e0d8e7be2c43"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f248cede-8533-4e85-a204-28ea01d5dbab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f248cede-8533-4e85-a204-28ea01d5dbab
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f248cede-8533-4e85-a204-28ea01d5dbab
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
correlation: qa-e1e035a7-486e-4cfe-bd29-150f537a5985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1e035a7-486e-4cfe-bd29-150f537a5985
Content-Type: application/json

--- request body ---
{"handle":"qa-b84a543638a9","password":"****"}

--- response: 401 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1e035a7-486e-4cfe-bd29-150f537a5985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1e035a7-486e-4cfe-bd29-150f537a5985"}
```
