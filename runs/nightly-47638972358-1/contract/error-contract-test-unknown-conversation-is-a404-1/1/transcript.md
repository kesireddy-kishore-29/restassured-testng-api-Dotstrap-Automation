# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-ae876a21-e7ee-40c8-b04d-e479d2303819` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-fb013198-b413-4fb7-bff6-9721b333dd90` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 13 | `qa-fe504814-8f45-4304-abaa-7119264df54a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-3125eee4-13b5-48ef-9854-a8c6968a3213` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-dc1443c4-f7bf-4306-938f-6bc6d667f889` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ae876a21-e7ee-40c8-b04d-e479d2303819

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae876a21-e7ee-40c8-b04d-e479d2303819
Content-Type: application/json

--- request body ---
{"handle":"qa-e24a50d4bdbd","displayName":"QA e24a50d4bdbd","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae876a21-e7ee-40c8-b04d-e479d2303819
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Location: /v1/accounts/qa-e24a50d4bdbd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_632861d8-4694-435c-b1c4-b5ead2fefe10","handle":"qa-e24a50d4bdbd","displayName":"QA e24a50d4bdbd","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.828728192Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fb013198-b413-4fb7-bff6-9721b333dd90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb013198-b413-4fb7-bff6-9721b333dd90
Content-Type: application/json

--- request body ---
{"handle":"qa-e24a50d4bdbd","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb013198-b413-4fb7-bff6-9721b333dd90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_632861d8-4694-435c-b1c4-b5ead2fefe10"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-fe504814-8f45-4304-abaa-7119264df54a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe504814-8f45-4304-abaa-7119264df54a
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe504814-8f45-4304-abaa-7119264df54a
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-fe504814-8f45-4304-abaa-7119264df54a"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3125eee4-13b5-48ef-9854-a8c6968a3213

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3125eee4-13b5-48ef-9854-a8c6968a3213
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3125eee4-13b5-48ef-9854-a8c6968a3213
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
correlation: qa-dc1443c4-f7bf-4306-938f-6bc6d667f889

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc1443c4-f7bf-4306-938f-6bc6d667f889
Content-Type: application/json

--- request body ---
{"handle":"qa-e24a50d4bdbd","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc1443c4-f7bf-4306-938f-6bc6d667f889
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc1443c4-f7bf-4306-938f-6bc6d667f889"}
```
