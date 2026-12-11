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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-89edf872-981e-41f2-acec-258b5ca0fd21` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-fdc6ade1-18cd-4bb0-9c4d-e565294eb64b` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-5bad5eeb-ea9f-46a4-96fd-985e1aa1cac8` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-b497764d-a32a-472a-825e-bfaa4cae26d6` |
| 5 | `POST /v1/credits/purchases` | 415 | 20 | `qa-f4223cd2-6edd-4a3b-89ce-20854e73ae1b` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-5409cd55-42cd-4572-9af5-003cc740fefd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7098cf39-0fc0-4e93-9506-0746d89da251` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-a53d4866-a418-48c0-a710-946c20e7483c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b2a22fdf-b12b-4f5b-b71f-5a764d523233` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-b45bf2bf-fcaa-4e3c-a235-3d2662642fbb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-89edf872-981e-41f2-acec-258b5ca0fd21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89edf872-981e-41f2-acec-258b5ca0fd21
Content-Type: application/json

--- request body ---
{"handle":"qa-8f254ffd8925","displayName":"QA 8f254ffd8925","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-89edf872-981e-41f2-acec-258b5ca0fd21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Location: /v1/accounts/qa-8f254ffd8925
X-Served-Region: eu
Content-Length: 181

{"id":"acc_86198ad4-2c33-4fc6-a94e-669fb8061f85","handle":"qa-8f254ffd8925","displayName":"QA 8f254ffd8925","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.799411744Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fdc6ade1-18cd-4bb0-9c4d-e565294eb64b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdc6ade1-18cd-4bb0-9c4d-e565294eb64b
Content-Type: application/json

--- request body ---
{"handle":"qa-2c26bbfe0061","displayName":"QA 2c26bbfe0061","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdc6ade1-18cd-4bb0-9c4d-e565294eb64b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Location: /v1/accounts/qa-2c26bbfe0061
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1efe06d6-b4ef-4add-bd6c-eab116ed0afa","handle":"qa-2c26bbfe0061","displayName":"QA 2c26bbfe0061","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.845024699Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5bad5eeb-ea9f-46a4-96fd-985e1aa1cac8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bad5eeb-ea9f-46a4-96fd-985e1aa1cac8
Content-Type: application/json

--- request body ---
{"handle":"qa-8f254ffd8925","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bad5eeb-ea9f-46a4-96fd-985e1aa1cac8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_86198ad4-2c33-4fc6-a94e-669fb8061f85"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b497764d-a32a-472a-825e-bfaa4cae26d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b497764d-a32a-472a-825e-bfaa4cae26d6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2c26bbfe0061","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b497764d-a32a-472a-825e-bfaa4cae26d6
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
Location: /v1/conversations/cnv_c4df9606-a51c-4827-84c8-2af6d87819dc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c4df9606-a51c-4827-84c8-2af6d87819dc","subject":"Error contract","status":"open","region":"eu","participants":["qa-8f254ffd8925","qa-2c26bbfe0061"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.930382705Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f4223cd2-6edd-4a3b-89ce-20854e73ae1b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b893afbc9b2f42a8bb4ca8af672e1bcc
X-Correlation-Id: qa-f4223cd2-6edd-4a3b-89ce-20854e73ae1b
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4223cd2-6edd-4a3b-89ce-20854e73ae1b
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-f4223cd2-6edd-4a3b-89ce-20854e73ae1b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5409cd55-42cd-4572-9af5-003cc740fefd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5409cd55-42cd-4572-9af5-003cc740fefd
Content-Type: application/json

--- request body ---
{"handle":"qa-2c26bbfe0061","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5409cd55-42cd-4572-9af5-003cc740fefd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1efe06d6-b4ef-4add-bd6c-eab116ed0afa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7098cf39-0fc0-4e93-9506-0746d89da251

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7098cf39-0fc0-4e93-9506-0746d89da251
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7098cf39-0fc0-4e93-9506-0746d89da251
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
correlation: qa-a53d4866-a418-48c0-a710-946c20e7483c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a53d4866-a418-48c0-a710-946c20e7483c
Content-Type: application/json

--- request body ---
{"handle":"qa-2c26bbfe0061","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a53d4866-a418-48c0-a710-946c20e7483c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a53d4866-a418-48c0-a710-946c20e7483c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b2a22fdf-b12b-4f5b-b71f-5a764d523233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a22fdf-b12b-4f5b-b71f-5a764d523233
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b2a22fdf-b12b-4f5b-b71f-5a764d523233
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
correlation: qa-b45bf2bf-fcaa-4e3c-a235-3d2662642fbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b45bf2bf-fcaa-4e3c-a235-3d2662642fbb
Content-Type: application/json

--- request body ---
{"handle":"qa-8f254ffd8925","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b45bf2bf-fcaa-4e3c-a235-3d2662642fbb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b45bf2bf-fcaa-4e3c-a235-3d2662642fbb"}
```
