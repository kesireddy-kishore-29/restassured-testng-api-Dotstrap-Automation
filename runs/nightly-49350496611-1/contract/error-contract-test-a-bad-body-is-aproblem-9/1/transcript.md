# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-b1c955d6-4c7c-4c8e-a19f-e9a82406f312` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-cf02f13a-5824-4396-bfd2-5d9e94e63607` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-fcbb091a-2cc3-4749-b6f8-b210264989f4` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-f157fd00-795c-4276-b583-26b9f5f180d0` |
| 5 | `POST /v1/conversations` | 400 | 10 | `qa-1d7bf26a-5fc6-48d9-b703-6084cd992e6f` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-68253948-880f-4877-a485-c9749bd5c677` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-518ab46c-4bee-4410-9341-88e5f3156bec` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-691e7c43-17d8-4742-9d56-eee9e40c0175` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5f885a65-c6c1-46f7-95d7-c01c75a81666` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-a8dab3a6-cd39-43c4-b931-b74b8ba38484` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b1c955d6-4c7c-4c8e-a19f-e9a82406f312

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1c955d6-4c7c-4c8e-a19f-e9a82406f312
Content-Type: application/json

--- request body ---
{"handle":"qa-c04263390c75","displayName":"QA c04263390c75","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1c955d6-4c7c-4c8e-a19f-e9a82406f312
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-c04263390c75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_264666b0-cb0a-4cc6-933d-106873977538","handle":"qa-c04263390c75","displayName":"QA c04263390c75","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.333507857Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cf02f13a-5824-4396-bfd2-5d9e94e63607

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf02f13a-5824-4396-bfd2-5d9e94e63607
Content-Type: application/json

--- request body ---
{"handle":"qa-6046d40e3493","displayName":"QA 6046d40e3493","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf02f13a-5824-4396-bfd2-5d9e94e63607
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Location: /v1/accounts/qa-6046d40e3493
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6764ccb-3453-45a5-af56-dfb8970234e0","handle":"qa-6046d40e3493","displayName":"QA 6046d40e3493","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.356639463Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fcbb091a-2cc3-4749-b6f8-b210264989f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcbb091a-2cc3-4749-b6f8-b210264989f4
Content-Type: application/json

--- request body ---
{"handle":"qa-c04263390c75","password":"****"}

--- response: 200 in 46 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcbb091a-2cc3-4749-b6f8-b210264989f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_264666b0-cb0a-4cc6-933d-106873977538"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f157fd00-795c-4276-b583-26b9f5f180d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f157fd00-795c-4276-b583-26b9f5f180d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6046d40e3493","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f157fd00-795c-4276-b583-26b9f5f180d0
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
Location: /v1/conversations/cnv_dbc9d246-48ff-4242-97ed-9c8a32707356
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dbc9d246-48ff-4242-97ed-9c8a32707356","subject":"Error contract","status":"open","region":"eu","participants":["qa-c04263390c75","qa-6046d40e3493"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.428111990Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1d7bf26a-5fc6-48d9-b703-6084cd992e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d7bf26a-5fc6-48d9-b703-6084cd992e6f
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d7bf26a-5fc6-48d9-b703-6084cd992e6f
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-1d7bf26a-5fc6-48d9-b703-6084cd992e6f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-68253948-880f-4877-a485-c9749bd5c677

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68253948-880f-4877-a485-c9749bd5c677
Content-Type: application/json

--- request body ---
{"handle":"qa-6046d40e3493","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-68253948-880f-4877-a485-c9749bd5c677
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6764ccb-3453-45a5-af56-dfb8970234e0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-518ab46c-4bee-4410-9341-88e5f3156bec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-518ab46c-4bee-4410-9341-88e5f3156bec
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-518ab46c-4bee-4410-9341-88e5f3156bec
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
correlation: qa-691e7c43-17d8-4742-9d56-eee9e40c0175

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-691e7c43-17d8-4742-9d56-eee9e40c0175
Content-Type: application/json

--- request body ---
{"handle":"qa-6046d40e3493","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-691e7c43-17d8-4742-9d56-eee9e40c0175
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-691e7c43-17d8-4742-9d56-eee9e40c0175"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f885a65-c6c1-46f7-95d7-c01c75a81666

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f885a65-c6c1-46f7-95d7-c01c75a81666
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f885a65-c6c1-46f7-95d7-c01c75a81666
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
correlation: qa-a8dab3a6-cd39-43c4-b931-b74b8ba38484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8dab3a6-cd39-43c4-b931-b74b8ba38484
Content-Type: application/json

--- request body ---
{"handle":"qa-c04263390c75","password":"****"}

--- response: 401 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8dab3a6-cd39-43c4-b931-b74b8ba38484
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8dab3a6-cd39-43c4-b931-b74b8ba38484"}
```
