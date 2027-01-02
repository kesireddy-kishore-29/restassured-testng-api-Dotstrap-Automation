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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-101e7d4d-120d-46c8-b6fe-933324b95c1a` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-db387d5f-c108-4431-9ccc-df30eea9b589` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-bcf106f2-f6db-48cd-8a65-beea20730bac` |
| 4 | `POST /v1/conversations` | 201 | 39 | `qa-98ef19c9-4ab8-4a65-bef0-88f268f3a41a` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 24 | `qa-54518889-c995-4579-aee5-17f945608dce` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-916d1fa3-a27d-41f7-94cc-1e1a1152b937` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-f4c0dd2d-0b96-48ff-b325-e50ad74ff1f9` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-34a4aa6a-90bc-4221-9cd8-30570df32f86` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-9c737d2e-d691-439f-a66e-fdee7f411e25` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-aba4335c-beb5-49b1-8628-74f8dc569738` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-101e7d4d-120d-46c8-b6fe-933324b95c1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-101e7d4d-120d-46c8-b6fe-933324b95c1a
Content-Type: application/json

--- request body ---
{"handle":"qa-3c0b7ad19da9","displayName":"QA 3c0b7ad19da9","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-101e7d4d-120d-46c8-b6fe-933324b95c1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Location: /v1/accounts/qa-3c0b7ad19da9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6522d777-3f7b-4735-aeaa-7509c772fe49","handle":"qa-3c0b7ad19da9","displayName":"QA 3c0b7ad19da9","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.010940118Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-db387d5f-c108-4431-9ccc-df30eea9b589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db387d5f-c108-4431-9ccc-df30eea9b589
Content-Type: application/json

--- request body ---
{"handle":"qa-6540f1382f93","displayName":"QA 6540f1382f93","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-db387d5f-c108-4431-9ccc-df30eea9b589
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Location: /v1/accounts/qa-6540f1382f93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70a028e4-1a68-425a-8870-28adf8ed9941","handle":"qa-6540f1382f93","displayName":"QA 6540f1382f93","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.067467538Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bcf106f2-f6db-48cd-8a65-beea20730bac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf106f2-f6db-48cd-8a65-beea20730bac
Content-Type: application/json

--- request body ---
{"handle":"qa-3c0b7ad19da9","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcf106f2-f6db-48cd-8a65-beea20730bac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6522d777-3f7b-4735-aeaa-7509c772fe49"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-98ef19c9-4ab8-4a65-bef0-88f268f3a41a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98ef19c9-4ab8-4a65-bef0-88f268f3a41a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6540f1382f93","subject":"Error contract","message":"Hi"}

--- response: 201 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-98ef19c9-4ab8-4a65-bef0-88f268f3a41a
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
Location: /v1/conversations/cnv_e2640518-58b2-4ace-bc3a-32fc1007dd04
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e2640518-58b2-4ace-bc3a-32fc1007dd04","subject":"Error contract","status":"open","region":"eu","participants":["qa-3c0b7ad19da9","qa-6540f1382f93"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.180003675Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_e2640518-58b2-4ace-bc3a-32fc1007dd04/messages
correlation: qa-54518889-c995-4579-aee5-17f945608dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54518889-c995-4579-aee5-17f945608dce
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54518889-c995-4579-aee5-17f945608dce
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_e2640518-58b2-4ace-bc3a-32fc1007dd04/messages","correlationId":"qa-54518889-c995-4579-aee5-17f945608dce"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-916d1fa3-a27d-41f7-94cc-1e1a1152b937

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-916d1fa3-a27d-41f7-94cc-1e1a1152b937
Content-Type: application/json

--- request body ---
{"handle":"qa-6540f1382f93","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-916d1fa3-a27d-41f7-94cc-1e1a1152b937
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70a028e4-1a68-425a-8870-28adf8ed9941"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4c0dd2d-0b96-48ff-b325-e50ad74ff1f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4c0dd2d-0b96-48ff-b325-e50ad74ff1f9
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4c0dd2d-0b96-48ff-b325-e50ad74ff1f9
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
correlation: qa-34a4aa6a-90bc-4221-9cd8-30570df32f86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34a4aa6a-90bc-4221-9cd8-30570df32f86
Content-Type: application/json

--- request body ---
{"handle":"qa-6540f1382f93","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34a4aa6a-90bc-4221-9cd8-30570df32f86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34a4aa6a-90bc-4221-9cd8-30570df32f86"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9c737d2e-d691-439f-a66e-fdee7f411e25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c737d2e-d691-439f-a66e-fdee7f411e25
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9c737d2e-d691-439f-a66e-fdee7f411e25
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
correlation: qa-aba4335c-beb5-49b1-8628-74f8dc569738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aba4335c-beb5-49b1-8628-74f8dc569738
Content-Type: application/json

--- request body ---
{"handle":"qa-3c0b7ad19da9","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aba4335c-beb5-49b1-8628-74f8dc569738
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aba4335c-beb5-49b1-8628-74f8dc569738"}
```
