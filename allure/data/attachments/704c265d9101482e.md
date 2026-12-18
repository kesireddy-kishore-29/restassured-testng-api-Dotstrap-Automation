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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-31429193-1aa4-418e-ba53-123913be67ce` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-85802859-75b0-4b96-bce5-c2289d8d5b43` |
| 3 | `GET /v1/conversations/{id}` | 404 | 17 | `qa-e15f44fe-930b-405c-9e2c-f0df98b232cc` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 9 | `qa-627e5679-ba0a-42c6-a1df-86aaa35daf32` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-e4c7359d-8b61-44c0-9ef1-20ebe3a0fc4d` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-d0d09891-5597-435d-9b44-0560a0a2b97d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-31429193-1aa4-418e-ba53-123913be67ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31429193-1aa4-418e-ba53-123913be67ce
Content-Type: application/json

--- request body ---
{"handle":"qa-089c34348963","displayName":"QA 089c34348963","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-31429193-1aa4-418e-ba53-123913be67ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-089c34348963
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4d11ad5c-06ff-4d3d-b3f4-a30324e6c8d5","handle":"qa-089c34348963","displayName":"QA 089c34348963","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.684478166Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-85802859-75b0-4b96-bce5-c2289d8d5b43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85802859-75b0-4b96-bce5-c2289d8d5b43
Content-Type: application/json

--- request body ---
{"handle":"qa-089c34348963","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-85802859-75b0-4b96-bce5-c2289d8d5b43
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4d11ad5c-06ff-4d3d-b3f4-a30324e6c8d5"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-e15f44fe-930b-405c-9e2c-f0df98b232cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e15f44fe-930b-405c-9e2c-f0df98b232cc
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e15f44fe-930b-405c-9e2c-f0df98b232cc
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-e15f44fe-930b-405c-9e2c-f0df98b232cc"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-627e5679-ba0a-42c6-a1df-86aaa35daf32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-627e5679-ba0a-42c6-a1df-86aaa35daf32
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-627e5679-ba0a-42c6-a1df-86aaa35daf32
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-627e5679-ba0a-42c6-a1df-86aaa35daf32"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4c7359d-8b61-44c0-9ef1-20ebe3a0fc4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4c7359d-8b61-44c0-9ef1-20ebe3a0fc4d
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4c7359d-8b61-44c0-9ef1-20ebe3a0fc4d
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
correlation: qa-d0d09891-5597-435d-9b44-0560a0a2b97d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0d09891-5597-435d-9b44-0560a0a2b97d
Content-Type: application/json

--- request body ---
{"handle":"qa-089c34348963","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0d09891-5597-435d-9b44-0560a0a2b97d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0d09891-5597-435d-9b44-0560a0a2b97d"}
```
