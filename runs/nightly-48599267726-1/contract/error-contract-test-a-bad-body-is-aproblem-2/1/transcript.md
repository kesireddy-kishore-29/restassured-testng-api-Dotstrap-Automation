# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 69 | `qa-dadbf00c-5431-403d-97a3-bbd9fcf3353f` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-4013fe45-c2fd-4532-8c7e-bc1dc4fc57a8` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-2ab1fadc-aa19-49ff-871c-5b8ceffdc9c5` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-8035b009-6de7-4d6d-8173-03e3840a5b43` |
| 5 | `POST /v1/auth/token` | 422 | 72 | `qa-3505a767-c042-49ad-b02d-62ce0411b8a2` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-1deaafcd-de69-46be-adb1-99d467fecd16` |
| 7 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-08bd66b0-184f-4bfd-b8c2-8e3781578bd8` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-e4796d87-1c7b-438c-a22f-6ac556503f08` |
| 9 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-6f8fc263-7fbb-459c-bfcc-90edb9e4979f` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-9f3fa189-fb0b-4ab3-9832-646f6dffd94e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dadbf00c-5431-403d-97a3-bbd9fcf3353f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dadbf00c-5431-403d-97a3-bbd9fcf3353f
Content-Type: application/json

--- request body ---
{"handle":"qa-c130c226d2bd","displayName":"QA c130c226d2bd","password":"****","region":"eu"}

--- response: 201 in 69 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-dadbf00c-5431-403d-97a3-bbd9fcf3353f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-c130c226d2bd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73d195d8-760b-46b2-ba05-ee8bb0c17de6","handle":"qa-c130c226d2bd","displayName":"QA c130c226d2bd","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.711754860Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4013fe45-c2fd-4532-8c7e-bc1dc4fc57a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4013fe45-c2fd-4532-8c7e-bc1dc4fc57a8
Content-Type: application/json

--- request body ---
{"handle":"qa-2b89e26b41c3","displayName":"QA 2b89e26b41c3","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4013fe45-c2fd-4532-8c7e-bc1dc4fc57a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Location: /v1/accounts/qa-2b89e26b41c3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4f3b7c67-f484-415a-930c-330f03000435","handle":"qa-2b89e26b41c3","displayName":"QA 2b89e26b41c3","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.798577953Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2ab1fadc-aa19-49ff-871c-5b8ceffdc9c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ab1fadc-aa19-49ff-871c-5b8ceffdc9c5
Content-Type: application/json

--- request body ---
{"handle":"qa-c130c226d2bd","password":"****"}

--- response: 200 in 53 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ab1fadc-aa19-49ff-871c-5b8ceffdc9c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73d195d8-760b-46b2-ba05-ee8bb0c17de6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8035b009-6de7-4d6d-8173-03e3840a5b43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8035b009-6de7-4d6d-8173-03e3840a5b43
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2b89e26b41c3","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8035b009-6de7-4d6d-8173-03e3840a5b43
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
Location: /v1/conversations/cnv_34ec7127-2f83-44f7-a714-83fa35eac637
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_34ec7127-2f83-44f7-a714-83fa35eac637","subject":"Error contract","status":"open","region":"eu","participants":["qa-c130c226d2bd","qa-2b89e26b41c3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.920148475Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3505a767-c042-49ad-b02d-62ce0411b8a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3505a767-c042-49ad-b02d-62ce0411b8a2
Content-Type: application/json

--- request body ---
{"handle":"qa-c130c226d2bd","password":"****","ttlSeconds":0}

--- response: 422 in 72 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3505a767-c042-49ad-b02d-62ce0411b8a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-3505a767-c042-49ad-b02d-62ce0411b8a2","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1deaafcd-de69-46be-adb1-99d467fecd16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1deaafcd-de69-46be-adb1-99d467fecd16
Content-Type: application/json

--- request body ---
{"handle":"qa-2b89e26b41c3","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1deaafcd-de69-46be-adb1-99d467fecd16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4f3b7c67-f484-415a-930c-330f03000435"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08bd66b0-184f-4bfd-b8c2-8e3781578bd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08bd66b0-184f-4bfd-b8c2-8e3781578bd8
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08bd66b0-184f-4bfd-b8c2-8e3781578bd8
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
correlation: qa-e4796d87-1c7b-438c-a22f-6ac556503f08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4796d87-1c7b-438c-a22f-6ac556503f08
Content-Type: application/json

--- request body ---
{"handle":"qa-2b89e26b41c3","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4796d87-1c7b-438c-a22f-6ac556503f08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4796d87-1c7b-438c-a22f-6ac556503f08"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6f8fc263-7fbb-459c-bfcc-90edb9e4979f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f8fc263-7fbb-459c-bfcc-90edb9e4979f
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6f8fc263-7fbb-459c-bfcc-90edb9e4979f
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
correlation: qa-9f3fa189-fb0b-4ab3-9832-646f6dffd94e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f3fa189-fb0b-4ab3-9832-646f6dffd94e
Content-Type: application/json

--- request body ---
{"handle":"qa-c130c226d2bd","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f3fa189-fb0b-4ab3-9832-646f6dffd94e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f3fa189-fb0b-4ab3-9832-646f6dffd94e"}
```
