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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-50c31d74-b0af-4428-8084-275d57262eb9` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-c9c0e5d8-b8e8-4c2d-a9d6-7fbcca8940d6` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 13 | `qa-30027096-dd9e-4d91-835e-4b0c456ed105` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6010c77c-84cf-4207-a053-e460d3330a82` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-99f5bdcf-d232-4f0c-83c8-1e5a05a8773c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-50c31d74-b0af-4428-8084-275d57262eb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50c31d74-b0af-4428-8084-275d57262eb9
Content-Type: application/json

--- request body ---
{"handle":"qa-eaf776ebbcb5","displayName":"QA eaf776ebbcb5","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-50c31d74-b0af-4428-8084-275d57262eb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Location: /v1/accounts/qa-eaf776ebbcb5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cce6aad6-dbf3-4af4-a7a2-d11c7f795d60","handle":"qa-eaf776ebbcb5","displayName":"QA eaf776ebbcb5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.782024097Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c9c0e5d8-b8e8-4c2d-a9d6-7fbcca8940d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9c0e5d8-b8e8-4c2d-a9d6-7fbcca8940d6
Content-Type: application/json

--- request body ---
{"handle":"qa-eaf776ebbcb5","password":"****"}

--- response: 200 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9c0e5d8-b8e8-4c2d-a9d6-7fbcca8940d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 302
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cce6aad6-dbf3-4af4-a7a2-d11c7f795d60"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-30027096-dd9e-4d91-835e-4b0c456ed105

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30027096-dd9e-4d91-835e-4b0c456ed105
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30027096-dd9e-4d91-835e-4b0c456ed105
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-30027096-dd9e-4d91-835e-4b0c456ed105"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6010c77c-84cf-4207-a053-e460d3330a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6010c77c-84cf-4207-a053-e460d3330a82
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6010c77c-84cf-4207-a053-e460d3330a82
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
correlation: qa-99f5bdcf-d232-4f0c-83c8-1e5a05a8773c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99f5bdcf-d232-4f0c-83c8-1e5a05a8773c
Content-Type: application/json

--- request body ---
{"handle":"qa-eaf776ebbcb5","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99f5bdcf-d232-4f0c-83c8-1e5a05a8773c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99f5bdcf-d232-4f0c-83c8-1e5a05a8773c"}
```
