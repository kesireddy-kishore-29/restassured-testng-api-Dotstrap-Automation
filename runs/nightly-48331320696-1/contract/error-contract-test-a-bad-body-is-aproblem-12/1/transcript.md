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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-6892c576-b9ae-4a71-bc56-1a1a9398fc5d` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-ae320000-bead-452d-9616-48f2448b2b41` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-830d4aa7-631a-4dd2-8e3a-fc64aafbcfae` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-7a810a29-8481-43fd-aaa2-993518cdb904` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 22 | `qa-0ac82f43-16f2-47e5-b6ec-32568436566b` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-42f9d18a-4e7d-4d2e-8471-952ccb7fc84f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-f2fa21a6-f954-4c01-abad-0c9b91dfb1f4` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-b584dd38-156a-41e1-a458-ed9865bda3cb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-06705f50-dfb4-44a7-a9b1-c6cc5c6b65fa` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-81bc55c9-5cc6-4f4d-8a61-d91868480da5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6892c576-b9ae-4a71-bc56-1a1a9398fc5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6892c576-b9ae-4a71-bc56-1a1a9398fc5d
Content-Type: application/json

--- request body ---
{"handle":"qa-9d856e408781","displayName":"QA 9d856e408781","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6892c576-b9ae-4a71-bc56-1a1a9398fc5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Location: /v1/accounts/qa-9d856e408781
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a6cf37d-b364-444a-a2c8-7ef92ec53714","handle":"qa-9d856e408781","displayName":"QA 9d856e408781","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.092626776Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ae320000-bead-452d-9616-48f2448b2b41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae320000-bead-452d-9616-48f2448b2b41
Content-Type: application/json

--- request body ---
{"handle":"qa-5e61012da8e9","displayName":"QA 5e61012da8e9","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae320000-bead-452d-9616-48f2448b2b41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Location: /v1/accounts/qa-5e61012da8e9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_638b155e-eb7c-4ea2-ae18-8a6687b2a08a","handle":"qa-5e61012da8e9","displayName":"QA 5e61012da8e9","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.159647281Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-830d4aa7-631a-4dd2-8e3a-fc64aafbcfae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-830d4aa7-631a-4dd2-8e3a-fc64aafbcfae
Content-Type: application/json

--- request body ---
{"handle":"qa-9d856e408781","password":"****"}

--- response: 200 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-830d4aa7-631a-4dd2-8e3a-fc64aafbcfae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a6cf37d-b364-444a-a2c8-7ef92ec53714"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7a810a29-8481-43fd-aaa2-993518cdb904

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a810a29-8481-43fd-aaa2-993518cdb904
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5e61012da8e9","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a810a29-8481-43fd-aaa2-993518cdb904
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
Location: /v1/conversations/cnv_f9fb638f-7872-4273-8336-dd326c7bd60b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f9fb638f-7872-4273-8336-dd326c7bd60b","subject":"Error contract","status":"open","region":"eu","participants":["qa-9d856e408781","qa-5e61012da8e9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.213487985Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f9fb638f-7872-4273-8336-dd326c7bd60b/messages
correlation: qa-0ac82f43-16f2-47e5-b6ec-32568436566b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ac82f43-16f2-47e5-b6ec-32568436566b
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ac82f43-16f2-47e5-b6ec-32568436566b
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_f9fb638f-7872-4273-8336-dd326c7bd60b/messages","correlationId":"qa-0ac82f43-16f2-47e5-b6ec-32568436566b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-42f9d18a-4e7d-4d2e-8471-952ccb7fc84f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42f9d18a-4e7d-4d2e-8471-952ccb7fc84f
Content-Type: application/json

--- request body ---
{"handle":"qa-5e61012da8e9","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-42f9d18a-4e7d-4d2e-8471-952ccb7fc84f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_638b155e-eb7c-4ea2-ae18-8a6687b2a08a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2fa21a6-f954-4c01-abad-0c9b91dfb1f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2fa21a6-f954-4c01-abad-0c9b91dfb1f4
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2fa21a6-f954-4c01-abad-0c9b91dfb1f4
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
correlation: qa-b584dd38-156a-41e1-a458-ed9865bda3cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b584dd38-156a-41e1-a458-ed9865bda3cb
Content-Type: application/json

--- request body ---
{"handle":"qa-5e61012da8e9","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b584dd38-156a-41e1-a458-ed9865bda3cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b584dd38-156a-41e1-a458-ed9865bda3cb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-06705f50-dfb4-44a7-a9b1-c6cc5c6b65fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06705f50-dfb4-44a7-a9b1-c6cc5c6b65fa
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-06705f50-dfb4-44a7-a9b1-c6cc5c6b65fa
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
correlation: qa-81bc55c9-5cc6-4f4d-8a61-d91868480da5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81bc55c9-5cc6-4f4d-8a61-d91868480da5
Content-Type: application/json

--- request body ---
{"handle":"qa-9d856e408781","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81bc55c9-5cc6-4f4d-8a61-d91868480da5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81bc55c9-5cc6-4f4d-8a61-d91868480da5"}
```
