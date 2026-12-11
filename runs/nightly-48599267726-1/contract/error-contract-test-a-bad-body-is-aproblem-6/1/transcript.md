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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-8b1b36f5-b6f9-47e3-9fa2-83130726778c` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-5e7b958e-9616-4db2-b60f-c2539bec84f0` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-9b8531a9-4fe2-4b89-86c4-60b37ddafd82` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-862e17ae-3415-48a9-ac39-b0ccabe557b5` |
| 5 | `PATCH /v1/accounts/me` | 400 | 21 | `qa-2e581dee-7a70-4a5b-b10c-f0f3378d9bc7` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-1e235e99-fb80-4a4d-be4d-22501d9fee9b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-ca13d9f1-1488-46ff-a379-6aac735c5fb9` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-7344917f-47fe-4c67-8f20-bf1c4fcb2375` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-456e85fb-d1ec-450f-b2d8-92619736e49b` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-169891e9-bb36-4c29-bd15-3768c6f229cb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b1b36f5-b6f9-47e3-9fa2-83130726778c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b1b36f5-b6f9-47e3-9fa2-83130726778c
Content-Type: application/json

--- request body ---
{"handle":"qa-7e57957b3f1d","displayName":"QA 7e57957b3f1d","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b1b36f5-b6f9-47e3-9fa2-83130726778c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 7
Location: /v1/accounts/qa-7e57957b3f1d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_21df0d36-ed65-48d1-922c-094f6c128d67","handle":"qa-7e57957b3f1d","displayName":"QA 7e57957b3f1d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.608787669Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e7b958e-9616-4db2-b60f-c2539bec84f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e7b958e-9616-4db2-b60f-c2539bec84f0
Content-Type: application/json

--- request body ---
{"handle":"qa-094ed5ec4ba8","displayName":"QA 094ed5ec4ba8","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e7b958e-9616-4db2-b60f-c2539bec84f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 7
Location: /v1/accounts/qa-094ed5ec4ba8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5c065d9-9b93-4020-8c3e-40c244a1ade9","handle":"qa-094ed5ec4ba8","displayName":"QA 094ed5ec4ba8","region":"eu","role":"user","createdAt":"2026-12-10T16:58:21.689253353Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9b8531a9-4fe2-4b89-86c4-60b37ddafd82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b8531a9-4fe2-4b89-86c4-60b37ddafd82
Content-Type: application/json

--- request body ---
{"handle":"qa-7e57957b3f1d","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b8531a9-4fe2-4b89-86c4-60b37ddafd82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_21df0d36-ed65-48d1-922c-094f6c128d67"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-862e17ae-3415-48a9-ac39-b0ccabe557b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-862e17ae-3415-48a9-ac39-b0ccabe557b5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-094ed5ec4ba8","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-862e17ae-3415-48a9-ac39-b0ccabe557b5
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
Location: /v1/conversations/cnv_016e0828-0b59-4f32-b636-1471be97fce6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_016e0828-0b59-4f32-b636-1471be97fce6","subject":"Error contract","status":"open","region":"eu","participants":["qa-7e57957b3f1d","qa-094ed5ec4ba8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:21.760453012Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-2e581dee-7a70-4a5b-b10c-f0f3378d9bc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e581dee-7a70-4a5b-b10c-f0f3378d9bc7
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e581dee-7a70-4a5b-b10c-f0f3378d9bc7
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-2e581dee-7a70-4a5b-b10c-f0f3378d9bc7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1e235e99-fb80-4a4d-be4d-22501d9fee9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e235e99-fb80-4a4d-be4d-22501d9fee9b
Content-Type: application/json

--- request body ---
{"handle":"qa-094ed5ec4ba8","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e235e99-fb80-4a4d-be4d-22501d9fee9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5c065d9-9b93-4020-8c3e-40c244a1ade9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca13d9f1-1488-46ff-a379-6aac735c5fb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca13d9f1-1488-46ff-a379-6aac735c5fb9
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca13d9f1-1488-46ff-a379-6aac735c5fb9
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
correlation: qa-7344917f-47fe-4c67-8f20-bf1c4fcb2375

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7344917f-47fe-4c67-8f20-bf1c4fcb2375
Content-Type: application/json

--- request body ---
{"handle":"qa-094ed5ec4ba8","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7344917f-47fe-4c67-8f20-bf1c4fcb2375
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7344917f-47fe-4c67-8f20-bf1c4fcb2375"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-456e85fb-d1ec-450f-b2d8-92619736e49b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-456e85fb-d1ec-450f-b2d8-92619736e49b
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-456e85fb-d1ec-450f-b2d8-92619736e49b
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
correlation: qa-169891e9-bb36-4c29-bd15-3768c6f229cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-169891e9-bb36-4c29-bd15-3768c6f229cb
Content-Type: application/json

--- request body ---
{"handle":"qa-7e57957b3f1d","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-169891e9-bb36-4c29-bd15-3768c6f229cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-169891e9-bb36-4c29-bd15-3768c6f229cb"}
```
