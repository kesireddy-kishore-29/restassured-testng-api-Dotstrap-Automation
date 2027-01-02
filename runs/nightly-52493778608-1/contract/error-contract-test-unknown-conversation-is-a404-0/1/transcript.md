# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-0bff241a-2069-4ca0-8a3f-db035e384c11` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-8107599e-9e2a-4bb9-846b-a6de6e2f7ba6` |
| 3 | `GET /v1/conversations/{id}` | 404 | 11 | `qa-c477af21-b629-4b18-9822-24c1989aabe2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-4b2e4c31-c03f-44f6-a70d-85b998fa343d` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-20b0a6c7-f2ec-4e10-b869-8c6d102a1425` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0bff241a-2069-4ca0-8a3f-db035e384c11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bff241a-2069-4ca0-8a3f-db035e384c11
Content-Type: application/json

--- request body ---
{"handle":"qa-dcf3824f4d63","displayName":"QA dcf3824f4d63","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bff241a-2069-4ca0-8a3f-db035e384c11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Location: /v1/accounts/qa-dcf3824f4d63
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d7ba1cf8-ad57-4125-92aa-ce7600588859","handle":"qa-dcf3824f4d63","displayName":"QA dcf3824f4d63","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.142954463Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8107599e-9e2a-4bb9-846b-a6de6e2f7ba6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8107599e-9e2a-4bb9-846b-a6de6e2f7ba6
Content-Type: application/json

--- request body ---
{"handle":"qa-dcf3824f4d63","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8107599e-9e2a-4bb9-846b-a6de6e2f7ba6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d7ba1cf8-ad57-4125-92aa-ce7600588859"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-c477af21-b629-4b18-9822-24c1989aabe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c477af21-b629-4b18-9822-24c1989aabe2
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c477af21-b629-4b18-9822-24c1989aabe2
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-c477af21-b629-4b18-9822-24c1989aabe2"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b2e4c31-c03f-44f6-a70d-85b998fa343d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b2e4c31-c03f-44f6-a70d-85b998fa343d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b2e4c31-c03f-44f6-a70d-85b998fa343d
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
correlation: qa-20b0a6c7-f2ec-4e10-b869-8c6d102a1425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20b0a6c7-f2ec-4e10-b869-8c6d102a1425
Content-Type: application/json

--- request body ---
{"handle":"qa-dcf3824f4d63","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20b0a6c7-f2ec-4e10-b869-8c6d102a1425
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20b0a6c7-f2ec-4e10-b869-8c6d102a1425"}
```
