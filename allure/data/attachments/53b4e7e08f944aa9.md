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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-f47304fc-9656-4279-b6ec-d1cb467d18d8` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-2506306a-0984-4a66-b7b9-f149eee5194f` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 6 | `qa-bb1df1e9-3a14-49b7-9dd4-83d90d057b37` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-3f41c773-3566-4065-8152-07a87ad23cd7` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-75e220bd-769b-44b9-b4ef-a951d35fcdd6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f47304fc-9656-4279-b6ec-d1cb467d18d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f47304fc-9656-4279-b6ec-d1cb467d18d8
Content-Type: application/json

--- request body ---
{"handle":"qa-c0df1ba1faad","displayName":"QA c0df1ba1faad","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f47304fc-9656-4279-b6ec-d1cb467d18d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Location: /v1/accounts/qa-c0df1ba1faad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5092748-6046-49a1-b6d0-8e78527a4506","handle":"qa-c0df1ba1faad","displayName":"QA c0df1ba1faad","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.321302082Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2506306a-0984-4a66-b7b9-f149eee5194f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2506306a-0984-4a66-b7b9-f149eee5194f
Content-Type: application/json

--- request body ---
{"handle":"qa-c0df1ba1faad","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2506306a-0984-4a66-b7b9-f149eee5194f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5092748-6046-49a1-b6d0-8e78527a4506"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-bb1df1e9-3a14-49b7-9dd4-83d90d057b37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb1df1e9-3a14-49b7-9dd4-83d90d057b37
Content-Type: application/json

--- response: 404 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb1df1e9-3a14-49b7-9dd4-83d90d057b37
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-bb1df1e9-3a14-49b7-9dd4-83d90d057b37"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3f41c773-3566-4065-8152-07a87ad23cd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f41c773-3566-4065-8152-07a87ad23cd7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3f41c773-3566-4065-8152-07a87ad23cd7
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
correlation: qa-75e220bd-769b-44b9-b4ef-a951d35fcdd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75e220bd-769b-44b9-b4ef-a951d35fcdd6
Content-Type: application/json

--- request body ---
{"handle":"qa-c0df1ba1faad","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75e220bd-769b-44b9-b4ef-a951d35fcdd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75e220bd-769b-44b9-b4ef-a951d35fcdd6"}
```
