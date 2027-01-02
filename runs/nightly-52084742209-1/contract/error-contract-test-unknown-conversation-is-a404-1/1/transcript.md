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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-4358b816-7c7f-4bbe-8b83-72d046d2b1fa` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-3a6c5e22-b23b-48af-a905-aeb2ea2c4d11` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 20 | `qa-d0284966-7f00-43fa-a968-e9ba5b2bfeba` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1e5c2ca3-c541-4454-9609-683d53b200f2` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-a2e91531-d133-49c0-9bb9-253e87371efa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4358b816-7c7f-4bbe-8b83-72d046d2b1fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4358b816-7c7f-4bbe-8b83-72d046d2b1fa
Content-Type: application/json

--- request body ---
{"handle":"qa-1c481cebab6a","displayName":"QA 1c481cebab6a","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4358b816-7c7f-4bbe-8b83-72d046d2b1fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 8
Location: /v1/accounts/qa-1c481cebab6a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3b376e6-70f8-4e8f-9a35-3b001349f4b5","handle":"qa-1c481cebab6a","displayName":"QA 1c481cebab6a","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.952214774Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3a6c5e22-b23b-48af-a905-aeb2ea2c4d11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a6c5e22-b23b-48af-a905-aeb2ea2c4d11
Content-Type: application/json

--- request body ---
{"handle":"qa-1c481cebab6a","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a6c5e22-b23b-48af-a905-aeb2ea2c4d11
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3b376e6-70f8-4e8f-9a35-3b001349f4b5"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-d0284966-7f00-43fa-a968-e9ba5b2bfeba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0284966-7f00-43fa-a968-e9ba5b2bfeba
Content-Type: application/json

--- response: 404 in 20 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0284966-7f00-43fa-a968-e9ba5b2bfeba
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-d0284966-7f00-43fa-a968-e9ba5b2bfeba"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e5c2ca3-c541-4454-9609-683d53b200f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e5c2ca3-c541-4454-9609-683d53b200f2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e5c2ca3-c541-4454-9609-683d53b200f2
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
correlation: qa-a2e91531-d133-49c0-9bb9-253e87371efa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2e91531-d133-49c0-9bb9-253e87371efa
Content-Type: application/json

--- request body ---
{"handle":"qa-1c481cebab6a","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2e91531-d133-49c0-9bb9-253e87371efa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2e91531-d133-49c0-9bb9-253e87371efa"}
```
