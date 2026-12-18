# Transcript: A normal account cannot use the admin endpoint

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#adminEndpointIsForbiddenToANormalAccount` |
| Features | FEAT-SEC-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-4aec1d0b-30e2-47b6-932b-61f784534e95` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-815ac04d-2d16-4cbe-a27f-b9b00bc3bb7b` |
| 3 | `GET /v1/admin/stats` | 403 | 18 | `qa-e212c8e1-bd7f-4b6d-a637-589110479c36` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-fa1c4aaf-c7ad-4281-8267-2c14af33e619` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-127b236c-63f0-49e5-8101-462c94093692` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4aec1d0b-30e2-47b6-932b-61f784534e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aec1d0b-30e2-47b6-932b-61f784534e95
Content-Type: application/json

--- request body ---
{"handle":"qa-ecfbfe96861d","displayName":"QA ecfbfe96861d","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4aec1d0b-30e2-47b6-932b-61f784534e95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-ecfbfe96861d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a4933152-03ac-4366-b606-10bce5c0cc15","handle":"qa-ecfbfe96861d","displayName":"QA ecfbfe96861d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:19.714308026Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-815ac04d-2d16-4cbe-a27f-b9b00bc3bb7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-815ac04d-2d16-4cbe-a27f-b9b00bc3bb7b
Content-Type: application/json

--- request body ---
{"handle":"qa-ecfbfe96861d","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-815ac04d-2d16-4cbe-a27f-b9b00bc3bb7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a4933152-03ac-4366-b606-10bce5c0cc15"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-e212c8e1-bd7f-4b6d-a637-589110479c36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e212c8e1-bd7f-4b6d-a637-589110479c36
Content-Type: application/json

--- response: 403 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e212c8e1-bd7f-4b6d-a637-589110479c36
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
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-e212c8e1-bd7f-4b6d-a637-589110479c36"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa1c4aaf-c7ad-4281-8267-2c14af33e619

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa1c4aaf-c7ad-4281-8267-2c14af33e619
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa1c4aaf-c7ad-4281-8267-2c14af33e619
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
correlation: qa-127b236c-63f0-49e5-8101-462c94093692

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-127b236c-63f0-49e5-8101-462c94093692
Content-Type: application/json

--- request body ---
{"handle":"qa-ecfbfe96861d","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-127b236c-63f0-49e5-8101-462c94093692
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-127b236c-63f0-49e5-8101-462c94093692"}
```
