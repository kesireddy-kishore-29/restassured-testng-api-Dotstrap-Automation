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
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-ca3bd71d-e839-4163-a26a-0e37d1c1accd` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-8656ed13-92ee-4559-a079-65403736c666` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-e7af469f-f5e8-4b66-8ac0-f54c3a6b1cc5` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-a7e278ca-b0bb-41b9-82ab-5899e6c1abc5` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 25 | `qa-54e58fdc-aadd-475f-9dbf-ada76a8d24e0` |
| 6 | `POST /v1/auth/token` | 200 | 21 | `qa-cc9db6dd-7faf-4387-9baf-3dc65e4d6543` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-73b785d7-5563-41ca-a59e-97c0b690e3b5` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-7f4b3d3a-28c7-4722-870f-812390c0ef55` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-5817c703-68eb-4d5f-89a2-0f7fa6292c8b` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-724f9384-607d-479a-8f85-eb512f390cb8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ca3bd71d-e839-4163-a26a-0e37d1c1accd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca3bd71d-e839-4163-a26a-0e37d1c1accd
Content-Type: application/json

--- request body ---
{"handle":"qa-0821b92d2a4c","displayName":"QA 0821b92d2a4c","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca3bd71d-e839-4163-a26a-0e37d1c1accd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 6
Location: /v1/accounts/qa-0821b92d2a4c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_381c2266-9773-416a-baaf-d4bcda5d210f","handle":"qa-0821b92d2a4c","displayName":"QA 0821b92d2a4c","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.370303588Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8656ed13-92ee-4559-a079-65403736c666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8656ed13-92ee-4559-a079-65403736c666
Content-Type: application/json

--- request body ---
{"handle":"qa-110a9bba2a4b","displayName":"QA 110a9bba2a4b","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8656ed13-92ee-4559-a079-65403736c666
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
Location: /v1/accounts/qa-110a9bba2a4b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f2d919d2-eeb0-4209-94f6-e6be81051c0a","handle":"qa-110a9bba2a4b","displayName":"QA 110a9bba2a4b","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.468360883Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e7af469f-f5e8-4b66-8ac0-f54c3a6b1cc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7af469f-f5e8-4b66-8ac0-f54c3a6b1cc5
Content-Type: application/json

--- request body ---
{"handle":"qa-0821b92d2a4c","password":"****"}

--- response: 200 in 50 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7af469f-f5e8-4b66-8ac0-f54c3a6b1cc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_381c2266-9773-416a-baaf-d4bcda5d210f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a7e278ca-b0bb-41b9-82ab-5899e6c1abc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7e278ca-b0bb-41b9-82ab-5899e6c1abc5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-110a9bba2a4b","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7e278ca-b0bb-41b9-82ab-5899e6c1abc5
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
Location: /v1/conversations/cnv_2b98f791-654c-41bb-becb-8f4d9707255d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2b98f791-654c-41bb-becb-8f4d9707255d","subject":"Error contract","status":"open","region":"eu","participants":["qa-0821b92d2a4c","qa-110a9bba2a4b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.576563276Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_2b98f791-654c-41bb-becb-8f4d9707255d/messages
correlation: qa-54e58fdc-aadd-475f-9dbf-ada76a8d24e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54e58fdc-aadd-475f-9dbf-ada76a8d24e0
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54e58fdc-aadd-475f-9dbf-ada76a8d24e0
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_2b98f791-654c-41bb-becb-8f4d9707255d/messages","correlationId":"qa-54e58fdc-aadd-475f-9dbf-ada76a8d24e0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cc9db6dd-7faf-4387-9baf-3dc65e4d6543

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc9db6dd-7faf-4387-9baf-3dc65e4d6543
Content-Type: application/json

--- request body ---
{"handle":"qa-110a9bba2a4b","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc9db6dd-7faf-4387-9baf-3dc65e4d6543
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f2d919d2-eeb0-4209-94f6-e6be81051c0a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-73b785d7-5563-41ca-a59e-97c0b690e3b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73b785d7-5563-41ca-a59e-97c0b690e3b5
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-73b785d7-5563-41ca-a59e-97c0b690e3b5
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
correlation: qa-7f4b3d3a-28c7-4722-870f-812390c0ef55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f4b3d3a-28c7-4722-870f-812390c0ef55
Content-Type: application/json

--- request body ---
{"handle":"qa-110a9bba2a4b","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f4b3d3a-28c7-4722-870f-812390c0ef55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7f4b3d3a-28c7-4722-870f-812390c0ef55"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5817c703-68eb-4d5f-89a2-0f7fa6292c8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5817c703-68eb-4d5f-89a2-0f7fa6292c8b
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5817c703-68eb-4d5f-89a2-0f7fa6292c8b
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
correlation: qa-724f9384-607d-479a-8f85-eb512f390cb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-724f9384-607d-479a-8f85-eb512f390cb8
Content-Type: application/json

--- request body ---
{"handle":"qa-0821b92d2a4c","password":"****"}

--- response: 401 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-724f9384-607d-479a-8f85-eb512f390cb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-724f9384-607d-479a-8f85-eb512f390cb8"}
```
