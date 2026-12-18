# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-1d96d543-e879-41cb-a0a5-d78d42f94af2` |
| 2 | `POST /v1/accounts` | 201 | 12 | `qa-607816c2-114c-411a-9252-3ff07e8539f9` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-609ffa2d-3ccc-4061-8968-73a49b101048` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-1845f4e1-8a93-4562-87a7-a135e9228a7e` |
| 5 | `GET /v1/conversations` | 503 | 9 | `qa-e18e00e8-ca3c-4f03-80c6-c4578c1290e0` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-f5031df4-9a49-45fa-b3a7-08b4a7fb935d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-eb53a59d-5fdd-45b4-95cb-657938ae58b5` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-d39a102b-2e43-454e-829c-99c6510b1b87` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c233c543-3cf9-47d1-94f5-f5b0b5a3212a` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-e8723ae5-e073-4929-85ec-2291af0be14d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d96d543-e879-41cb-a0a5-d78d42f94af2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d96d543-e879-41cb-a0a5-d78d42f94af2
Content-Type: application/json

--- request body ---
{"handle":"qa-3d436f9b0e36","displayName":"QA 3d436f9b0e36","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d96d543-e879-41cb-a0a5-d78d42f94af2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 9
Location: /v1/accounts/qa-3d436f9b0e36
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08e09af1-5e60-4986-a059-f420b390c7fd","handle":"qa-3d436f9b0e36","displayName":"QA 3d436f9b0e36","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.995914681Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-607816c2-114c-411a-9252-3ff07e8539f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-607816c2-114c-411a-9252-3ff07e8539f9
Content-Type: application/json

--- request body ---
{"handle":"qa-18f379a8e86c","displayName":"QA 18f379a8e86c","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-607816c2-114c-411a-9252-3ff07e8539f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 9
Location: /v1/accounts/qa-18f379a8e86c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7ea1710b-7bc7-4df6-8a45-a47522e6012b","handle":"qa-18f379a8e86c","displayName":"QA 18f379a8e86c","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.007465426Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-609ffa2d-3ccc-4061-8968-73a49b101048

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-609ffa2d-3ccc-4061-8968-73a49b101048
Content-Type: application/json

--- request body ---
{"handle":"qa-3d436f9b0e36","password":"****"}

--- response: 200 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-609ffa2d-3ccc-4061-8968-73a49b101048
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08e09af1-5e60-4986-a059-f420b390c7fd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1845f4e1-8a93-4562-87a7-a135e9228a7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1845f4e1-8a93-4562-87a7-a135e9228a7e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-18f379a8e86c","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1845f4e1-8a93-4562-87a7-a135e9228a7e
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
Location: /v1/conversations/cnv_948a1d64-d35b-49b2-a18b-43c0e478824e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_948a1d64-d35b-49b2-a18b-43c0e478824e","subject":"Error contract","status":"open","region":"eu","participants":["qa-3d436f9b0e36","qa-18f379a8e86c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.082294622Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-e18e00e8-ca3c-4f03-80c6-c4578c1290e0

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 65d20c4f-f6c9-473f-a266-b7893154e3df
X-Correlation-Id: qa-e18e00e8-ca3c-4f03-80c6-c4578c1290e0
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e18e00e8-ca3c-4f03-80c6-c4578c1290e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-e18e00e8-ca3c-4f03-80c6-c4578c1290e0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f5031df4-9a49-45fa-b3a7-08b4a7fb935d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5031df4-9a49-45fa-b3a7-08b4a7fb935d
Content-Type: application/json

--- request body ---
{"handle":"qa-18f379a8e86c","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5031df4-9a49-45fa-b3a7-08b4a7fb935d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ea1710b-7bc7-4df6-8a45-a47522e6012b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb53a59d-5fdd-45b4-95cb-657938ae58b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb53a59d-5fdd-45b4-95cb-657938ae58b5
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb53a59d-5fdd-45b4-95cb-657938ae58b5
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
correlation: qa-d39a102b-2e43-454e-829c-99c6510b1b87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d39a102b-2e43-454e-829c-99c6510b1b87
Content-Type: application/json

--- request body ---
{"handle":"qa-18f379a8e86c","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d39a102b-2e43-454e-829c-99c6510b1b87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d39a102b-2e43-454e-829c-99c6510b1b87"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c233c543-3cf9-47d1-94f5-f5b0b5a3212a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c233c543-3cf9-47d1-94f5-f5b0b5a3212a
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c233c543-3cf9-47d1-94f5-f5b0b5a3212a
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
correlation: qa-e8723ae5-e073-4929-85ec-2291af0be14d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8723ae5-e073-4929-85ec-2291af0be14d
Content-Type: application/json

--- request body ---
{"handle":"qa-3d436f9b0e36","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8723ae5-e073-4929-85ec-2291af0be14d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e8723ae5-e073-4929-85ec-2291af0be14d"}
```
