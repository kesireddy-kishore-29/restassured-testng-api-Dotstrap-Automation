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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-17f48eee-0cd7-4728-88be-5d9187474597` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-e29f00af-bda8-4289-93c9-075bc59e3fab` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 6 | `qa-01accd2b-b934-48ae-8a96-6c5c00dd9fbe` |
| 4 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-2206e901-d780-4652-bd38-8f838798170e` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-45682d9c-299c-4eb5-8007-cb8212e874a3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-17f48eee-0cd7-4728-88be-5d9187474597

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17f48eee-0cd7-4728-88be-5d9187474597
Content-Type: application/json

--- request body ---
{"handle":"qa-12162d3a46b0","displayName":"QA 12162d3a46b0","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-17f48eee-0cd7-4728-88be-5d9187474597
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
Location: /v1/accounts/qa-12162d3a46b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1603ee1f-2b07-47f0-881f-58c022df2d53","handle":"qa-12162d3a46b0","displayName":"QA 12162d3a46b0","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.267735831Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e29f00af-bda8-4289-93c9-075bc59e3fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e29f00af-bda8-4289-93c9-075bc59e3fab
Content-Type: application/json

--- request body ---
{"handle":"qa-12162d3a46b0","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e29f00af-bda8-4289-93c9-075bc59e3fab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1603ee1f-2b07-47f0-881f-58c022df2d53"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-01accd2b-b934-48ae-8a96-6c5c00dd9fbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01accd2b-b934-48ae-8a96-6c5c00dd9fbe
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01accd2b-b934-48ae-8a96-6c5c00dd9fbe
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-01accd2b-b934-48ae-8a96-6c5c00dd9fbe"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2206e901-d780-4652-bd38-8f838798170e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2206e901-d780-4652-bd38-8f838798170e
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2206e901-d780-4652-bd38-8f838798170e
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
correlation: qa-45682d9c-299c-4eb5-8007-cb8212e874a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45682d9c-299c-4eb5-8007-cb8212e874a3
Content-Type: application/json

--- request body ---
{"handle":"qa-12162d3a46b0","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45682d9c-299c-4eb5-8007-cb8212e874a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45682d9c-299c-4eb5-8007-cb8212e874a3"}
```
