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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-71245282-ae74-4c01-a6ad-4013807d402d` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-dfdb8b6d-9156-4e64-9f33-29770f911b9b` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 8 | `qa-defdb4a4-1354-49b3-8442-f5d849388574` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-24dc90c6-e2bc-4545-a4c3-80e7c735a2a4` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-6ba8b465-0495-4e13-8f88-735f1ac6d31e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-71245282-ae74-4c01-a6ad-4013807d402d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71245282-ae74-4c01-a6ad-4013807d402d
Content-Type: application/json

--- request body ---
{"handle":"qa-a308349d3f70","displayName":"QA a308349d3f70","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-71245282-ae74-4c01-a6ad-4013807d402d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 7
Location: /v1/accounts/qa-a308349d3f70
X-Served-Region: eu
Content-Length: 181

{"id":"acc_940360d5-50f7-4b3d-90ee-4555e8c893f3","handle":"qa-a308349d3f70","displayName":"QA a308349d3f70","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.368805318Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dfdb8b6d-9156-4e64-9f33-29770f911b9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfdb8b6d-9156-4e64-9f33-29770f911b9b
Content-Type: application/json

--- request body ---
{"handle":"qa-a308349d3f70","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfdb8b6d-9156-4e64-9f33-29770f911b9b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_940360d5-50f7-4b3d-90ee-4555e8c893f3"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-defdb4a4-1354-49b3-8442-f5d849388574

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-defdb4a4-1354-49b3-8442-f5d849388574
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-defdb4a4-1354-49b3-8442-f5d849388574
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-defdb4a4-1354-49b3-8442-f5d849388574"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24dc90c6-e2bc-4545-a4c3-80e7c735a2a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24dc90c6-e2bc-4545-a4c3-80e7c735a2a4
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24dc90c6-e2bc-4545-a4c3-80e7c735a2a4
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
correlation: qa-6ba8b465-0495-4e13-8f88-735f1ac6d31e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ba8b465-0495-4e13-8f88-735f1ac6d31e
Content-Type: application/json

--- request body ---
{"handle":"qa-a308349d3f70","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ba8b465-0495-4e13-8f88-735f1ac6d31e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6ba8b465-0495-4e13-8f88-735f1ac6d31e"}
```
