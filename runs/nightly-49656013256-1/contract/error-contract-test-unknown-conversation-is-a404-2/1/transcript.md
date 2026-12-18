# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-bc420ebc-7def-4ee2-b03e-cc5d61d49bfc` |
| 2 | `POST /v1/auth/token` | 200 | 32 | `qa-e642b72a-27ca-402b-9b18-b021ba688d2d` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 7 | `qa-c5d565f2-5488-47af-abf6-c1c32feeb116` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-43f1ee44-39a5-4213-bb2f-574c1f2f84cb` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-58ef6788-264e-4f10-b105-286a5501de6b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc420ebc-7def-4ee2-b03e-cc5d61d49bfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc420ebc-7def-4ee2-b03e-cc5d61d49bfc
Content-Type: application/json

--- request body ---
{"handle":"qa-d8acfc345d1c","displayName":"QA d8acfc345d1c","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc420ebc-7def-4ee2-b03e-cc5d61d49bfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 6
Location: /v1/accounts/qa-d8acfc345d1c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_39186b4f-2c9b-4c0e-a0d3-85440e960287","handle":"qa-d8acfc345d1c","displayName":"QA d8acfc345d1c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.495397034Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e642b72a-27ca-402b-9b18-b021ba688d2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e642b72a-27ca-402b-9b18-b021ba688d2d
Content-Type: application/json

--- request body ---
{"handle":"qa-d8acfc345d1c","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-e642b72a-27ca-402b-9b18-b021ba688d2d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_39186b4f-2c9b-4c0e-a0d3-85440e960287"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-c5d565f2-5488-47af-abf6-c1c32feeb116

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5d565f2-5488-47af-abf6-c1c32feeb116
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c5d565f2-5488-47af-abf6-c1c32feeb116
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-c5d565f2-5488-47af-abf6-c1c32feeb116"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-43f1ee44-39a5-4213-bb2f-574c1f2f84cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43f1ee44-39a5-4213-bb2f-574c1f2f84cb
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-43f1ee44-39a5-4213-bb2f-574c1f2f84cb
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
correlation: qa-58ef6788-264e-4f10-b105-286a5501de6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58ef6788-264e-4f10-b105-286a5501de6b
Content-Type: application/json

--- request body ---
{"handle":"qa-d8acfc345d1c","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-58ef6788-264e-4f10-b105-286a5501de6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-58ef6788-264e-4f10-b105-286a5501de6b"}
```
