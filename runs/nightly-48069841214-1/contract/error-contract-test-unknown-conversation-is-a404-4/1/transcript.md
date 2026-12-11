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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-33462591-cbd1-49ec-a914-3126394864c2` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-fa75bb71-6de3-4290-870f-80ceaeefb10f` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 4 | `qa-6a362fcf-04c3-48b7-bf3e-659fe4daad01` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0b975cb1-15b1-4785-aa12-2c202f3f1bf4` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-0613f86c-2f93-4d79-83f9-4369039a6f8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-33462591-cbd1-49ec-a914-3126394864c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33462591-cbd1-49ec-a914-3126394864c2
Content-Type: application/json

--- request body ---
{"handle":"qa-e4117eea49f3","displayName":"QA e4117eea49f3","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-33462591-cbd1-49ec-a914-3126394864c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 6
Location: /v1/accounts/qa-e4117eea49f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b74b3ee1-2e3c-4ce9-877b-6f7e1e8c2d03","handle":"qa-e4117eea49f3","displayName":"QA e4117eea49f3","region":"eu","role":"user","createdAt":"2026-12-08T13:25:21.331932833Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fa75bb71-6de3-4290-870f-80ceaeefb10f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa75bb71-6de3-4290-870f-80ceaeefb10f
Content-Type: application/json

--- request body ---
{"handle":"qa-e4117eea49f3","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa75bb71-6de3-4290-870f-80ceaeefb10f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b74b3ee1-2e3c-4ce9-877b-6f7e1e8c2d03"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-6a362fcf-04c3-48b7-bf3e-659fe4daad01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a362fcf-04c3-48b7-bf3e-659fe4daad01
Content-Type: application/json

--- response: 404 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a362fcf-04c3-48b7-bf3e-659fe4daad01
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-6a362fcf-04c3-48b7-bf3e-659fe4daad01"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b975cb1-15b1-4785-aa12-2c202f3f1bf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b975cb1-15b1-4785-aa12-2c202f3f1bf4
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b975cb1-15b1-4785-aa12-2c202f3f1bf4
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
correlation: qa-0613f86c-2f93-4d79-83f9-4369039a6f8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0613f86c-2f93-4d79-83f9-4369039a6f8f
Content-Type: application/json

--- request body ---
{"handle":"qa-e4117eea49f3","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0613f86c-2f93-4d79-83f9-4369039a6f8f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0613f86c-2f93-4d79-83f9-4369039a6f8f"}
```
