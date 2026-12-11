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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-197cfb81-4aed-4bc7-aa8a-b22b919283c2` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-c7311c47-7afd-4eb4-b69c-36389e984b4f` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 7 | `qa-59cb16c9-20e0-43e6-9b97-2c88e7ad7972` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-ca606dfb-30b4-43bc-9f10-1cbb738b95f1` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-cc2d45e8-de6d-4177-9c70-8b4d67214056` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-197cfb81-4aed-4bc7-aa8a-b22b919283c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-197cfb81-4aed-4bc7-aa8a-b22b919283c2
Content-Type: application/json

--- request body ---
{"handle":"qa-d70122167258","displayName":"QA d70122167258","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-197cfb81-4aed-4bc7-aa8a-b22b919283c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Location: /v1/accounts/qa-d70122167258
X-Served-Region: eu
Content-Length: 181

{"id":"acc_23db7ec4-5a8d-45b2-bea9-aa7508256b11","handle":"qa-d70122167258","displayName":"QA d70122167258","region":"eu","role":"user","createdAt":"2026-12-05T10:53:51.327559818Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c7311c47-7afd-4eb4-b69c-36389e984b4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7311c47-7afd-4eb4-b69c-36389e984b4f
Content-Type: application/json

--- request body ---
{"handle":"qa-d70122167258","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7311c47-7afd-4eb4-b69c-36389e984b4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_23db7ec4-5a8d-45b2-bea9-aa7508256b11"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-59cb16c9-20e0-43e6-9b97-2c88e7ad7972

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59cb16c9-20e0-43e6-9b97-2c88e7ad7972
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59cb16c9-20e0-43e6-9b97-2c88e7ad7972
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-59cb16c9-20e0-43e6-9b97-2c88e7ad7972"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca606dfb-30b4-43bc-9f10-1cbb738b95f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca606dfb-30b4-43bc-9f10-1cbb738b95f1
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca606dfb-30b4-43bc-9f10-1cbb738b95f1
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
correlation: qa-cc2d45e8-de6d-4177-9c70-8b4d67214056

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc2d45e8-de6d-4177-9c70-8b4d67214056
Content-Type: application/json

--- request body ---
{"handle":"qa-d70122167258","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc2d45e8-de6d-4177-9c70-8b4d67214056
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc2d45e8-de6d-4177-9c70-8b4d67214056"}
```
