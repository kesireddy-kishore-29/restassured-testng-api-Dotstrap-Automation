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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-f32dec7b-c119-49ab-9f5a-ab257c4807ff` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-e08ad571-cf91-4124-87fb-2bcc1d078d43` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 11 | `qa-9da35f00-5e6b-43cf-907d-3db66d50f824` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-fdd056eb-9d7d-4d23-a9fb-2af2da68d2b6` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-e829b965-848f-448b-9767-6b79f2698e5c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f32dec7b-c119-49ab-9f5a-ab257c4807ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f32dec7b-c119-49ab-9f5a-ab257c4807ff
Content-Type: application/json

--- request body ---
{"handle":"qa-c03737bd99a4","displayName":"QA c03737bd99a4","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f32dec7b-c119-49ab-9f5a-ab257c4807ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Location: /v1/accounts/qa-c03737bd99a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9bf43074-bb82-4c24-b3e4-a764b2e3e17c","handle":"qa-c03737bd99a4","displayName":"QA c03737bd99a4","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.581920673Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e08ad571-cf91-4124-87fb-2bcc1d078d43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e08ad571-cf91-4124-87fb-2bcc1d078d43
Content-Type: application/json

--- request body ---
{"handle":"qa-c03737bd99a4","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e08ad571-cf91-4124-87fb-2bcc1d078d43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9bf43074-bb82-4c24-b3e4-a764b2e3e17c"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-9da35f00-5e6b-43cf-907d-3db66d50f824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9da35f00-5e6b-43cf-907d-3db66d50f824
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9da35f00-5e6b-43cf-907d-3db66d50f824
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-9da35f00-5e6b-43cf-907d-3db66d50f824"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fdd056eb-9d7d-4d23-a9fb-2af2da68d2b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdd056eb-9d7d-4d23-a9fb-2af2da68d2b6
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fdd056eb-9d7d-4d23-a9fb-2af2da68d2b6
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
correlation: qa-e829b965-848f-448b-9767-6b79f2698e5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e829b965-848f-448b-9767-6b79f2698e5c
Content-Type: application/json

--- request body ---
{"handle":"qa-c03737bd99a4","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e829b965-848f-448b-9767-6b79f2698e5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e829b965-848f-448b-9767-6b79f2698e5c"}
```
