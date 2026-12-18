# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-a20d4597-33b6-47a7-a6af-cc21aa860523` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-aa89dbf2-3c34-4052-8cfd-40ae458e5d93` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-1cb317ca-5a14-4ea8-a9d2-80b2ddf36cd4` |
| 4 | `POST /v1/conversations` | 201 | 39 | `qa-aa0818ee-89a8-4d13-bb1e-627a388bc1ab` |
| 5 | `DELETE /v1/accounts/me` | 503 | 6 | `qa-b8fa0834-d33e-4c12-88c7-34793c20b2c4` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-6b146c30-d052-4353-b0fe-a34f21778c90` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5c667a1a-46c1-4696-97e4-a690d08a0624` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-69920dab-0ea7-4c00-8d6f-c3ab7cf27f69` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-dd3dc433-aef4-4551-9c42-f9cd9419a290` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-fe38c082-5af8-47fc-b76b-96f8e4c3337f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a20d4597-33b6-47a7-a6af-cc21aa860523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a20d4597-33b6-47a7-a6af-cc21aa860523
Content-Type: application/json

--- request body ---
{"handle":"qa-c6176543eabc","displayName":"QA c6176543eabc","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a20d4597-33b6-47a7-a6af-cc21aa860523
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 9
Location: /v1/accounts/qa-c6176543eabc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88a84e14-ee7a-4bd8-b59c-ec51598595cc","handle":"qa-c6176543eabc","displayName":"QA c6176543eabc","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.630423566Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aa89dbf2-3c34-4052-8cfd-40ae458e5d93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa89dbf2-3c34-4052-8cfd-40ae458e5d93
Content-Type: application/json

--- request body ---
{"handle":"qa-fcdc266645b0","displayName":"QA fcdc266645b0","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa89dbf2-3c34-4052-8cfd-40ae458e5d93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 9
Location: /v1/accounts/qa-fcdc266645b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a21a9d5-4353-418c-a5df-b4ad5e5c3a35","handle":"qa-fcdc266645b0","displayName":"QA fcdc266645b0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.692511975Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1cb317ca-5a14-4ea8-a9d2-80b2ddf36cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cb317ca-5a14-4ea8-a9d2-80b2ddf36cd4
Content-Type: application/json

--- request body ---
{"handle":"qa-c6176543eabc","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cb317ca-5a14-4ea8-a9d2-80b2ddf36cd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88a84e14-ee7a-4bd8-b59c-ec51598595cc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-aa0818ee-89a8-4d13-bb1e-627a388bc1ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa0818ee-89a8-4d13-bb1e-627a388bc1ab
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fcdc266645b0","subject":"Error contract","message":"Hi"}

--- response: 201 in 39 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa0818ee-89a8-4d13-bb1e-627a388bc1ab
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
Location: /v1/conversations/cnv_e8ec3a1f-1f4e-47ab-9084-013f249a7e52
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e8ec3a1f-1f4e-47ab-9084-013f249a7e52","subject":"Error contract","status":"open","region":"eu","participants":["qa-c6176543eabc","qa-fcdc266645b0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.797674976Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b8fa0834-d33e-4c12-88c7-34793c20b2c4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: febfda91-02f3-46d0-a866-297b4912c9a7
X-Correlation-Id: qa-b8fa0834-d33e-4c12-88c7-34793c20b2c4
Content-Type: application/json

--- response: 503 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8fa0834-d33e-4c12-88c7-34793c20b2c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-b8fa0834-d33e-4c12-88c7-34793c20b2c4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6b146c30-d052-4353-b0fe-a34f21778c90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b146c30-d052-4353-b0fe-a34f21778c90
Content-Type: application/json

--- request body ---
{"handle":"qa-fcdc266645b0","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b146c30-d052-4353-b0fe-a34f21778c90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a21a9d5-4353-418c-a5df-b4ad5e5c3a35"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5c667a1a-46c1-4696-97e4-a690d08a0624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c667a1a-46c1-4696-97e4-a690d08a0624
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5c667a1a-46c1-4696-97e4-a690d08a0624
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
correlation: qa-69920dab-0ea7-4c00-8d6f-c3ab7cf27f69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69920dab-0ea7-4c00-8d6f-c3ab7cf27f69
Content-Type: application/json

--- request body ---
{"handle":"qa-fcdc266645b0","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69920dab-0ea7-4c00-8d6f-c3ab7cf27f69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69920dab-0ea7-4c00-8d6f-c3ab7cf27f69"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd3dc433-aef4-4551-9c42-f9cd9419a290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd3dc433-aef4-4551-9c42-f9cd9419a290
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd3dc433-aef4-4551-9c42-f9cd9419a290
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
correlation: qa-fe38c082-5af8-47fc-b76b-96f8e4c3337f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe38c082-5af8-47fc-b76b-96f8e4c3337f
Content-Type: application/json

--- request body ---
{"handle":"qa-c6176543eabc","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe38c082-5af8-47fc-b76b-96f8e4c3337f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe38c082-5af8-47fc-b76b-96f8e4c3337f"}
```
