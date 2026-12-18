# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-3d43a02d-fea1-4793-81d2-8dcb4bd4453a` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-d7bb8422-cfaf-4102-916e-f376668e78bd` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-7af359f8-b8bf-4c58-ae3e-7c1e39e6764e` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-6785d75b-e1b2-4987-a29f-1ca1091af7ae` |
| 5 | `POST /v1/accounts` | 415 | 10 | `qa-8b97684d-99c0-47e4-9f73-559cbea68eb0` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-2c60cd32-5e77-47cd-894d-8dec424b7de2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-79d204a5-c0ff-4f10-8962-380dda1e9b15` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-37377b6b-7dd6-48e7-bad7-c10a198de214` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-f7b6c3e0-f704-48ae-9600-d1227345d8b9` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-89d782fc-4667-4404-8684-f479dc5131ba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3d43a02d-fea1-4793-81d2-8dcb4bd4453a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d43a02d-fea1-4793-81d2-8dcb4bd4453a
Content-Type: application/json

--- request body ---
{"handle":"qa-4bf685d2acb5","displayName":"QA 4bf685d2acb5","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d43a02d-fea1-4793-81d2-8dcb4bd4453a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 9
Location: /v1/accounts/qa-4bf685d2acb5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f25d41f-9390-41cf-aaa6-f2261b56e57d","handle":"qa-4bf685d2acb5","displayName":"QA 4bf685d2acb5","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.918744586Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d7bb8422-cfaf-4102-916e-f376668e78bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7bb8422-cfaf-4102-916e-f376668e78bd
Content-Type: application/json

--- request body ---
{"handle":"qa-0188b44005fe","displayName":"QA 0188b44005fe","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7bb8422-cfaf-4102-916e-f376668e78bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 9
Location: /v1/accounts/qa-0188b44005fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07a75b95-9274-4fc0-8235-ca832caad6b3","handle":"qa-0188b44005fe","displayName":"QA 0188b44005fe","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.969538322Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7af359f8-b8bf-4c58-ae3e-7c1e39e6764e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7af359f8-b8bf-4c58-ae3e-7c1e39e6764e
Content-Type: application/json

--- request body ---
{"handle":"qa-4bf685d2acb5","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7af359f8-b8bf-4c58-ae3e-7c1e39e6764e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f25d41f-9390-41cf-aaa6-f2261b56e57d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6785d75b-e1b2-4987-a29f-1ca1091af7ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6785d75b-e1b2-4987-a29f-1ca1091af7ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0188b44005fe","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6785d75b-e1b2-4987-a29f-1ca1091af7ae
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
Location: /v1/conversations/cnv_0ff649f3-2996-4c47-b710-746dd91ebc11
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0ff649f3-2996-4c47-b710-746dd91ebc11","subject":"Error contract","status":"open","region":"eu","participants":["qa-4bf685d2acb5","qa-0188b44005fe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.024972024Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-8b97684d-99c0-47e4-9f73-559cbea68eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b97684d-99c0-47e4-9f73-559cbea68eb0
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b97684d-99c0-47e4-9f73-559cbea68eb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 9
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-8b97684d-99c0-47e4-9f73-559cbea68eb0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2c60cd32-5e77-47cd-894d-8dec424b7de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c60cd32-5e77-47cd-894d-8dec424b7de2
Content-Type: application/json

--- request body ---
{"handle":"qa-0188b44005fe","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c60cd32-5e77-47cd-894d-8dec424b7de2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07a75b95-9274-4fc0-8235-ca832caad6b3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79d204a5-c0ff-4f10-8962-380dda1e9b15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79d204a5-c0ff-4f10-8962-380dda1e9b15
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79d204a5-c0ff-4f10-8962-380dda1e9b15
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
correlation: qa-37377b6b-7dd6-48e7-bad7-c10a198de214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37377b6b-7dd6-48e7-bad7-c10a198de214
Content-Type: application/json

--- request body ---
{"handle":"qa-0188b44005fe","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37377b6b-7dd6-48e7-bad7-c10a198de214
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37377b6b-7dd6-48e7-bad7-c10a198de214"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7b6c3e0-f704-48ae-9600-d1227345d8b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7b6c3e0-f704-48ae-9600-d1227345d8b9
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7b6c3e0-f704-48ae-9600-d1227345d8b9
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-89d782fc-4667-4404-8684-f479dc5131ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89d782fc-4667-4404-8684-f479dc5131ba
Content-Type: application/json

--- request body ---
{"handle":"qa-4bf685d2acb5","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89d782fc-4667-4404-8684-f479dc5131ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89d782fc-4667-4404-8684-f479dc5131ba"}
```
