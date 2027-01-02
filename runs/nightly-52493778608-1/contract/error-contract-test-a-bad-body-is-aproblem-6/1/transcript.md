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
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-2fe84a3e-0dad-4286-b2ce-51baeedd3496` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-c65d9bcb-92a5-4328-8b84-b95c7d608af9` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-54304a05-1161-457f-b0aa-d4af7d26a7f6` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-e4eede4f-8a83-4c10-a15a-40161a1b8af9` |
| 5 | `PATCH /v1/accounts/me` | 400 | 44 | `qa-6e052c14-e727-450f-a720-eafe5f6aa717` |
| 6 | `POST /v1/auth/token` | 200 | 57 | `qa-728c388a-3f39-4a91-9704-554844cc6ed0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-d3460095-5e00-4228-82f9-ef0670d54467` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-456441f6-f986-4eec-9f0d-f07be781031e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a8253b8b-d9f6-4f47-9af2-1e70c265fd4b` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-a4d45e7b-85da-4c0f-8633-ec232abf3977` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2fe84a3e-0dad-4286-b2ce-51baeedd3496

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe84a3e-0dad-4286-b2ce-51baeedd3496
Content-Type: application/json

--- request body ---
{"handle":"qa-be8db6111f83","displayName":"QA be8db6111f83","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fe84a3e-0dad-4286-b2ce-51baeedd3496
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Location: /v1/accounts/qa-be8db6111f83
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8b6cce29-dd83-45f3-989e-adfaadc93c05","handle":"qa-be8db6111f83","displayName":"QA be8db6111f83","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.210800182Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c65d9bcb-92a5-4328-8b84-b95c7d608af9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c65d9bcb-92a5-4328-8b84-b95c7d608af9
Content-Type: application/json

--- request body ---
{"handle":"qa-7864e891fab3","displayName":"QA 7864e891fab3","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c65d9bcb-92a5-4328-8b84-b95c7d608af9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Location: /v1/accounts/qa-7864e891fab3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4184f91b-b63f-449f-a034-6112490e45f4","handle":"qa-7864e891fab3","displayName":"QA 7864e891fab3","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.305426307Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-54304a05-1161-457f-b0aa-d4af7d26a7f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54304a05-1161-457f-b0aa-d4af7d26a7f6
Content-Type: application/json

--- request body ---
{"handle":"qa-be8db6111f83","password":"****"}

--- response: 200 in 65 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-54304a05-1161-457f-b0aa-d4af7d26a7f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8b6cce29-dd83-45f3-989e-adfaadc93c05"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e4eede4f-8a83-4c10-a15a-40161a1b8af9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4eede4f-8a83-4c10-a15a-40161a1b8af9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7864e891fab3","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4eede4f-8a83-4c10-a15a-40161a1b8af9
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
Location: /v1/conversations/cnv_580ade43-1610-45fc-9eab-9852bc6a2fa3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_580ade43-1610-45fc-9eab-9852bc6a2fa3","subject":"Error contract","status":"open","region":"eu","participants":["qa-be8db6111f83","qa-7864e891fab3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.440040440Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-6e052c14-e727-450f-a720-eafe5f6aa717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e052c14-e727-450f-a720-eafe5f6aa717
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 44 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e052c14-e727-450f-a720-eafe5f6aa717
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-6e052c14-e727-450f-a720-eafe5f6aa717"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-728c388a-3f39-4a91-9704-554844cc6ed0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-728c388a-3f39-4a91-9704-554844cc6ed0
Content-Type: application/json

--- request body ---
{"handle":"qa-7864e891fab3","password":"****"}

--- response: 200 in 57 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-728c388a-3f39-4a91-9704-554844cc6ed0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4184f91b-b63f-449f-a034-6112490e45f4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3460095-5e00-4228-82f9-ef0670d54467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3460095-5e00-4228-82f9-ef0670d54467
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3460095-5e00-4228-82f9-ef0670d54467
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
correlation: qa-456441f6-f986-4eec-9f0d-f07be781031e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-456441f6-f986-4eec-9f0d-f07be781031e
Content-Type: application/json

--- request body ---
{"handle":"qa-7864e891fab3","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-456441f6-f986-4eec-9f0d-f07be781031e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-456441f6-f986-4eec-9f0d-f07be781031e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a8253b8b-d9f6-4f47-9af2-1e70c265fd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8253b8b-d9f6-4f47-9af2-1e70c265fd4b
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a8253b8b-d9f6-4f47-9af2-1e70c265fd4b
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
correlation: qa-a4d45e7b-85da-4c0f-8633-ec232abf3977

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4d45e7b-85da-4c0f-8633-ec232abf3977
Content-Type: application/json

--- request body ---
{"handle":"qa-be8db6111f83","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4d45e7b-85da-4c0f-8633-ec232abf3977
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4d45e7b-85da-4c0f-8633-ec232abf3977"}
```
