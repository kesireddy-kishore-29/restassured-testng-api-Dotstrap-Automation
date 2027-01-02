# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-df61486c-f567-4190-8771-5caac57d0131` |
| 2 | `POST /v1/auth/token` | 200 | 7 | `qa-86488d58-4c90-400f-bdb8-39c5e7f955fe` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 2 | `qa-eadc8c74-1acb-4ba7-a83e-d2a1e59a488c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-d66dd44f-e6b3-4f66-a0eb-8be2d9f2d2b4` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-c11ab9ca-9ed2-4122-9f56-9a017bc6693e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df61486c-f567-4190-8771-5caac57d0131

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df61486c-f567-4190-8771-5caac57d0131
Content-Type: application/json

--- request body ---
{"handle":"qa-59f609848cc8","displayName":"QA 59f609848cc8","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-df61486c-f567-4190-8771-5caac57d0131
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Location: /v1/accounts/qa-59f609848cc8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16fca49c-919f-4cd0-936c-3a513462558d","handle":"qa-59f609848cc8","displayName":"QA 59f609848cc8","region":"eu","role":"user","createdAt":"2027-01-02T09:20:02.123425793Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-86488d58-4c90-400f-bdb8-39c5e7f955fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86488d58-4c90-400f-bdb8-39c5e7f955fe
Content-Type: application/json

--- request body ---
{"handle":"qa-59f609848cc8","password":"****"}

--- response: 200 in 7 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-86488d58-4c90-400f-bdb8-39c5e7f955fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16fca49c-919f-4cd0-936c-3a513462558d"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-eadc8c74-1acb-4ba7-a83e-d2a1e59a488c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eadc8c74-1acb-4ba7-a83e-d2a1e59a488c
Content-Type: application/json

--- response: 404 in 2 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eadc8c74-1acb-4ba7-a83e-d2a1e59a488c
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-eadc8c74-1acb-4ba7-a83e-d2a1e59a488c"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d66dd44f-e6b3-4f66-a0eb-8be2d9f2d2b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d66dd44f-e6b3-4f66-a0eb-8be2d9f2d2b4
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d66dd44f-e6b3-4f66-a0eb-8be2d9f2d2b4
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
correlation: qa-c11ab9ca-9ed2-4122-9f56-9a017bc6693e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c11ab9ca-9ed2-4122-9f56-9a017bc6693e
Content-Type: application/json

--- request body ---
{"handle":"qa-59f609848cc8","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c11ab9ca-9ed2-4122-9f56-9a017bc6693e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c11ab9ca-9ed2-4122-9f56-9a017bc6693e"}
```
