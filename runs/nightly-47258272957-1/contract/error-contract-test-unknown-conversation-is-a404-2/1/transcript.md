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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-816c9854-387d-454e-b691-ad8befec11f6` |
| 2 | `POST /v1/auth/token` | 200 | 29 | `qa-c2ff5fed-2f9c-41a7-adb6-41c8a1c76495` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 13 | `qa-29168bb7-3305-4ac4-a39f-f482e2882111` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-b56fbf40-e796-41a6-b18a-e2b3d3d893a6` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-31dce5df-227c-4cac-9b0e-03a04c42d458` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-816c9854-387d-454e-b691-ad8befec11f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-816c9854-387d-454e-b691-ad8befec11f6
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec7187c12e5","displayName":"QA 0ec7187c12e5","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-816c9854-387d-454e-b691-ad8befec11f6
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
Location: /v1/accounts/qa-0ec7187c12e5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a30d0e3-9cc1-4f24-ab4f-c1ec762f389a","handle":"qa-0ec7187c12e5","displayName":"QA 0ec7187c12e5","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.854541118Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c2ff5fed-2f9c-41a7-adb6-41c8a1c76495

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2ff5fed-2f9c-41a7-adb6-41c8a1c76495
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec7187c12e5","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2ff5fed-2f9c-41a7-adb6-41c8a1c76495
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a30d0e3-9cc1-4f24-ab4f-c1ec762f389a"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-29168bb7-3305-4ac4-a39f-f482e2882111

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29168bb7-3305-4ac4-a39f-f482e2882111
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29168bb7-3305-4ac4-a39f-f482e2882111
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-29168bb7-3305-4ac4-a39f-f482e2882111"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b56fbf40-e796-41a6-b18a-e2b3d3d893a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b56fbf40-e796-41a6-b18a-e2b3d3d893a6
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b56fbf40-e796-41a6-b18a-e2b3d3d893a6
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
correlation: qa-31dce5df-227c-4cac-9b0e-03a04c42d458

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31dce5df-227c-4cac-9b0e-03a04c42d458
Content-Type: application/json

--- request body ---
{"handle":"qa-0ec7187c12e5","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31dce5df-227c-4cac-9b0e-03a04c42d458
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-31dce5df-227c-4cac-9b0e-03a04c42d458"}
```
