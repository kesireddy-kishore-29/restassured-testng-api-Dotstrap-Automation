# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 64 | `qa-75c56146-86d3-4714-8a89-82ed2ea7334f` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-84c68172-a0fc-4242-8ff7-d2770169eca1` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-f1148a42-e53b-410e-a24b-f471c969eb4c` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-69962d5a-0514-4e37-92d2-751ba569b277` |
| 5 | `POST /v1/accounts` | 415 | 12 | `qa-56fddd8a-d0f7-4131-892e-447322aeafba` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-b5d72bab-dcf5-4200-b78d-9c19ee0ead3c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-b61aff7a-aa0c-42dd-8df2-03cd540359dd` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-abb35578-1a05-422a-bf44-587b275bde71` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-89c8af40-7e9d-45c1-8e14-85d3a5021b18` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-9228526e-0a24-4b90-8306-780d9905f00a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-75c56146-86d3-4714-8a89-82ed2ea7334f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75c56146-86d3-4714-8a89-82ed2ea7334f
Content-Type: application/json

--- request body ---
{"handle":"qa-b27b840372aa","displayName":"QA b27b840372aa","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-75c56146-86d3-4714-8a89-82ed2ea7334f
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
Location: /v1/accounts/qa-b27b840372aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f6d0a4b0-511f-4ba2-b75c-e98f8b6f7afb","handle":"qa-b27b840372aa","displayName":"QA b27b840372aa","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.878211499Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-84c68172-a0fc-4242-8ff7-d2770169eca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84c68172-a0fc-4242-8ff7-d2770169eca1
Content-Type: application/json

--- request body ---
{"handle":"qa-47e37948e99a","displayName":"QA 47e37948e99a","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-84c68172-a0fc-4242-8ff7-d2770169eca1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-47e37948e99a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_41366186-d4c5-42da-9041-25f3ed719bb5","handle":"qa-47e37948e99a","displayName":"QA 47e37948e99a","region":"eu","role":"user","createdAt":"2026-12-12T17:00:09.928222203Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f1148a42-e53b-410e-a24b-f471c969eb4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1148a42-e53b-410e-a24b-f471c969eb4c
Content-Type: application/json

--- request body ---
{"handle":"qa-b27b840372aa","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1148a42-e53b-410e-a24b-f471c969eb4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f6d0a4b0-511f-4ba2-b75c-e98f8b6f7afb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-69962d5a-0514-4e37-92d2-751ba569b277

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69962d5a-0514-4e37-92d2-751ba569b277
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-47e37948e99a","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-69962d5a-0514-4e37-92d2-751ba569b277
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
Location: /v1/conversations/cnv_a209ca4a-ff01-4ef8-8013-41f7714eb9e6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a209ca4a-ff01-4ef8-8013-41f7714eb9e6","subject":"Error contract","status":"open","region":"eu","participants":["qa-b27b840372aa","qa-47e37948e99a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.017780511Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-56fddd8a-d0f7-4131-892e-447322aeafba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56fddd8a-d0f7-4131-892e-447322aeafba
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56fddd8a-d0f7-4131-892e-447322aeafba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-56fddd8a-d0f7-4131-892e-447322aeafba"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b5d72bab-dcf5-4200-b78d-9c19ee0ead3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5d72bab-dcf5-4200-b78d-9c19ee0ead3c
Content-Type: application/json

--- request body ---
{"handle":"qa-47e37948e99a","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5d72bab-dcf5-4200-b78d-9c19ee0ead3c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_41366186-d4c5-42da-9041-25f3ed719bb5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b61aff7a-aa0c-42dd-8df2-03cd540359dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b61aff7a-aa0c-42dd-8df2-03cd540359dd
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b61aff7a-aa0c-42dd-8df2-03cd540359dd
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
correlation: qa-abb35578-1a05-422a-bf44-587b275bde71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abb35578-1a05-422a-bf44-587b275bde71
Content-Type: application/json

--- request body ---
{"handle":"qa-47e37948e99a","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-abb35578-1a05-422a-bf44-587b275bde71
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-abb35578-1a05-422a-bf44-587b275bde71"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-89c8af40-7e9d-45c1-8e14-85d3a5021b18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89c8af40-7e9d-45c1-8e14-85d3a5021b18
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-89c8af40-7e9d-45c1-8e14-85d3a5021b18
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
correlation: qa-9228526e-0a24-4b90-8306-780d9905f00a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9228526e-0a24-4b90-8306-780d9905f00a
Content-Type: application/json

--- request body ---
{"handle":"qa-b27b840372aa","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9228526e-0a24-4b90-8306-780d9905f00a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9228526e-0a24-4b90-8306-780d9905f00a"}
```
