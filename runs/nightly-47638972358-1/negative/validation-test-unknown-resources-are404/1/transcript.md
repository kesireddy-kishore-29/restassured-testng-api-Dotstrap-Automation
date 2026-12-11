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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-4db211bf-a506-4dd3-b324-a5bd6233c9a8` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-9cacf348-aafc-4770-b2a0-42d6245fedd4` |
| 3 | `GET /v1/conversations/{id}` | 404 | 10 | `qa-1ad35fa2-47ca-4662-b9b1-a39a2fc92493` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 11 | `qa-f500e710-dc9d-436d-a540-d8ed66025c5c` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5127509b-5a1a-4576-9ce1-2b83c66d7a67` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-6259dff4-c44d-49f6-ae6c-33ce5072ef81` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4db211bf-a506-4dd3-b324-a5bd6233c9a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db211bf-a506-4dd3-b324-a5bd6233c9a8
Content-Type: application/json

--- request body ---
{"handle":"qa-427e240a9f82","displayName":"QA 427e240a9f82","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-4db211bf-a506-4dd3-b324-a5bd6233c9a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Location: /v1/accounts/qa-427e240a9f82
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c413e609-6aa7-421f-a630-05c3ac3dbae8","handle":"qa-427e240a9f82","displayName":"QA 427e240a9f82","region":"eu","role":"user","createdAt":"2026-12-06T10:32:51.818102947Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9cacf348-aafc-4770-b2a0-42d6245fedd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cacf348-aafc-4770-b2a0-42d6245fedd4
Content-Type: application/json

--- request body ---
{"handle":"qa-427e240a9f82","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cacf348-aafc-4770-b2a0-42d6245fedd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c413e609-6aa7-421f-a630-05c3ac3dbae8"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-1ad35fa2-47ca-4662-b9b1-a39a2fc92493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ad35fa2-47ca-4662-b9b1-a39a2fc92493
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ad35fa2-47ca-4662-b9b1-a39a2fc92493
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-1ad35fa2-47ca-4662-b9b1-a39a2fc92493"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-f500e710-dc9d-436d-a540-d8ed66025c5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f500e710-dc9d-436d-a540-d8ed66025c5c
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f500e710-dc9d-436d-a540-d8ed66025c5c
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-f500e710-dc9d-436d-a540-d8ed66025c5c"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5127509b-5a1a-4576-9ce1-2b83c66d7a67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5127509b-5a1a-4576-9ce1-2b83c66d7a67
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5127509b-5a1a-4576-9ce1-2b83c66d7a67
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
correlation: qa-6259dff4-c44d-49f6-ae6c-33ce5072ef81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6259dff4-c44d-49f6-ae6c-33ce5072ef81
Content-Type: application/json

--- request body ---
{"handle":"qa-427e240a9f82","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6259dff4-c44d-49f6-ae6c-33ce5072ef81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6259dff4-c44d-49f6-ae6c-33ce5072ef81"}
```
