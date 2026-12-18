# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-56ee0346-7c11-40f0-bded-dab681cef8a3` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-df7d0cba-6332-4699-97a2-1b158d5d9156` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-2d977b38-0aa6-4739-b66e-2bd559c0a89d` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-9844a428-6bb2-46a7-ad0a-b65624f01001` |
| 5 | `PATCH /v1/accounts/me` | 422 | 16 | `qa-7adaf0f7-9730-43e0-b8bb-342cff9b8321` |
| 6 | `POST /v1/auth/token` | 200 | 9 | `qa-eb2c2da3-ac86-48bd-8bd3-a418b6456ab8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f3492497-f950-477b-8ccf-bcb7871722a1` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-c76b1fab-3891-4dc0-bf90-6438cb207c13` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-dee473c4-5468-4801-aada-edf45cba5e5e` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-b0f69861-d264-4815-a203-acaffd9fe36d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-56ee0346-7c11-40f0-bded-dab681cef8a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ee0346-7c11-40f0-bded-dab681cef8a3
Content-Type: application/json

--- request body ---
{"handle":"qa-1d87f6c41d4b","displayName":"QA 1d87f6c41d4b","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-56ee0346-7c11-40f0-bded-dab681cef8a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Location: /v1/accounts/qa-1d87f6c41d4b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae9f6233-d87d-49a0-ad8d-efb22f0002b2","handle":"qa-1d87f6c41d4b","displayName":"QA 1d87f6c41d4b","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.373487480Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-df7d0cba-6332-4699-97a2-1b158d5d9156

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df7d0cba-6332-4699-97a2-1b158d5d9156
Content-Type: application/json

--- request body ---
{"handle":"qa-df3f32cf5cdc","displayName":"QA df3f32cf5cdc","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-df7d0cba-6332-4699-97a2-1b158d5d9156
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 8
Location: /v1/accounts/qa-df3f32cf5cdc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7c2e385a-83df-4f97-826b-1bd1024314fc","handle":"qa-df3f32cf5cdc","displayName":"QA df3f32cf5cdc","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.406776068Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2d977b38-0aa6-4739-b66e-2bd559c0a89d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d977b38-0aa6-4739-b66e-2bd559c0a89d
Content-Type: application/json

--- request body ---
{"handle":"qa-1d87f6c41d4b","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d977b38-0aa6-4739-b66e-2bd559c0a89d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae9f6233-d87d-49a0-ad8d-efb22f0002b2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9844a428-6bb2-46a7-ad0a-b65624f01001

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9844a428-6bb2-46a7-ad0a-b65624f01001
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-df3f32cf5cdc","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-9844a428-6bb2-46a7-ad0a-b65624f01001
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
Location: /v1/conversations/cnv_dbe6e289-fc8b-45e4-b4fd-36917093ac87
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dbe6e289-fc8b-45e4-b4fd-36917093ac87","subject":"Error contract","status":"open","region":"eu","participants":["qa-1d87f6c41d4b","qa-df3f32cf5cdc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.498699227Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-7adaf0f7-9730-43e0-b8bb-342cff9b8321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7adaf0f7-9730-43e0-b8bb-342cff9b8321
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7adaf0f7-9730-43e0-b8bb-342cff9b8321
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-7adaf0f7-9730-43e0-b8bb-342cff9b8321","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-eb2c2da3-ac86-48bd-8bd3-a418b6456ab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb2c2da3-ac86-48bd-8bd3-a418b6456ab8
Content-Type: application/json

--- request body ---
{"handle":"qa-df3f32cf5cdc","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb2c2da3-ac86-48bd-8bd3-a418b6456ab8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c2e385a-83df-4f97-826b-1bd1024314fc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3492497-f950-477b-8ccf-bcb7871722a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3492497-f950-477b-8ccf-bcb7871722a1
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3492497-f950-477b-8ccf-bcb7871722a1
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
correlation: qa-c76b1fab-3891-4dc0-bf90-6438cb207c13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76b1fab-3891-4dc0-bf90-6438cb207c13
Content-Type: application/json

--- request body ---
{"handle":"qa-df3f32cf5cdc","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c76b1fab-3891-4dc0-bf90-6438cb207c13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c76b1fab-3891-4dc0-bf90-6438cb207c13"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dee473c4-5468-4801-aada-edf45cba5e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee473c4-5468-4801-aada-edf45cba5e5e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dee473c4-5468-4801-aada-edf45cba5e5e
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
correlation: qa-b0f69861-d264-4815-a203-acaffd9fe36d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0f69861-d264-4815-a203-acaffd9fe36d
Content-Type: application/json

--- request body ---
{"handle":"qa-1d87f6c41d4b","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0f69861-d264-4815-a203-acaffd9fe36d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0f69861-d264-4815-a203-acaffd9fe36d"}
```
