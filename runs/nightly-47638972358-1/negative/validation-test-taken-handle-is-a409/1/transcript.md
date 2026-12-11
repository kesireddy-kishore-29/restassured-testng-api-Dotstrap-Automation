# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-c7a3b187-9f6f-454b-b91a-bd1975db78f4` |
| 2 | `POST /v1/accounts` | 409 | 14 | `qa-a44e5905-3604-433d-a2a5-dcee25723624` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-21debe73-609a-4878-b067-16b964591df0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-e7ba756b-1790-4007-82c5-3fcbf0503332` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-cd84251f-3bc4-4e0b-a5ce-6e02290f7132` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7a3b187-9f6f-454b-b91a-bd1975db78f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7a3b187-9f6f-454b-b91a-bd1975db78f4
Content-Type: application/json

--- request body ---
{"handle":"qa-3cbb46f2f341","displayName":"QA 3cbb46f2f341","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7a3b187-9f6f-454b-b91a-bd1975db78f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Location: /v1/accounts/qa-3cbb46f2f341
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b768ecb8-7d64-462a-9cd1-0abd4b8f80bc","handle":"qa-3cbb46f2f341","displayName":"QA 3cbb46f2f341","region":"eu","role":"user","createdAt":"2026-12-06T10:32:51.748788769Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a44e5905-3604-433d-a2a5-dcee25723624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a44e5905-3604-433d-a2a5-dcee25723624
Content-Type: application/json

--- request body ---
{"handle":"qa-3cbb46f2f341","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a44e5905-3604-433d-a2a5-dcee25723624
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-3cbb46f2f341' is in use.","instance":"/v1/accounts","correlationId":"qa-a44e5905-3604-433d-a2a5-dcee25723624"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-21debe73-609a-4878-b067-16b964591df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21debe73-609a-4878-b067-16b964591df0
Content-Type: application/json

--- request body ---
{"handle":"qa-3cbb46f2f341","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-21debe73-609a-4878-b067-16b964591df0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b768ecb8-7d64-462a-9cd1-0abd4b8f80bc"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7ba756b-1790-4007-82c5-3fcbf0503332

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7ba756b-1790-4007-82c5-3fcbf0503332
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7ba756b-1790-4007-82c5-3fcbf0503332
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cd84251f-3bc4-4e0b-a5ce-6e02290f7132

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd84251f-3bc4-4e0b-a5ce-6e02290f7132
Content-Type: application/json

--- request body ---
{"handle":"qa-3cbb46f2f341","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd84251f-3bc4-4e0b-a5ce-6e02290f7132
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cd84251f-3bc4-4e0b-a5ce-6e02290f7132"}
```
