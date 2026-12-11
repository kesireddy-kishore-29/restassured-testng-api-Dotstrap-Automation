# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-36422058-1dab-4113-b63e-fae034b126db` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-922c325c-7c1d-4967-a18a-dcd410a25b6e` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-18678e97-2de2-4827-9e3d-88c809fd1c4e` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-d297fa33-ccd0-47a2-9fa5-daef1fb9cd12` |
| 5 | `POST /v1/conversations` | 400 | 16 | `qa-bb2de958-bafd-46e2-b8ae-6e1511df7737` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-2bcbace5-0d66-438d-a09a-4b942f5258db` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-bbea0343-5b27-485f-952c-5dd568d0e9b6` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-5f359470-e93e-403b-9f6e-d1ca360f8727` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-fe3f093f-b79c-4a6d-b466-497fb3eb2f2c` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-f164dec9-2ee7-4c6b-b1eb-e9ebdab78a12` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-36422058-1dab-4113-b63e-fae034b126db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36422058-1dab-4113-b63e-fae034b126db
Content-Type: application/json

--- request body ---
{"handle":"qa-c675fb9023bb","displayName":"QA c675fb9023bb","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-36422058-1dab-4113-b63e-fae034b126db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-c675fb9023bb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d75f469-2a88-4c6f-8d7f-a845906be090","handle":"qa-c675fb9023bb","displayName":"QA c675fb9023bb","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.692352966Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-922c325c-7c1d-4967-a18a-dcd410a25b6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-922c325c-7c1d-4967-a18a-dcd410a25b6e
Content-Type: application/json

--- request body ---
{"handle":"qa-fe4f196043c4","displayName":"QA fe4f196043c4","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-922c325c-7c1d-4967-a18a-dcd410a25b6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Location: /v1/accounts/qa-fe4f196043c4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df5ac962-c810-412f-bab0-01ff244c89af","handle":"qa-fe4f196043c4","displayName":"QA fe4f196043c4","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.725950626Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-18678e97-2de2-4827-9e3d-88c809fd1c4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18678e97-2de2-4827-9e3d-88c809fd1c4e
Content-Type: application/json

--- request body ---
{"handle":"qa-c675fb9023bb","password":"****"}

--- response: 200 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-18678e97-2de2-4827-9e3d-88c809fd1c4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d75f469-2a88-4c6f-8d7f-a845906be090"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d297fa33-ccd0-47a2-9fa5-daef1fb9cd12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d297fa33-ccd0-47a2-9fa5-daef1fb9cd12
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fe4f196043c4","subject":"Error contract","message":"Hi"}

--- response: 201 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-d297fa33-ccd0-47a2-9fa5-daef1fb9cd12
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
Location: /v1/conversations/cnv_aaa68c3a-3a01-4145-9c26-6fb43d1d31fc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_aaa68c3a-3a01-4145-9c26-6fb43d1d31fc","subject":"Error contract","status":"open","region":"eu","participants":["qa-c675fb9023bb","qa-fe4f196043c4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.795682233Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-bb2de958-bafd-46e2-b8ae-6e1511df7737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb2de958-bafd-46e2-b8ae-6e1511df7737
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb2de958-bafd-46e2-b8ae-6e1511df7737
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-bb2de958-bafd-46e2-b8ae-6e1511df7737"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2bcbace5-0d66-438d-a09a-4b942f5258db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bcbace5-0d66-438d-a09a-4b942f5258db
Content-Type: application/json

--- request body ---
{"handle":"qa-fe4f196043c4","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bcbace5-0d66-438d-a09a-4b942f5258db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df5ac962-c810-412f-bab0-01ff244c89af"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bbea0343-5b27-485f-952c-5dd568d0e9b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbea0343-5b27-485f-952c-5dd568d0e9b6
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bbea0343-5b27-485f-952c-5dd568d0e9b6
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
correlation: qa-5f359470-e93e-403b-9f6e-d1ca360f8727

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f359470-e93e-403b-9f6e-d1ca360f8727
Content-Type: application/json

--- request body ---
{"handle":"qa-fe4f196043c4","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f359470-e93e-403b-9f6e-d1ca360f8727
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5f359470-e93e-403b-9f6e-d1ca360f8727"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fe3f093f-b79c-4a6d-b466-497fb3eb2f2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe3f093f-b79c-4a6d-b466-497fb3eb2f2c
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fe3f093f-b79c-4a6d-b466-497fb3eb2f2c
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
correlation: qa-f164dec9-2ee7-4c6b-b1eb-e9ebdab78a12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f164dec9-2ee7-4c6b-b1eb-e9ebdab78a12
Content-Type: application/json

--- request body ---
{"handle":"qa-c675fb9023bb","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f164dec9-2ee7-4c6b-b1eb-e9ebdab78a12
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f164dec9-2ee7-4c6b-b1eb-e9ebdab78a12"}
```
