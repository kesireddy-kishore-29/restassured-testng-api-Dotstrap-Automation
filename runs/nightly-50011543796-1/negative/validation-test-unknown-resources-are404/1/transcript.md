# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-428cef2e-167a-4c9e-a2af-d375bbac41d3` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-65a98342-53e6-4c16-899b-3e627999bdcc` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-2a81f952-948e-4fb7-9aef-dad05f84ff4e` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 8 | `qa-614f9484-2319-4315-9367-d505775cef61` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-ca2fbac2-2ffa-450e-b89a-cc75165e3e8e` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-74b2775a-d2d4-4600-acb5-834d341569c2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-428cef2e-167a-4c9e-a2af-d375bbac41d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-428cef2e-167a-4c9e-a2af-d375bbac41d3
Content-Type: application/json

--- request body ---
{"handle":"qa-e630ce8e3272","displayName":"QA e630ce8e3272","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-428cef2e-167a-4c9e-a2af-d375bbac41d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-e630ce8e3272
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a640759-2559-46bb-92ad-0bffffb4cfbb","handle":"qa-e630ce8e3272","displayName":"QA e630ce8e3272","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.315905177Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-65a98342-53e6-4c16-899b-3e627999bdcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65a98342-53e6-4c16-899b-3e627999bdcc
Content-Type: application/json

--- request body ---
{"handle":"qa-e630ce8e3272","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-65a98342-53e6-4c16-899b-3e627999bdcc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a640759-2559-46bb-92ad-0bffffb4cfbb"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-2a81f952-948e-4fb7-9aef-dad05f84ff4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a81f952-948e-4fb7-9aef-dad05f84ff4e
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a81f952-948e-4fb7-9aef-dad05f84ff4e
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-2a81f952-948e-4fb7-9aef-dad05f84ff4e"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-614f9484-2319-4315-9367-d505775cef61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-614f9484-2319-4315-9367-d505775cef61
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-614f9484-2319-4315-9367-d505775cef61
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-614f9484-2319-4315-9367-d505775cef61"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca2fbac2-2ffa-450e-b89a-cc75165e3e8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca2fbac2-2ffa-450e-b89a-cc75165e3e8e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca2fbac2-2ffa-450e-b89a-cc75165e3e8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-74b2775a-d2d4-4600-acb5-834d341569c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74b2775a-d2d4-4600-acb5-834d341569c2
Content-Type: application/json

--- request body ---
{"handle":"qa-e630ce8e3272","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74b2775a-d2d4-4600-acb5-834d341569c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74b2775a-d2d4-4600-acb5-834d341569c2"}
```
