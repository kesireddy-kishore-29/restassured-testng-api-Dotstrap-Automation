# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-1cf9ab8b-3b57-47a3-99e7-7bfb54fa5480` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-f0db359e-12d3-4ac8-b321-508ad8669ec9` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-a7cec41c-4372-483d-96cf-2b8c662a324b` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-681bc63b-5992-4ad0-9108-f940ab0a4c3a` |
| 5 | `POST /v1/conversations` | 422 | 9 | `qa-0bf7c849-df34-4742-8663-b3d02f1be8c2` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-5d98e37f-a1fc-42d1-b4cd-427b231d90b1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-c5dde342-0b18-4c57-a265-dfcd6cc52a73` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-1249a81c-0fc9-48c9-8445-baaa7619ffcc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-861aeac6-d95a-4046-84bd-509d53f1c98c` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-2798362e-22d7-4e2d-b03a-84e38576b733` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1cf9ab8b-3b57-47a3-99e7-7bfb54fa5480

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cf9ab8b-3b57-47a3-99e7-7bfb54fa5480
Content-Type: application/json

--- request body ---
{"handle":"qa-b983eee6068c","displayName":"QA b983eee6068c","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cf9ab8b-3b57-47a3-99e7-7bfb54fa5480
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
Location: /v1/accounts/qa-b983eee6068c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_682d544b-5ef0-4e6d-8473-0b25ad498361","handle":"qa-b983eee6068c","displayName":"QA b983eee6068c","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.155947521Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f0db359e-12d3-4ac8-b321-508ad8669ec9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0db359e-12d3-4ac8-b321-508ad8669ec9
Content-Type: application/json

--- request body ---
{"handle":"qa-e3c0e347ab14","displayName":"QA e3c0e347ab14","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0db359e-12d3-4ac8-b321-508ad8669ec9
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
Location: /v1/accounts/qa-e3c0e347ab14
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5288a0e6-9ff6-41a0-bea9-cf25976c5ba6","handle":"qa-e3c0e347ab14","displayName":"QA e3c0e347ab14","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.227620642Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a7cec41c-4372-483d-96cf-2b8c662a324b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7cec41c-4372-483d-96cf-2b8c662a324b
Content-Type: application/json

--- request body ---
{"handle":"qa-b983eee6068c","password":"****"}

--- response: 200 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7cec41c-4372-483d-96cf-2b8c662a324b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_682d544b-5ef0-4e6d-8473-0b25ad498361"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-681bc63b-5992-4ad0-9108-f940ab0a4c3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-681bc63b-5992-4ad0-9108-f940ab0a4c3a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e3c0e347ab14","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-681bc63b-5992-4ad0-9108-f940ab0a4c3a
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
Location: /v1/conversations/cnv_f996e724-bc03-4ab8-a317-d93fd0a610ea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f996e724-bc03-4ab8-a317-d93fd0a610ea","subject":"Error contract","status":"open","region":"eu","participants":["qa-b983eee6068c","qa-e3c0e347ab14"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.373713733Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0bf7c849-df34-4742-8663-b3d02f1be8c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bf7c849-df34-4742-8663-b3d02f1be8c2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e3c0e347ab14","subject":" ","message":"Hi"}

--- response: 422 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bf7c849-df34-4742-8663-b3d02f1be8c2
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-0bf7c849-df34-4742-8663-b3d02f1be8c2","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5d98e37f-a1fc-42d1-b4cd-427b231d90b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d98e37f-a1fc-42d1-b4cd-427b231d90b1
Content-Type: application/json

--- request body ---
{"handle":"qa-e3c0e347ab14","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d98e37f-a1fc-42d1-b4cd-427b231d90b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5288a0e6-9ff6-41a0-bea9-cf25976c5ba6"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5dde342-0b18-4c57-a265-dfcd6cc52a73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5dde342-0b18-4c57-a265-dfcd6cc52a73
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c5dde342-0b18-4c57-a265-dfcd6cc52a73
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
correlation: qa-1249a81c-0fc9-48c9-8445-baaa7619ffcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1249a81c-0fc9-48c9-8445-baaa7619ffcc
Content-Type: application/json

--- request body ---
{"handle":"qa-e3c0e347ab14","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1249a81c-0fc9-48c9-8445-baaa7619ffcc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1249a81c-0fc9-48c9-8445-baaa7619ffcc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-861aeac6-d95a-4046-84bd-509d53f1c98c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-861aeac6-d95a-4046-84bd-509d53f1c98c
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-861aeac6-d95a-4046-84bd-509d53f1c98c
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
correlation: qa-2798362e-22d7-4e2d-b03a-84e38576b733

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2798362e-22d7-4e2d-b03a-84e38576b733
Content-Type: application/json

--- request body ---
{"handle":"qa-b983eee6068c","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2798362e-22d7-4e2d-b03a-84e38576b733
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2798362e-22d7-4e2d-b03a-84e38576b733"}
```
