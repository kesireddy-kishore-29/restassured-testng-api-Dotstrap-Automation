# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-c62a714a-a126-4a74-a64d-022ac63dfaed` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-4558f7ee-9b9c-4f50-be66-2ab87172eebe` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-eef7ba4d-d415-440c-a63c-05faa4c3d66e` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-4895b7bc-0115-415e-a6bb-b56107efc655` |
| 5 | `POST /v1/credits/purchases` | 415 | 9 | `qa-8899ddc0-b35c-4226-8ba0-8a3ed43fad39` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-95cdc721-f197-4aa4-b297-d3a37676325b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-714ebbc1-5f1d-4a58-95b8-b072a09a5ba0` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-597e1e13-a7ba-4e97-b6f3-9af15bd01618` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-0ba006a8-7d20-481a-a18c-4e059bcb8a3a` |
| 10 | `POST /v1/auth/token` | 401 | 2 | `qa-05488051-82e2-4ae0-b48f-9b9509a82f6d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c62a714a-a126-4a74-a64d-022ac63dfaed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c62a714a-a126-4a74-a64d-022ac63dfaed
Content-Type: application/json

--- request body ---
{"handle":"qa-86c1f7872fa6","displayName":"QA 86c1f7872fa6","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c62a714a-a126-4a74-a64d-022ac63dfaed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 8
Location: /v1/accounts/qa-86c1f7872fa6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e9f76c27-22d7-43ac-9bcd-5d9d9e72599a","handle":"qa-86c1f7872fa6","displayName":"QA 86c1f7872fa6","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.611623702Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4558f7ee-9b9c-4f50-be66-2ab87172eebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4558f7ee-9b9c-4f50-be66-2ab87172eebe
Content-Type: application/json

--- request body ---
{"handle":"qa-6df84be6e51a","displayName":"QA 6df84be6e51a","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4558f7ee-9b9c-4f50-be66-2ab87172eebe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 8
Location: /v1/accounts/qa-6df84be6e51a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_09ac2c9e-c987-494c-b558-6a8b9d0a24fd","handle":"qa-6df84be6e51a","displayName":"QA 6df84be6e51a","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.642464094Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eef7ba4d-d415-440c-a63c-05faa4c3d66e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eef7ba4d-d415-440c-a63c-05faa4c3d66e
Content-Type: application/json

--- request body ---
{"handle":"qa-86c1f7872fa6","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-eef7ba4d-d415-440c-a63c-05faa4c3d66e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e9f76c27-22d7-43ac-9bcd-5d9d9e72599a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4895b7bc-0115-415e-a6bb-b56107efc655

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4895b7bc-0115-415e-a6bb-b56107efc655
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6df84be6e51a","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4895b7bc-0115-415e-a6bb-b56107efc655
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
Location: /v1/conversations/cnv_191a385b-5e85-4ef1-ba2f-125a13f2ee91
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_191a385b-5e85-4ef1-ba2f-125a13f2ee91","subject":"Error contract","status":"open","region":"eu","participants":["qa-86c1f7872fa6","qa-6df84be6e51a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.705543670Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8899ddc0-b35c-4226-8ba0-8a3ed43fad39

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a6213afe6f33402794c0cc5ac37cb9f3
X-Correlation-Id: qa-8899ddc0-b35c-4226-8ba0-8a3ed43fad39
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8899ddc0-b35c-4226-8ba0-8a3ed43fad39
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-8899ddc0-b35c-4226-8ba0-8a3ed43fad39"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-95cdc721-f197-4aa4-b297-d3a37676325b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95cdc721-f197-4aa4-b297-d3a37676325b
Content-Type: application/json

--- request body ---
{"handle":"qa-6df84be6e51a","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-95cdc721-f197-4aa4-b297-d3a37676325b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_09ac2c9e-c987-494c-b558-6a8b9d0a24fd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-714ebbc1-5f1d-4a58-95b8-b072a09a5ba0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-714ebbc1-5f1d-4a58-95b8-b072a09a5ba0
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-714ebbc1-5f1d-4a58-95b8-b072a09a5ba0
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
correlation: qa-597e1e13-a7ba-4e97-b6f3-9af15bd01618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-597e1e13-a7ba-4e97-b6f3-9af15bd01618
Content-Type: application/json

--- request body ---
{"handle":"qa-6df84be6e51a","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-597e1e13-a7ba-4e97-b6f3-9af15bd01618
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-597e1e13-a7ba-4e97-b6f3-9af15bd01618"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ba006a8-7d20-481a-a18c-4e059bcb8a3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ba006a8-7d20-481a-a18c-4e059bcb8a3a
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ba006a8-7d20-481a-a18c-4e059bcb8a3a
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
correlation: qa-05488051-82e2-4ae0-b48f-9b9509a82f6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05488051-82e2-4ae0-b48f-9b9509a82f6d
Content-Type: application/json

--- request body ---
{"handle":"qa-86c1f7872fa6","password":"****"}

--- response: 401 in 2 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05488051-82e2-4ae0-b48f-9b9509a82f6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05488051-82e2-4ae0-b48f-9b9509a82f6d"}
```
