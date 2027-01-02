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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-4c4a0f5c-84d3-4baa-ace0-31ee2186e3dc` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-c8999a00-61e2-4b0e-87f1-efcbbfad50b0` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-19716500-30f6-4d80-aa12-a90c3fd136a3` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-db863aa9-06f8-404a-8015-cf197546c7a5` |
| 5 | `POST /v1/conversations` | 400 | 38 | `qa-d2a4afb7-0aa9-41aa-a484-f40a1871b6e5` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-322065d1-559d-4daf-b557-28d693c0d4de` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-edc126f3-61d5-4656-9981-000b0e4af11a` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-ab8d0b35-091c-4a12-9a00-6555936a4a20` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-21611f86-47bd-4083-aa74-3044239e9741` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-c263f307-87a5-4774-8104-9d20c169ca6d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4c4a0f5c-84d3-4baa-ace0-31ee2186e3dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c4a0f5c-84d3-4baa-ace0-31ee2186e3dc
Content-Type: application/json

--- request body ---
{"handle":"qa-3181a6eeff35","displayName":"QA 3181a6eeff35","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c4a0f5c-84d3-4baa-ace0-31ee2186e3dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Location: /v1/accounts/qa-3181a6eeff35
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee98276b-5ce2-4672-8cb6-28dd3d91a0bd","handle":"qa-3181a6eeff35","displayName":"QA 3181a6eeff35","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.216658138Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c8999a00-61e2-4b0e-87f1-efcbbfad50b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8999a00-61e2-4b0e-87f1-efcbbfad50b0
Content-Type: application/json

--- request body ---
{"handle":"qa-9883e488ebcd","displayName":"QA 9883e488ebcd","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8999a00-61e2-4b0e-87f1-efcbbfad50b0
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
Location: /v1/accounts/qa-9883e488ebcd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_949e0b71-feb3-4aa8-923b-2174cbb25454","handle":"qa-9883e488ebcd","displayName":"QA 9883e488ebcd","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.259906360Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-19716500-30f6-4d80-aa12-a90c3fd136a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19716500-30f6-4d80-aa12-a90c3fd136a3
Content-Type: application/json

--- request body ---
{"handle":"qa-3181a6eeff35","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-19716500-30f6-4d80-aa12-a90c3fd136a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee98276b-5ce2-4672-8cb6-28dd3d91a0bd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-db863aa9-06f8-404a-8015-cf197546c7a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db863aa9-06f8-404a-8015-cf197546c7a5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9883e488ebcd","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-db863aa9-06f8-404a-8015-cf197546c7a5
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
Location: /v1/conversations/cnv_65e43f7f-8e83-417d-8759-8c4a114057a8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_65e43f7f-8e83-417d-8759-8c4a114057a8","subject":"Error contract","status":"open","region":"eu","participants":["qa-3181a6eeff35","qa-9883e488ebcd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.319012314Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d2a4afb7-0aa9-41aa-a484-f40a1871b6e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2a4afb7-0aa9-41aa-a484-f40a1871b6e5
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 38 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d2a4afb7-0aa9-41aa-a484-f40a1871b6e5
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-d2a4afb7-0aa9-41aa-a484-f40a1871b6e5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-322065d1-559d-4daf-b557-28d693c0d4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-322065d1-559d-4daf-b557-28d693c0d4de
Content-Type: application/json

--- request body ---
{"handle":"qa-9883e488ebcd","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-322065d1-559d-4daf-b557-28d693c0d4de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_949e0b71-feb3-4aa8-923b-2174cbb25454"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-edc126f3-61d5-4656-9981-000b0e4af11a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc126f3-61d5-4656-9981-000b0e4af11a
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-edc126f3-61d5-4656-9981-000b0e4af11a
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
correlation: qa-ab8d0b35-091c-4a12-9a00-6555936a4a20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab8d0b35-091c-4a12-9a00-6555936a4a20
Content-Type: application/json

--- request body ---
{"handle":"qa-9883e488ebcd","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab8d0b35-091c-4a12-9a00-6555936a4a20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ab8d0b35-091c-4a12-9a00-6555936a4a20"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21611f86-47bd-4083-aa74-3044239e9741

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21611f86-47bd-4083-aa74-3044239e9741
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21611f86-47bd-4083-aa74-3044239e9741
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
correlation: qa-c263f307-87a5-4774-8104-9d20c169ca6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c263f307-87a5-4774-8104-9d20c169ca6d
Content-Type: application/json

--- request body ---
{"handle":"qa-3181a6eeff35","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c263f307-87a5-4774-8104-9d20c169ca6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c263f307-87a5-4774-8104-9d20c169ca6d"}
```
