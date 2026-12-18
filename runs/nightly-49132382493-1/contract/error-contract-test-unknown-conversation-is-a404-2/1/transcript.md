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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-a6baf4c3-b5c3-43d3-8716-f3ea8f1e1827` |
| 2 | `POST /v1/auth/token` | 200 | 35 | `qa-fc0695e7-d4c6-493c-8075-06a3d2b23d8f` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 19 | `qa-1ceb8558-1565-4c50-9b30-b1c5a4d41f70` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-d0c4d0f5-15e3-481e-a0d8-af7784d80bb1` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-89dc3c74-b2fc-4849-8f59-c7143fd4af6b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a6baf4c3-b5c3-43d3-8716-f3ea8f1e1827

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6baf4c3-b5c3-43d3-8716-f3ea8f1e1827
Content-Type: application/json

--- request body ---
{"handle":"qa-57eba1cb00fe","displayName":"QA 57eba1cb00fe","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6baf4c3-b5c3-43d3-8716-f3ea8f1e1827
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 5
Location: /v1/accounts/qa-57eba1cb00fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_89fd2784-fd30-4c63-9135-7b89e6bed69f","handle":"qa-57eba1cb00fe","displayName":"QA 57eba1cb00fe","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.317761524Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fc0695e7-d4c6-493c-8075-06a3d2b23d8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc0695e7-d4c6-493c-8075-06a3d2b23d8f
Content-Type: application/json

--- request body ---
{"handle":"qa-57eba1cb00fe","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc0695e7-d4c6-493c-8075-06a3d2b23d8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_89fd2784-fd30-4c63-9135-7b89e6bed69f"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-1ceb8558-1565-4c50-9b30-b1c5a4d41f70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ceb8558-1565-4c50-9b30-b1c5a4d41f70
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 19 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ceb8558-1565-4c50-9b30-b1c5a4d41f70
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-1ceb8558-1565-4c50-9b30-b1c5a4d41f70"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d0c4d0f5-15e3-481e-a0d8-af7784d80bb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0c4d0f5-15e3-481e-a0d8-af7784d80bb1
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d0c4d0f5-15e3-481e-a0d8-af7784d80bb1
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
correlation: qa-89dc3c74-b2fc-4849-8f59-c7143fd4af6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89dc3c74-b2fc-4849-8f59-c7143fd4af6b
Content-Type: application/json

--- request body ---
{"handle":"qa-57eba1cb00fe","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89dc3c74-b2fc-4849-8f59-c7143fd4af6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89dc3c74-b2fc-4849-8f59-c7143fd4af6b"}
```
