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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-3a86d42f-158d-4ec5-9a4d-fdcf570f83a0` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-a0037d76-8289-49b4-a85a-9a64f1baff86` |
| 3 | `POST /v1/auth/token` | 200 | 63 | `qa-f4898475-609e-4fa5-afbc-e7ee7b900ffc` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-0804186b-ffef-4d33-9317-a18a6b6e7686` |
| 5 | `POST /v1/auth/token` | 503 | 14 | `qa-3dd77c0c-3d86-4de9-aa31-41c38a4c6d61` |
| 6 | `POST /v1/auth/token` | 200 | 88 | `qa-e28b4013-ffa1-4e9f-becc-a9c65a820715` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-37d43e8d-b347-441d-804c-a8f6b27dc903` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-61fb1ef3-92cd-481d-a170-7a91400d6256` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-7085edc5-22ac-4de5-907b-8bd6a0b980d8` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-a9817857-84a2-4748-9a3d-75a733a1285d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3a86d42f-158d-4ec5-9a4d-fdcf570f83a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a86d42f-158d-4ec5-9a4d-fdcf570f83a0
Content-Type: application/json

--- request body ---
{"handle":"qa-769718bebac3","displayName":"QA 769718bebac3","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a86d42f-158d-4ec5-9a4d-fdcf570f83a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-769718bebac3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0603cc80-38ff-4671-922b-2929daea8fc6","handle":"qa-769718bebac3","displayName":"QA 769718bebac3","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.326167996Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a0037d76-8289-49b4-a85a-9a64f1baff86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0037d76-8289-49b4-a85a-9a64f1baff86
Content-Type: application/json

--- request body ---
{"handle":"qa-ef3d753a7665","displayName":"QA ef3d753a7665","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0037d76-8289-49b4-a85a-9a64f1baff86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-ef3d753a7665
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8158c116-f52f-4459-a7fe-bda8e6141c77","handle":"qa-ef3d753a7665","displayName":"QA ef3d753a7665","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.388568116Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f4898475-609e-4fa5-afbc-e7ee7b900ffc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4898475-609e-4fa5-afbc-e7ee7b900ffc
Content-Type: application/json

--- request body ---
{"handle":"qa-769718bebac3","password":"****"}

--- response: 200 in 63 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4898475-609e-4fa5-afbc-e7ee7b900ffc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0603cc80-38ff-4671-922b-2929daea8fc6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0804186b-ffef-4d33-9317-a18a6b6e7686

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0804186b-ffef-4d33-9317-a18a6b6e7686
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ef3d753a7665","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-0804186b-ffef-4d33-9317-a18a6b6e7686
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
Location: /v1/conversations/cnv_06ff2d2f-2d8d-4e85-9c9d-0244add601d4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_06ff2d2f-2d8d-4e85-9c9d-0244add601d4","subject":"Error contract","status":"open","region":"eu","participants":["qa-769718bebac3","qa-ef3d753a7665"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.517002098Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3dd77c0c-3d86-4de9-aa31-41c38a4c6d61

--- request headers ---
Accept: application/json
X-Fault-Key: 092ac7ae-6c7b-49cc-9639-55935e86d3ac
X-Fault: unavailable-once
X-Correlation-Id: qa-3dd77c0c-3d86-4de9-aa31-41c38a4c6d61
Content-Type: application/json

--- request body ---
{"handle":"qa-769718bebac3","password":"****"}

--- response: 503 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3dd77c0c-3d86-4de9-aa31-41c38a4c6d61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-3dd77c0c-3d86-4de9-aa31-41c38a4c6d61"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e28b4013-ffa1-4e9f-becc-a9c65a820715

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e28b4013-ffa1-4e9f-becc-a9c65a820715
Content-Type: application/json

--- request body ---
{"handle":"qa-ef3d753a7665","password":"****"}

--- response: 200 in 88 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-e28b4013-ffa1-4e9f-becc-a9c65a820715
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8158c116-f52f-4459-a7fe-bda8e6141c77"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-37d43e8d-b347-441d-804c-a8f6b27dc903

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37d43e8d-b347-441d-804c-a8f6b27dc903
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-37d43e8d-b347-441d-804c-a8f6b27dc903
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
correlation: qa-61fb1ef3-92cd-481d-a170-7a91400d6256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61fb1ef3-92cd-481d-a170-7a91400d6256
Content-Type: application/json

--- request body ---
{"handle":"qa-ef3d753a7665","password":"****"}

--- response: 401 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61fb1ef3-92cd-481d-a170-7a91400d6256
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-61fb1ef3-92cd-481d-a170-7a91400d6256"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7085edc5-22ac-4de5-907b-8bd6a0b980d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7085edc5-22ac-4de5-907b-8bd6a0b980d8
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7085edc5-22ac-4de5-907b-8bd6a0b980d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-a9817857-84a2-4748-9a3d-75a733a1285d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9817857-84a2-4748-9a3d-75a733a1285d
Content-Type: application/json

--- request body ---
{"handle":"qa-769718bebac3","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9817857-84a2-4748-9a3d-75a733a1285d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a9817857-84a2-4748-9a3d-75a733a1285d"}
```
