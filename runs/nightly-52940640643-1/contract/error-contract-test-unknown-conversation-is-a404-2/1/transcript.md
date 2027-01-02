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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-f5373eff-0a9a-4634-ac27-0c263e6a983b` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-b27f79bf-648e-4b40-9bed-b7603e4c55fd` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 21 | `qa-3c8d8d8f-abd0-40b8-9c3a-ff41e4f9aa37` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-040eb97f-b3c3-472a-8090-2e5c822c0d97` |
| 5 | `POST /v1/auth/token` | 401 | 18 | `qa-6b2fc182-0261-43db-b95b-cac112c7b2f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f5373eff-0a9a-4634-ac27-0c263e6a983b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5373eff-0a9a-4634-ac27-0c263e6a983b
Content-Type: application/json

--- request body ---
{"handle":"qa-9f8fd862435b","displayName":"QA 9f8fd862435b","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5373eff-0a9a-4634-ac27-0c263e6a983b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Location: /v1/accounts/qa-9f8fd862435b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd749629-9134-49cb-9836-0f2ca78aad98","handle":"qa-9f8fd862435b","displayName":"QA 9f8fd862435b","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.190005581Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b27f79bf-648e-4b40-9bed-b7603e4c55fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b27f79bf-648e-4b40-9bed-b7603e4c55fd
Content-Type: application/json

--- request body ---
{"handle":"qa-9f8fd862435b","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b27f79bf-648e-4b40-9bed-b7603e4c55fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd749629-9134-49cb-9836-0f2ca78aad98"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-3c8d8d8f-abd0-40b8-9c3a-ff41e4f9aa37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c8d8d8f-abd0-40b8-9c3a-ff41e4f9aa37
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c8d8d8f-abd0-40b8-9c3a-ff41e4f9aa37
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-3c8d8d8f-abd0-40b8-9c3a-ff41e4f9aa37"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-040eb97f-b3c3-472a-8090-2e5c822c0d97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-040eb97f-b3c3-472a-8090-2e5c822c0d97
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-040eb97f-b3c3-472a-8090-2e5c822c0d97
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
correlation: qa-6b2fc182-0261-43db-b95b-cac112c7b2f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b2fc182-0261-43db-b95b-cac112c7b2f9
Content-Type: application/json

--- request body ---
{"handle":"qa-9f8fd862435b","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b2fc182-0261-43db-b95b-cac112c7b2f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b2fc182-0261-43db-b95b-cac112c7b2f9"}
```
