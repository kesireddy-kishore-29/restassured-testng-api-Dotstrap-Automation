# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 52 | `qa-e159e206-3ca0-40ac-bc0f-e4a78643308a` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-7f1d0926-c7be-4559-b525-37ac05d817fd` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-57360e4a-6911-4dd0-8c9d-de93d7f7ab6e` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-a11748c6-e6ab-47ed-8dac-0c548000c3f2` |
| 5 | `POST /v1/credits/purchases` | 400 | 38 | `qa-6d441836-c38a-4a30-a717-a3c5c2aee464` |
| 6 | `POST /v1/auth/token` | 200 | 59 | `qa-07f96ed8-76ca-484c-8fad-a56c7a37a2f9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ec8c3cc9-75cb-4d95-a979-ec4aecf0c6d2` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-a267aea2-1e42-4a01-b067-64b50c206370` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-6309a37e-2bdd-497c-a0c1-01a91ce3d2ce` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-008c6934-cbcf-4af7-9872-035599c5ba5d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e159e206-3ca0-40ac-bc0f-e4a78643308a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e159e206-3ca0-40ac-bc0f-e4a78643308a
Content-Type: application/json

--- request body ---
{"handle":"qa-6e4284615296","displayName":"QA 6e4284615296","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e159e206-3ca0-40ac-bc0f-e4a78643308a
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
Location: /v1/accounts/qa-6e4284615296
X-Served-Region: eu
Content-Length: 181

{"id":"acc_066773e6-2e91-4457-a6df-82df24d937f0","handle":"qa-6e4284615296","displayName":"QA 6e4284615296","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.311872613Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7f1d0926-c7be-4559-b525-37ac05d817fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f1d0926-c7be-4559-b525-37ac05d817fd
Content-Type: application/json

--- request body ---
{"handle":"qa-732dcb7c0792","displayName":"QA 732dcb7c0792","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f1d0926-c7be-4559-b525-37ac05d817fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 7
Location: /v1/accounts/qa-732dcb7c0792
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be36aa88-95c4-4f74-9626-d854a94a9d65","handle":"qa-732dcb7c0792","displayName":"QA 732dcb7c0792","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.366867976Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-57360e4a-6911-4dd0-8c9d-de93d7f7ab6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57360e4a-6911-4dd0-8c9d-de93d7f7ab6e
Content-Type: application/json

--- request body ---
{"handle":"qa-6e4284615296","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-57360e4a-6911-4dd0-8c9d-de93d7f7ab6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_066773e6-2e91-4457-a6df-82df24d937f0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a11748c6-e6ab-47ed-8dac-0c548000c3f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a11748c6-e6ab-47ed-8dac-0c548000c3f2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-732dcb7c0792","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a11748c6-e6ab-47ed-8dac-0c548000c3f2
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
Location: /v1/conversations/cnv_882578b4-3a61-40d5-95a0-969b9cef5e4a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_882578b4-3a61-40d5-95a0-969b9cef5e4a","subject":"Error contract","status":"open","region":"eu","participants":["qa-6e4284615296","qa-732dcb7c0792"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.467518995Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6d441836-c38a-4a30-a717-a3c5c2aee464

--- request headers ---
Accept: application/json
Idempotency-Key: qa-42217fc2a9974b74abfe5c62fb526932
X-Correlation-Id: qa-6d441836-c38a-4a30-a717-a3c5c2aee464
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 38 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d441836-c38a-4a30-a717-a3c5c2aee464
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-6d441836-c38a-4a30-a717-a3c5c2aee464"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-07f96ed8-76ca-484c-8fad-a56c7a37a2f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07f96ed8-76ca-484c-8fad-a56c7a37a2f9
Content-Type: application/json

--- request body ---
{"handle":"qa-732dcb7c0792","password":"****"}

--- response: 200 in 59 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-07f96ed8-76ca-484c-8fad-a56c7a37a2f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be36aa88-95c4-4f74-9626-d854a94a9d65"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec8c3cc9-75cb-4d95-a979-ec4aecf0c6d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec8c3cc9-75cb-4d95-a979-ec4aecf0c6d2
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec8c3cc9-75cb-4d95-a979-ec4aecf0c6d2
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
correlation: qa-a267aea2-1e42-4a01-b067-64b50c206370

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a267aea2-1e42-4a01-b067-64b50c206370
Content-Type: application/json

--- request body ---
{"handle":"qa-732dcb7c0792","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a267aea2-1e42-4a01-b067-64b50c206370
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a267aea2-1e42-4a01-b067-64b50c206370"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6309a37e-2bdd-497c-a0c1-01a91ce3d2ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6309a37e-2bdd-497c-a0c1-01a91ce3d2ce
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6309a37e-2bdd-497c-a0c1-01a91ce3d2ce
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
correlation: qa-008c6934-cbcf-4af7-9872-035599c5ba5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-008c6934-cbcf-4af7-9872-035599c5ba5d
Content-Type: application/json

--- request body ---
{"handle":"qa-6e4284615296","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-008c6934-cbcf-4af7-9872-035599c5ba5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-008c6934-cbcf-4af7-9872-035599c5ba5d"}
```
