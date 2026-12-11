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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-7eac316c-2a58-4fdd-a103-7480b343e206` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-c2c2fbc8-a2db-4b5e-b055-0c8a84996c2c` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 10 | `qa-560100dd-a250-4b1d-b9c1-4e66d9971bdd` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-489eb55d-3612-450c-a407-4dc453117e1e` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-ada06fc7-efaf-4f16-aeb1-681367429b96` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7eac316c-2a58-4fdd-a103-7480b343e206

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eac316c-2a58-4fdd-a103-7480b343e206
Content-Type: application/json

--- request body ---
{"handle":"qa-45710d56c6bf","displayName":"QA 45710d56c6bf","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7eac316c-2a58-4fdd-a103-7480b343e206
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Location: /v1/accounts/qa-45710d56c6bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c6db525-b811-41dd-945e-1673094e9bcb","handle":"qa-45710d56c6bf","displayName":"QA 45710d56c6bf","region":"eu","role":"user","createdAt":"2026-12-01T19:31:44.232209094Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c2c2fbc8-a2db-4b5e-b055-0c8a84996c2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2c2fbc8-a2db-4b5e-b055-0c8a84996c2c
Content-Type: application/json

--- request body ---
{"handle":"qa-45710d56c6bf","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2c2fbc8-a2db-4b5e-b055-0c8a84996c2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c6db525-b811-41dd-945e-1673094e9bcb"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-560100dd-a250-4b1d-b9c1-4e66d9971bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560100dd-a250-4b1d-b9c1-4e66d9971bdd
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-560100dd-a250-4b1d-b9c1-4e66d9971bdd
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-560100dd-a250-4b1d-b9c1-4e66d9971bdd"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-489eb55d-3612-450c-a407-4dc453117e1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-489eb55d-3612-450c-a407-4dc453117e1e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-489eb55d-3612-450c-a407-4dc453117e1e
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
correlation: qa-ada06fc7-efaf-4f16-aeb1-681367429b96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ada06fc7-efaf-4f16-aeb1-681367429b96
Content-Type: application/json

--- request body ---
{"handle":"qa-45710d56c6bf","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ada06fc7-efaf-4f16-aeb1-681367429b96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ada06fc7-efaf-4f16-aeb1-681367429b96"}
```
