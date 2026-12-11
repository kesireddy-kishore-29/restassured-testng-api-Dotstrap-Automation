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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-e01c87ef-ef77-4fab-9fde-420840bc0d20` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-478d5018-83ca-4c25-ba12-92730d1c4344` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-8945e11b-f220-4213-aab7-a4ec19ec1f18` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-1766db4e-268e-4e05-ab69-24db58472fb6` |
| 5 | `PATCH /v1/accounts/me` | 400 | 12 | `qa-cdb59bdd-3979-4b41-a7db-81a6c1f846b4` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-f382049f-2a0b-4038-805d-ff072fc2f3e7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-97b3b902-e8e5-4c74-8515-aec67b951746` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-0ffcb4a1-d083-40c5-a2e0-6942e4590744` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c3a9da10-3717-4ee4-b6b3-fec3879d71b6` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-ecf5f74c-191c-4977-960c-5c0cdb4731cd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e01c87ef-ef77-4fab-9fde-420840bc0d20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e01c87ef-ef77-4fab-9fde-420840bc0d20
Content-Type: application/json

--- request body ---
{"handle":"qa-bc9fea33d9f5","displayName":"QA bc9fea33d9f5","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e01c87ef-ef77-4fab-9fde-420840bc0d20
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
Location: /v1/accounts/qa-bc9fea33d9f5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d6c954c-4529-48df-a5a4-e6a023f1984b","handle":"qa-bc9fea33d9f5","displayName":"QA bc9fea33d9f5","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.565137031Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-478d5018-83ca-4c25-ba12-92730d1c4344

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-478d5018-83ca-4c25-ba12-92730d1c4344
Content-Type: application/json

--- request body ---
{"handle":"qa-27c80798a9f4","displayName":"QA 27c80798a9f4","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-478d5018-83ca-4c25-ba12-92730d1c4344
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Location: /v1/accounts/qa-27c80798a9f4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb094e79-3513-4e3b-b004-cc6af4773650","handle":"qa-27c80798a9f4","displayName":"QA 27c80798a9f4","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.602751835Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8945e11b-f220-4213-aab7-a4ec19ec1f18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8945e11b-f220-4213-aab7-a4ec19ec1f18
Content-Type: application/json

--- request body ---
{"handle":"qa-bc9fea33d9f5","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8945e11b-f220-4213-aab7-a4ec19ec1f18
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d6c954c-4529-48df-a5a4-e6a023f1984b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1766db4e-268e-4e05-ab69-24db58472fb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1766db4e-268e-4e05-ab69-24db58472fb6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-27c80798a9f4","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1766db4e-268e-4e05-ab69-24db58472fb6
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
Location: /v1/conversations/cnv_be057d51-68fc-44b8-903c-42aaa5d9d6e6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be057d51-68fc-44b8-903c-42aaa5d9d6e6","subject":"Error contract","status":"open","region":"eu","participants":["qa-bc9fea33d9f5","qa-27c80798a9f4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.667272385Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-cdb59bdd-3979-4b41-a7db-81a6c1f846b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdb59bdd-3979-4b41-a7db-81a6c1f846b4
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdb59bdd-3979-4b41-a7db-81a6c1f846b4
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-cdb59bdd-3979-4b41-a7db-81a6c1f846b4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f382049f-2a0b-4038-805d-ff072fc2f3e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f382049f-2a0b-4038-805d-ff072fc2f3e7
Content-Type: application/json

--- request body ---
{"handle":"qa-27c80798a9f4","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-f382049f-2a0b-4038-805d-ff072fc2f3e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb094e79-3513-4e3b-b004-cc6af4773650"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97b3b902-e8e5-4c74-8515-aec67b951746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97b3b902-e8e5-4c74-8515-aec67b951746
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97b3b902-e8e5-4c74-8515-aec67b951746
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
correlation: qa-0ffcb4a1-d083-40c5-a2e0-6942e4590744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ffcb4a1-d083-40c5-a2e0-6942e4590744
Content-Type: application/json

--- request body ---
{"handle":"qa-27c80798a9f4","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ffcb4a1-d083-40c5-a2e0-6942e4590744
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ffcb4a1-d083-40c5-a2e0-6942e4590744"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c3a9da10-3717-4ee4-b6b3-fec3879d71b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3a9da10-3717-4ee4-b6b3-fec3879d71b6
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c3a9da10-3717-4ee4-b6b3-fec3879d71b6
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
correlation: qa-ecf5f74c-191c-4977-960c-5c0cdb4731cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecf5f74c-191c-4977-960c-5c0cdb4731cd
Content-Type: application/json

--- request body ---
{"handle":"qa-bc9fea33d9f5","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecf5f74c-191c-4977-960c-5c0cdb4731cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ecf5f74c-191c-4977-960c-5c0cdb4731cd"}
```
