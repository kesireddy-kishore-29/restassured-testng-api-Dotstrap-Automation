# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-9c48753f-2335-4bc3-b7ca-e908036c2248` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-f359660f-8082-436e-b08b-658ccb36dadb` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-acadc504-412f-4b98-b7c7-c4ff02e81699` |
| 4 | `POST /v1/conversations` | 201 | 40 | `qa-b1a58d90-cc85-4869-94fe-aa21a79a14e4` |
| 5 | `POST /v1/accounts` | 422 | 65 | `qa-8ccda9c6-e97f-489d-9381-f3fbc4241223` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-03253131-82c7-4d84-985c-45e36f89f0a4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-08364ea4-dc4b-4077-a2ea-d4a2b4ddf149` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-893074a0-b1ee-4179-a058-54c0784b94c4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-afbc91c7-eadb-423a-a10e-1b60496dd839` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-94316e46-daed-4f3e-b5fe-b3e19d7274f0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9c48753f-2335-4bc3-b7ca-e908036c2248

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c48753f-2335-4bc3-b7ca-e908036c2248
Content-Type: application/json

--- request body ---
{"handle":"qa-fa00d3e060c6","displayName":"QA fa00d3e060c6","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c48753f-2335-4bc3-b7ca-e908036c2248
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
Location: /v1/accounts/qa-fa00d3e060c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc1e82c4-d019-42fc-9f61-994177f24d23","handle":"qa-fa00d3e060c6","displayName":"QA fa00d3e060c6","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.607012235Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f359660f-8082-436e-b08b-658ccb36dadb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f359660f-8082-436e-b08b-658ccb36dadb
Content-Type: application/json

--- request body ---
{"handle":"qa-9f04ccd1601d","displayName":"QA 9f04ccd1601d","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-f359660f-8082-436e-b08b-658ccb36dadb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Location: /v1/accounts/qa-9f04ccd1601d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0d7f29c-a16e-43e6-b504-0c403be52c03","handle":"qa-9f04ccd1601d","displayName":"QA 9f04ccd1601d","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.727527383Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-acadc504-412f-4b98-b7c7-c4ff02e81699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acadc504-412f-4b98-b7c7-c4ff02e81699
Content-Type: application/json

--- request body ---
{"handle":"qa-fa00d3e060c6","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-acadc504-412f-4b98-b7c7-c4ff02e81699
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc1e82c4-d019-42fc-9f61-994177f24d23"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b1a58d90-cc85-4869-94fe-aa21a79a14e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1a58d90-cc85-4869-94fe-aa21a79a14e4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9f04ccd1601d","subject":"Error contract","message":"Hi"}

--- response: 201 in 40 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1a58d90-cc85-4869-94fe-aa21a79a14e4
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
Location: /v1/conversations/cnv_61ac7c5d-2df8-47f7-abe9-7bb65398193a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_61ac7c5d-2df8-47f7-abe9-7bb65398193a","subject":"Error contract","status":"open","region":"eu","participants":["qa-fa00d3e060c6","qa-9f04ccd1601d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.883996570Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-8ccda9c6-e97f-489d-9381-f3fbc4241223

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ccda9c6-e97f-489d-9381-f3fbc4241223
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 65 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ccda9c6-e97f-489d-9381-f3fbc4241223
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 7
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-8ccda9c6-e97f-489d-9381-f3fbc4241223","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-03253131-82c7-4d84-985c-45e36f89f0a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03253131-82c7-4d84-985c-45e36f89f0a4
Content-Type: application/json

--- request body ---
{"handle":"qa-9f04ccd1601d","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-03253131-82c7-4d84-985c-45e36f89f0a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0d7f29c-a16e-43e6-b504-0c403be52c03"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08364ea4-dc4b-4077-a2ea-d4a2b4ddf149

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08364ea4-dc4b-4077-a2ea-d4a2b4ddf149
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08364ea4-dc4b-4077-a2ea-d4a2b4ddf149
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
correlation: qa-893074a0-b1ee-4179-a058-54c0784b94c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-893074a0-b1ee-4179-a058-54c0784b94c4
Content-Type: application/json

--- request body ---
{"handle":"qa-9f04ccd1601d","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-893074a0-b1ee-4179-a058-54c0784b94c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-893074a0-b1ee-4179-a058-54c0784b94c4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-afbc91c7-eadb-423a-a10e-1b60496dd839

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afbc91c7-eadb-423a-a10e-1b60496dd839
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-afbc91c7-eadb-423a-a10e-1b60496dd839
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
correlation: qa-94316e46-daed-4f3e-b5fe-b3e19d7274f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94316e46-daed-4f3e-b5fe-b3e19d7274f0
Content-Type: application/json

--- request body ---
{"handle":"qa-fa00d3e060c6","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94316e46-daed-4f3e-b5fe-b3e19d7274f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94316e46-daed-4f3e-b5fe-b3e19d7274f0"}
```
