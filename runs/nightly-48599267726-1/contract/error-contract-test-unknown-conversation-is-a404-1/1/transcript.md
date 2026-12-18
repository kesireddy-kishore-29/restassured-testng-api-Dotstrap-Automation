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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-67fd143e-fefc-461c-afbb-f8ba92920022` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-269139ff-7e35-4cdd-9e47-e4be70565a61` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 9 | `qa-221a39ca-2d2e-467b-9b5d-f6f3106c4c46` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f8ecda41-0db9-451d-921a-a1bd07ea76e8` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-4aeb296b-2ac7-4a43-b126-9b35bc03843a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-67fd143e-fefc-461c-afbb-f8ba92920022

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67fd143e-fefc-461c-afbb-f8ba92920022
Content-Type: application/json

--- request body ---
{"handle":"qa-6cb219cc1d82","displayName":"QA 6cb219cc1d82","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-67fd143e-fefc-461c-afbb-f8ba92920022
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Location: /v1/accounts/qa-6cb219cc1d82
X-Served-Region: eu
Content-Length: 181

{"id":"acc_74effe92-f053-447a-bfbc-10209228f040","handle":"qa-6cb219cc1d82","displayName":"QA 6cb219cc1d82","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.357136374Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-269139ff-7e35-4cdd-9e47-e4be70565a61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-269139ff-7e35-4cdd-9e47-e4be70565a61
Content-Type: application/json

--- request body ---
{"handle":"qa-6cb219cc1d82","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-269139ff-7e35-4cdd-9e47-e4be70565a61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_74effe92-f053-447a-bfbc-10209228f040"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-221a39ca-2d2e-467b-9b5d-f6f3106c4c46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-221a39ca-2d2e-467b-9b5d-f6f3106c4c46
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-221a39ca-2d2e-467b-9b5d-f6f3106c4c46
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-221a39ca-2d2e-467b-9b5d-f6f3106c4c46"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8ecda41-0db9-451d-921a-a1bd07ea76e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8ecda41-0db9-451d-921a-a1bd07ea76e8
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8ecda41-0db9-451d-921a-a1bd07ea76e8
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
correlation: qa-4aeb296b-2ac7-4a43-b126-9b35bc03843a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aeb296b-2ac7-4a43-b126-9b35bc03843a
Content-Type: application/json

--- request body ---
{"handle":"qa-6cb219cc1d82","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4aeb296b-2ac7-4a43-b126-9b35bc03843a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4aeb296b-2ac7-4a43-b126-9b35bc03843a"}
```
