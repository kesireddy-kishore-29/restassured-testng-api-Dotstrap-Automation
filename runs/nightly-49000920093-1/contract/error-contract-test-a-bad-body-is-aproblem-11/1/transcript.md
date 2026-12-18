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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-fbf41b9d-e579-48ec-a2f7-8530e0f0c64f` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-a56b645a-5d93-4da7-8990-0ca0eccdf048` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-5f130980-87f6-43a8-8954-035337781db8` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-10e9060d-950a-49a3-a0e6-dff2bde65842` |
| 5 | `POST /v1/conversations` | 422 | 29 | `qa-570740a2-b4c4-4588-9441-98750cf08b1c` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-8e4d6342-3e80-4188-8777-6d83eea996b8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d95ce39d-6a8c-4d82-a529-f19f8663ed93` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-8bdd3361-cd05-4212-8bb5-7ac87f0da202` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-ac39d993-19a7-4124-afd8-f7580bbbc2ac` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-8b2f8ca7-486b-4d72-81bf-7a31275ccf75` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fbf41b9d-e579-48ec-a2f7-8530e0f0c64f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbf41b9d-e579-48ec-a2f7-8530e0f0c64f
Content-Type: application/json

--- request body ---
{"handle":"qa-e24482449013","displayName":"QA e24482449013","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbf41b9d-e579-48ec-a2f7-8530e0f0c64f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Location: /v1/accounts/qa-e24482449013
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e9d540d-9813-47c0-a8f4-a108edc04ba0","handle":"qa-e24482449013","displayName":"QA e24482449013","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.419456304Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a56b645a-5d93-4da7-8990-0ca0eccdf048

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a56b645a-5d93-4da7-8990-0ca0eccdf048
Content-Type: application/json

--- request body ---
{"handle":"qa-d42a53d8fe9c","displayName":"QA d42a53d8fe9c","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a56b645a-5d93-4da7-8990-0ca0eccdf048
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Location: /v1/accounts/qa-d42a53d8fe9c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a96bfbcf-e8c0-4219-be86-70a04d12fb95","handle":"qa-d42a53d8fe9c","displayName":"QA d42a53d8fe9c","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.460828582Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5f130980-87f6-43a8-8954-035337781db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f130980-87f6-43a8-8954-035337781db8
Content-Type: application/json

--- request body ---
{"handle":"qa-e24482449013","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f130980-87f6-43a8-8954-035337781db8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e9d540d-9813-47c0-a8f4-a108edc04ba0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-10e9060d-950a-49a3-a0e6-dff2bde65842

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10e9060d-950a-49a3-a0e6-dff2bde65842
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d42a53d8fe9c","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-10e9060d-950a-49a3-a0e6-dff2bde65842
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
Location: /v1/conversations/cnv_44ace80a-3cc4-4c39-b597-7dcd038a703d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_44ace80a-3cc4-4c39-b597-7dcd038a703d","subject":"Error contract","status":"open","region":"eu","participants":["qa-e24482449013","qa-d42a53d8fe9c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.539994991Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-570740a2-b4c4-4588-9441-98750cf08b1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-570740a2-b4c4-4588-9441-98750cf08b1c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d42a53d8fe9c","subject":" ","message":"Hi"}

--- response: 422 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-570740a2-b4c4-4588-9441-98750cf08b1c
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-570740a2-b4c4-4588-9441-98750cf08b1c","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8e4d6342-3e80-4188-8777-6d83eea996b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e4d6342-3e80-4188-8777-6d83eea996b8
Content-Type: application/json

--- request body ---
{"handle":"qa-d42a53d8fe9c","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e4d6342-3e80-4188-8777-6d83eea996b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a96bfbcf-e8c0-4219-be86-70a04d12fb95"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d95ce39d-6a8c-4d82-a529-f19f8663ed93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d95ce39d-6a8c-4d82-a529-f19f8663ed93
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d95ce39d-6a8c-4d82-a529-f19f8663ed93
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
correlation: qa-8bdd3361-cd05-4212-8bb5-7ac87f0da202

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bdd3361-cd05-4212-8bb5-7ac87f0da202
Content-Type: application/json

--- request body ---
{"handle":"qa-d42a53d8fe9c","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bdd3361-cd05-4212-8bb5-7ac87f0da202
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8bdd3361-cd05-4212-8bb5-7ac87f0da202"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac39d993-19a7-4124-afd8-f7580bbbc2ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac39d993-19a7-4124-afd8-f7580bbbc2ac
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac39d993-19a7-4124-afd8-f7580bbbc2ac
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
correlation: qa-8b2f8ca7-486b-4d72-81bf-7a31275ccf75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b2f8ca7-486b-4d72-81bf-7a31275ccf75
Content-Type: application/json

--- request body ---
{"handle":"qa-e24482449013","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b2f8ca7-486b-4d72-81bf-7a31275ccf75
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b2f8ca7-486b-4d72-81bf-7a31275ccf75"}
```
