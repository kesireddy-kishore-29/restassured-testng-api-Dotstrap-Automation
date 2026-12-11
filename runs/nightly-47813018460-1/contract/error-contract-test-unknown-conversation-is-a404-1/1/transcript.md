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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-82d75562-e04e-452a-8f22-3cbf73d2f2f7` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-0c7df322-1230-4d50-972f-371952f20a3e` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 12 | `qa-758c38c5-bb46-4223-8c4e-582ad4c8b94e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-4cec3921-a4fa-4958-b771-4e1fcc68d500` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-abb8c55f-b7b6-4cd2-a71e-20a7012f5766` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-82d75562-e04e-452a-8f22-3cbf73d2f2f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82d75562-e04e-452a-8f22-3cbf73d2f2f7
Content-Type: application/json

--- request body ---
{"handle":"qa-51b774774b11","displayName":"QA 51b774774b11","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-82d75562-e04e-452a-8f22-3cbf73d2f2f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 5
Location: /v1/accounts/qa-51b774774b11
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4cb9860c-3e1d-40c9-a40d-52edee25fab7","handle":"qa-51b774774b11","displayName":"QA 51b774774b11","region":"eu","role":"user","createdAt":"2026-12-07T11:44:53.171626005Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0c7df322-1230-4d50-972f-371952f20a3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c7df322-1230-4d50-972f-371952f20a3e
Content-Type: application/json

--- request body ---
{"handle":"qa-51b774774b11","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c7df322-1230-4d50-972f-371952f20a3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4cb9860c-3e1d-40c9-a40d-52edee25fab7"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-758c38c5-bb46-4223-8c4e-582ad4c8b94e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-758c38c5-bb46-4223-8c4e-582ad4c8b94e
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-758c38c5-bb46-4223-8c4e-582ad4c8b94e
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-758c38c5-bb46-4223-8c4e-582ad4c8b94e"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4cec3921-a4fa-4958-b771-4e1fcc68d500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cec3921-a4fa-4958-b771-4e1fcc68d500
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4cec3921-a4fa-4958-b771-4e1fcc68d500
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
correlation: qa-abb8c55f-b7b6-4cd2-a71e-20a7012f5766

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abb8c55f-b7b6-4cd2-a71e-20a7012f5766
Content-Type: application/json

--- request body ---
{"handle":"qa-51b774774b11","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-abb8c55f-b7b6-4cd2-a71e-20a7012f5766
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-abb8c55f-b7b6-4cd2-a71e-20a7012f5766"}
```
