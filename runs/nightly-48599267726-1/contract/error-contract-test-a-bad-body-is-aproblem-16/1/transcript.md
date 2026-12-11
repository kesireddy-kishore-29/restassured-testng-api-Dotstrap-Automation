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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-08c58cfe-a902-46fa-97b5-098eb774a3de` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-39261d44-e59d-46e9-8391-989f2825fc31` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-7e754c5d-e893-45c9-956d-01730fee0808` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-1de863bd-fd74-47e0-a517-5d4e0cc48290` |
| 5 | `POST /v1/credits/purchases` | 415 | 9 | `qa-d92b2936-cbfd-40b9-bf72-53657a900420` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-ba5841b4-f9d8-4157-84a3-495eee783a8d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-088feb8d-1a1d-43e2-a62f-d1649b57b37a` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-fff33eca-2d0b-45fe-a45a-7c0a326c5887` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-62f211e9-bec7-4675-b186-f52d4a665046` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-58729c10-5f90-4e75-a6f4-50f81c823ae5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-08c58cfe-a902-46fa-97b5-098eb774a3de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08c58cfe-a902-46fa-97b5-098eb774a3de
Content-Type: application/json

--- request body ---
{"handle":"qa-7817527d5221","displayName":"QA 7817527d5221","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-08c58cfe-a902-46fa-97b5-098eb774a3de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Location: /v1/accounts/qa-7817527d5221
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3267a87a-7d54-4118-b943-ff9589fb2198","handle":"qa-7817527d5221","displayName":"QA 7817527d5221","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.009009231Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-39261d44-e59d-46e9-8391-989f2825fc31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39261d44-e59d-46e9-8391-989f2825fc31
Content-Type: application/json

--- request body ---
{"handle":"qa-c800803034b2","displayName":"QA c800803034b2","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-39261d44-e59d-46e9-8391-989f2825fc31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Location: /v1/accounts/qa-c800803034b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8d4e5db2-b56e-4f30-9115-8acdbfa2647c","handle":"qa-c800803034b2","displayName":"QA c800803034b2","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.036814551Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7e754c5d-e893-45c9-956d-01730fee0808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e754c5d-e893-45c9-956d-01730fee0808
Content-Type: application/json

--- request body ---
{"handle":"qa-7817527d5221","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e754c5d-e893-45c9-956d-01730fee0808
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3267a87a-7d54-4118-b943-ff9589fb2198"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1de863bd-fd74-47e0-a517-5d4e0cc48290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1de863bd-fd74-47e0-a517-5d4e0cc48290
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c800803034b2","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1de863bd-fd74-47e0-a517-5d4e0cc48290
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
Location: /v1/conversations/cnv_c59c9060-0b90-4a59-96d4-d8ca38aaa397
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c59c9060-0b90-4a59-96d4-d8ca38aaa397","subject":"Error contract","status":"open","region":"eu","participants":["qa-7817527d5221","qa-c800803034b2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:23.108403347Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d92b2936-cbfd-40b9-bf72-53657a900420

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3f52df61b947480bb54d8a4e1441e627
X-Correlation-Id: qa-d92b2936-cbfd-40b9-bf72-53657a900420
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d92b2936-cbfd-40b9-bf72-53657a900420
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-d92b2936-cbfd-40b9-bf72-53657a900420"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ba5841b4-f9d8-4157-84a3-495eee783a8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba5841b4-f9d8-4157-84a3-495eee783a8d
Content-Type: application/json

--- request body ---
{"handle":"qa-c800803034b2","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba5841b4-f9d8-4157-84a3-495eee783a8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8d4e5db2-b56e-4f30-9115-8acdbfa2647c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-088feb8d-1a1d-43e2-a62f-d1649b57b37a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-088feb8d-1a1d-43e2-a62f-d1649b57b37a
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-088feb8d-1a1d-43e2-a62f-d1649b57b37a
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
correlation: qa-fff33eca-2d0b-45fe-a45a-7c0a326c5887

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fff33eca-2d0b-45fe-a45a-7c0a326c5887
Content-Type: application/json

--- request body ---
{"handle":"qa-c800803034b2","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fff33eca-2d0b-45fe-a45a-7c0a326c5887
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fff33eca-2d0b-45fe-a45a-7c0a326c5887"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-62f211e9-bec7-4675-b186-f52d4a665046

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62f211e9-bec7-4675-b186-f52d4a665046
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-62f211e9-bec7-4675-b186-f52d4a665046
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
correlation: qa-58729c10-5f90-4e75-a6f4-50f81c823ae5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58729c10-5f90-4e75-a6f4-50f81c823ae5
Content-Type: application/json

--- request body ---
{"handle":"qa-7817527d5221","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58729c10-5f90-4e75-a6f4-50f81c823ae5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58729c10-5f90-4e75-a6f4-50f81c823ae5"}
```
