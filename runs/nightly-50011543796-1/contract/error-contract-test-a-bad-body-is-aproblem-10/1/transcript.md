# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-47cd38ff-09a4-4b25-8dd9-b566e6c51de2` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-53cb7fea-da65-49bb-899f-02b7792c0f3f` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-cdde5efd-07e6-4815-88ee-80cd71766e58` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-960de5ac-5fe4-448a-8575-cd17973e1f02` |
| 5 | `POST /v1/conversations` | 415 | 38 | `qa-bc404809-cfd5-4d54-9887-7325d6d5fabe` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-3081b95c-0bf1-4062-a8c3-87251c2f5beb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-4ee02a53-bebb-46c5-a102-dfbedd8338c5` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-a53a1686-92ba-47e7-80d9-7749253e341a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-6e5ab4ad-9500-4413-b44e-cb70ef5bde1c` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-f252d689-539d-4bf9-96ac-56a67c3ef093` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-47cd38ff-09a4-4b25-8dd9-b566e6c51de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47cd38ff-09a4-4b25-8dd9-b566e6c51de2
Content-Type: application/json

--- request body ---
{"handle":"qa-f823662104e8","displayName":"QA f823662104e8","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-47cd38ff-09a4-4b25-8dd9-b566e6c51de2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Location: /v1/accounts/qa-f823662104e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29981fcc-20e7-47db-a175-fd67c2c25d7e","handle":"qa-f823662104e8","displayName":"QA f823662104e8","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.400054799Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-53cb7fea-da65-49bb-899f-02b7792c0f3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53cb7fea-da65-49bb-899f-02b7792c0f3f
Content-Type: application/json

--- request body ---
{"handle":"qa-43609fb1e269","displayName":"QA 43609fb1e269","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-53cb7fea-da65-49bb-899f-02b7792c0f3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Location: /v1/accounts/qa-43609fb1e269
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2ab4484-8c56-465b-9324-6f06a8ddf3fe","handle":"qa-43609fb1e269","displayName":"QA 43609fb1e269","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.456577794Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cdde5efd-07e6-4815-88ee-80cd71766e58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdde5efd-07e6-4815-88ee-80cd71766e58
Content-Type: application/json

--- request body ---
{"handle":"qa-f823662104e8","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdde5efd-07e6-4815-88ee-80cd71766e58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29981fcc-20e7-47db-a175-fd67c2c25d7e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-960de5ac-5fe4-448a-8575-cd17973e1f02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-960de5ac-5fe4-448a-8575-cd17973e1f02
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-43609fb1e269","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-960de5ac-5fe4-448a-8575-cd17973e1f02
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
Location: /v1/conversations/cnv_0cc0e29f-e041-4b08-b47f-6f80b66ccf87
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0cc0e29f-e041-4b08-b47f-6f80b66ccf87","subject":"Error contract","status":"open","region":"eu","participants":["qa-f823662104e8","qa-43609fb1e269"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.556427826Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-bc404809-cfd5-4d54-9887-7325d6d5fabe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc404809-cfd5-4d54-9887-7325d6d5fabe
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc404809-cfd5-4d54-9887-7325d6d5fabe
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-bc404809-cfd5-4d54-9887-7325d6d5fabe"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3081b95c-0bf1-4062-a8c3-87251c2f5beb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3081b95c-0bf1-4062-a8c3-87251c2f5beb
Content-Type: application/json

--- request body ---
{"handle":"qa-43609fb1e269","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3081b95c-0bf1-4062-a8c3-87251c2f5beb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2ab4484-8c56-465b-9324-6f06a8ddf3fe"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4ee02a53-bebb-46c5-a102-dfbedd8338c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ee02a53-bebb-46c5-a102-dfbedd8338c5
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4ee02a53-bebb-46c5-a102-dfbedd8338c5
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
correlation: qa-a53a1686-92ba-47e7-80d9-7749253e341a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a53a1686-92ba-47e7-80d9-7749253e341a
Content-Type: application/json

--- request body ---
{"handle":"qa-43609fb1e269","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a53a1686-92ba-47e7-80d9-7749253e341a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a53a1686-92ba-47e7-80d9-7749253e341a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e5ab4ad-9500-4413-b44e-cb70ef5bde1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e5ab4ad-9500-4413-b44e-cb70ef5bde1c
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e5ab4ad-9500-4413-b44e-cb70ef5bde1c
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
correlation: qa-f252d689-539d-4bf9-96ac-56a67c3ef093

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f252d689-539d-4bf9-96ac-56a67c3ef093
Content-Type: application/json

--- request body ---
{"handle":"qa-f823662104e8","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f252d689-539d-4bf9-96ac-56a67c3ef093
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f252d689-539d-4bf9-96ac-56a67c3ef093"}
```
