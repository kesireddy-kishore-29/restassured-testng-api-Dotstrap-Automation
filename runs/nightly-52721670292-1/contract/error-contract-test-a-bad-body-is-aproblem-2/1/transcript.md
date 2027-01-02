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
| 1 | `POST /v1/accounts` | 201 | 401 | `qa-1baaed36-9e67-4d21-a568-77c82693ea2a` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-e66031c0-562d-451c-a284-c407bd1b7bbe` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-45eb2032-236b-42cd-87fe-d80f1b619add` |
| 4 | `POST /v1/conversations` | 201 | 59 | `qa-836adaa4-1008-4a6e-b6a3-9fb4edbf4751` |
| 5 | `POST /v1/auth/token` | 422 | 66 | `qa-5a7504c7-2d0e-4fd9-9723-98ed1aeadd41` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-5578d2d6-5aa1-437b-b999-73fe4a567f3e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-4005b03b-9b2f-44ad-926d-c52dc9d33c33` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-faaddd8d-55c9-4caf-a997-2fec1cf9d77e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-a0da0f48-de1f-4679-9eb5-9139911cba5c` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-a1dbbbb5-186f-4df2-993c-a4fda74e3f31` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1baaed36-9e67-4d21-a568-77c82693ea2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1baaed36-9e67-4d21-a568-77c82693ea2a
Content-Type: application/json

--- request body ---
{"handle":"qa-df36eafbc9a5","displayName":"QA df36eafbc9a5","password":"****","region":"eu"}

--- response: 201 in 401 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1baaed36-9e67-4d21-a568-77c82693ea2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-df36eafbc9a5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e7e145d-55ac-4c3b-89f0-f8c971d7223d","handle":"qa-df36eafbc9a5","displayName":"QA df36eafbc9a5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.418830615Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e66031c0-562d-451c-a284-c407bd1b7bbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e66031c0-562d-451c-a284-c407bd1b7bbe
Content-Type: application/json

--- request body ---
{"handle":"qa-9379532ac909","displayName":"QA 9379532ac909","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e66031c0-562d-451c-a284-c407bd1b7bbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-9379532ac909
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d16dd73d-4d59-41bd-9f16-2993c5766c7b","handle":"qa-9379532ac909","displayName":"QA 9379532ac909","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.786694719Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-45eb2032-236b-42cd-87fe-d80f1b619add

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45eb2032-236b-42cd-87fe-d80f1b619add
Content-Type: application/json

--- request body ---
{"handle":"qa-df36eafbc9a5","password":"****"}

--- response: 200 in 52 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-45eb2032-236b-42cd-87fe-d80f1b619add
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e7e145d-55ac-4c3b-89f0-f8c971d7223d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-836adaa4-1008-4a6e-b6a3-9fb4edbf4751

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-836adaa4-1008-4a6e-b6a3-9fb4edbf4751
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9379532ac909","subject":"Error contract","message":"Hi"}

--- response: 201 in 59 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-836adaa4-1008-4a6e-b6a3-9fb4edbf4751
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
Location: /v1/conversations/cnv_ed8b2b1f-238a-4099-88cb-ff08f190226f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ed8b2b1f-238a-4099-88cb-ff08f190226f","subject":"Error contract","status":"open","region":"eu","participants":["qa-df36eafbc9a5","qa-9379532ac909"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.028826638Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-5a7504c7-2d0e-4fd9-9723-98ed1aeadd41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a7504c7-2d0e-4fd9-9723-98ed1aeadd41
Content-Type: application/json

--- request body ---
{"handle":"qa-df36eafbc9a5","password":"****","ttlSeconds":0}

--- response: 422 in 66 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a7504c7-2d0e-4fd9-9723-98ed1aeadd41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-5a7504c7-2d0e-4fd9-9723-98ed1aeadd41","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5578d2d6-5aa1-437b-b999-73fe4a567f3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5578d2d6-5aa1-437b-b999-73fe4a567f3e
Content-Type: application/json

--- request body ---
{"handle":"qa-9379532ac909","password":"****"}

--- response: 200 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5578d2d6-5aa1-437b-b999-73fe4a567f3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d16dd73d-4d59-41bd-9f16-2993c5766c7b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4005b03b-9b2f-44ad-926d-c52dc9d33c33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4005b03b-9b2f-44ad-926d-c52dc9d33c33
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4005b03b-9b2f-44ad-926d-c52dc9d33c33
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
correlation: qa-faaddd8d-55c9-4caf-a997-2fec1cf9d77e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faaddd8d-55c9-4caf-a997-2fec1cf9d77e
Content-Type: application/json

--- request body ---
{"handle":"qa-9379532ac909","password":"****"}

--- response: 401 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-faaddd8d-55c9-4caf-a997-2fec1cf9d77e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-faaddd8d-55c9-4caf-a997-2fec1cf9d77e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0da0f48-de1f-4679-9eb5-9139911cba5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0da0f48-de1f-4679-9eb5-9139911cba5c
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0da0f48-de1f-4679-9eb5-9139911cba5c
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
correlation: qa-a1dbbbb5-186f-4df2-993c-a4fda74e3f31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1dbbbb5-186f-4df2-993c-a4fda74e3f31
Content-Type: application/json

--- request body ---
{"handle":"qa-df36eafbc9a5","password":"****"}

--- response: 401 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1dbbbb5-186f-4df2-993c-a4fda74e3f31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1dbbbb5-186f-4df2-993c-a4fda74e3f31"}
```
