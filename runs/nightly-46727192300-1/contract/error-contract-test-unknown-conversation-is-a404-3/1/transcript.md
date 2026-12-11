# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-cc5e1487-23c7-46a0-9252-9915f4bd0f56` |
| 2 | `POST /v1/auth/token` | 200 | 43 | `qa-55c7eb0c-9db9-4dec-9a03-83304b488888` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 18 | `qa-64af888e-ecb7-40d6-90f5-98b5faf4bfd9` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d5b2f69e-5079-4a4a-87b8-af6599f00c45` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-82445b08-76f6-488d-809c-d3c20430089f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc5e1487-23c7-46a0-9252-9915f4bd0f56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc5e1487-23c7-46a0-9252-9915f4bd0f56
Content-Type: application/json

--- request body ---
{"handle":"qa-aa32afa9898a","displayName":"QA aa32afa9898a","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc5e1487-23c7-46a0-9252-9915f4bd0f56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 5
Location: /v1/accounts/qa-aa32afa9898a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa899e8d-dff8-486b-98c2-33dee5b73cc8","handle":"qa-aa32afa9898a","displayName":"QA aa32afa9898a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.974180095Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-55c7eb0c-9db9-4dec-9a03-83304b488888

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c7eb0c-9db9-4dec-9a03-83304b488888
Content-Type: application/json

--- request body ---
{"handle":"qa-aa32afa9898a","password":"****"}

--- response: 200 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-55c7eb0c-9db9-4dec-9a03-83304b488888
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa899e8d-dff8-486b-98c2-33dee5b73cc8"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-64af888e-ecb7-40d6-90f5-98b5faf4bfd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64af888e-ecb7-40d6-90f5-98b5faf4bfd9
Content-Type: application/json

--- response: 404 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64af888e-ecb7-40d6-90f5-98b5faf4bfd9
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-64af888e-ecb7-40d6-90f5-98b5faf4bfd9"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5b2f69e-5079-4a4a-87b8-af6599f00c45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5b2f69e-5079-4a4a-87b8-af6599f00c45
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5b2f69e-5079-4a4a-87b8-af6599f00c45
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
correlation: qa-82445b08-76f6-488d-809c-d3c20430089f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82445b08-76f6-488d-809c-d3c20430089f
Content-Type: application/json

--- request body ---
{"handle":"qa-aa32afa9898a","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82445b08-76f6-488d-809c-d3c20430089f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82445b08-76f6-488d-809c-d3c20430089f"}
```
