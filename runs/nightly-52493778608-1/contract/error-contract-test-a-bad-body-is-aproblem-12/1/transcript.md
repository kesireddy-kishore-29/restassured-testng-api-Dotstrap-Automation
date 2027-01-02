# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-156a335a-c135-4725-8c98-da03a8c1e293` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-9c6492c9-3510-41c3-832d-0c7e3255d98d` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-6d56df0b-bba1-4901-9ecd-c280970f8636` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-0df3ab3d-7970-4f2a-9d24-2b2d79db8b9e` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 9 | `qa-adee089e-9326-47c3-b4a7-c66a16b4cc34` |
| 6 | `POST /v1/auth/token` | 200 | 10 | `qa-126030eb-b9c6-4746-ab09-90864a692707` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-db66a658-5029-446d-853c-7f40d9e09fb9` |
| 8 | `POST /v1/auth/token` | 401 | 64 | `qa-c9cd8605-8264-414d-a2ca-b1ed0f911c74` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-df99cbb0-d391-4416-825d-b638f22095a8` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-2ab48b6a-f083-4d86-ad00-0c5c401e7c3a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-156a335a-c135-4725-8c98-da03a8c1e293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-156a335a-c135-4725-8c98-da03a8c1e293
Content-Type: application/json

--- request body ---
{"handle":"qa-8dda5f58de6b","displayName":"QA 8dda5f58de6b","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-156a335a-c135-4725-8c98-da03a8c1e293
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Location: /v1/accounts/qa-8dda5f58de6b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e974fb72-0f81-4b35-85c6-36dd0d0ecc00","handle":"qa-8dda5f58de6b","displayName":"QA 8dda5f58de6b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.261533814Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9c6492c9-3510-41c3-832d-0c7e3255d98d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c6492c9-3510-41c3-832d-0c7e3255d98d
Content-Type: application/json

--- request body ---
{"handle":"qa-0d97dc2ab8fc","displayName":"QA 0d97dc2ab8fc","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c6492c9-3510-41c3-832d-0c7e3255d98d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 7
Location: /v1/accounts/qa-0d97dc2ab8fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_617fb55c-e6c0-4218-bdb9-aa239e016a6a","handle":"qa-0d97dc2ab8fc","displayName":"QA 0d97dc2ab8fc","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.316849892Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6d56df0b-bba1-4901-9ecd-c280970f8636

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d56df0b-bba1-4901-9ecd-c280970f8636
Content-Type: application/json

--- request body ---
{"handle":"qa-8dda5f58de6b","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d56df0b-bba1-4901-9ecd-c280970f8636
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e974fb72-0f81-4b35-85c6-36dd0d0ecc00"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0df3ab3d-7970-4f2a-9d24-2b2d79db8b9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0df3ab3d-7970-4f2a-9d24-2b2d79db8b9e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d97dc2ab8fc","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-0df3ab3d-7970-4f2a-9d24-2b2d79db8b9e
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
Location: /v1/conversations/cnv_7ed0c09c-5fa9-41a9-9915-5a2352bf1c58
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7ed0c09c-5fa9-41a9-9915-5a2352bf1c58","subject":"Error contract","status":"open","region":"eu","participants":["qa-8dda5f58de6b","qa-0d97dc2ab8fc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.372061146Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7ed0c09c-5fa9-41a9-9915-5a2352bf1c58/messages
correlation: qa-adee089e-9326-47c3-b4a7-c66a16b4cc34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adee089e-9326-47c3-b4a7-c66a16b4cc34
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adee089e-9326-47c3-b4a7-c66a16b4cc34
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_7ed0c09c-5fa9-41a9-9915-5a2352bf1c58/messages","correlationId":"qa-adee089e-9326-47c3-b4a7-c66a16b4cc34"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-126030eb-b9c6-4746-ab09-90864a692707

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-126030eb-b9c6-4746-ab09-90864a692707
Content-Type: application/json

--- request body ---
{"handle":"qa-0d97dc2ab8fc","password":"****"}

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-126030eb-b9c6-4746-ab09-90864a692707
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_617fb55c-e6c0-4218-bdb9-aa239e016a6a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db66a658-5029-446d-853c-7f40d9e09fb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db66a658-5029-446d-853c-7f40d9e09fb9
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db66a658-5029-446d-853c-7f40d9e09fb9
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
correlation: qa-c9cd8605-8264-414d-a2ca-b1ed0f911c74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9cd8605-8264-414d-a2ca-b1ed0f911c74
Content-Type: application/json

--- request body ---
{"handle":"qa-0d97dc2ab8fc","password":"****"}

--- response: 401 in 64 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9cd8605-8264-414d-a2ca-b1ed0f911c74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c9cd8605-8264-414d-a2ca-b1ed0f911c74"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df99cbb0-d391-4416-825d-b638f22095a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df99cbb0-d391-4416-825d-b638f22095a8
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df99cbb0-d391-4416-825d-b638f22095a8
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
correlation: qa-2ab48b6a-f083-4d86-ad00-0c5c401e7c3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ab48b6a-f083-4d86-ad00-0c5c401e7c3a
Content-Type: application/json

--- request body ---
{"handle":"qa-8dda5f58de6b","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2ab48b6a-f083-4d86-ad00-0c5c401e7c3a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2ab48b6a-f083-4d86-ad00-0c5c401e7c3a"}
```
