# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-31a52cbd-a9f4-40d5-9627-66e4598cf381` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-7fac274b-7ae6-4b9b-b025-e71ee8216549` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 8 | `qa-3369ddf1-2394-419f-8ea3-61a34e777695` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8e39cd77-ed05-4b9b-9072-18cae86a6463` |
| 5 | `POST /v1/auth/token` | 401 | 17 | `qa-37990502-2c8b-4817-b319-fb364d33e338` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-31a52cbd-a9f4-40d5-9627-66e4598cf381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31a52cbd-a9f4-40d5-9627-66e4598cf381
Content-Type: application/json

--- request body ---
{"handle":"qa-f9c83a108b28","displayName":"QA f9c83a108b28","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-31a52cbd-a9f4-40d5-9627-66e4598cf381
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 7
Location: /v1/accounts/qa-f9c83a108b28
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e200219-3e2e-455d-9a70-5b9fac4d4bbd","handle":"qa-f9c83a108b28","displayName":"QA f9c83a108b28","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.369738580Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7fac274b-7ae6-4b9b-b025-e71ee8216549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fac274b-7ae6-4b9b-b025-e71ee8216549
Content-Type: application/json

--- request body ---
{"handle":"qa-f9c83a108b28","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fac274b-7ae6-4b9b-b025-e71ee8216549
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e200219-3e2e-455d-9a70-5b9fac4d4bbd"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-3369ddf1-2394-419f-8ea3-61a34e777695

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3369ddf1-2394-419f-8ea3-61a34e777695
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3369ddf1-2394-419f-8ea3-61a34e777695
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-3369ddf1-2394-419f-8ea3-61a34e777695"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e39cd77-ed05-4b9b-9072-18cae86a6463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e39cd77-ed05-4b9b-9072-18cae86a6463
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e39cd77-ed05-4b9b-9072-18cae86a6463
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-37990502-2c8b-4817-b319-fb364d33e338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37990502-2c8b-4817-b319-fb364d33e338
Content-Type: application/json

--- request body ---
{"handle":"qa-f9c83a108b28","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37990502-2c8b-4817-b319-fb364d33e338
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37990502-2c8b-4817-b319-fb364d33e338"}
```
