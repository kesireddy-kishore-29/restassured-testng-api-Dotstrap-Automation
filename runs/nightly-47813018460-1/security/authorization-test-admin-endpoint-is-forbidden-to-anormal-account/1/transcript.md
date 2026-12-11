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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-6c1b1b77-2f7c-4f14-97be-c5c5f07b9bec` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-8e22ba69-5905-4081-8e54-1b8a482f049c` |
| 3 | `GET /v1/admin/stats` | 403 | 24 | `qa-5be38bb8-e0e1-4e0a-9218-883a3d160677` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-fd35473f-59b4-44d3-ae27-3e232ff85b34` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-00945530-934d-46f6-86ff-94b5d3e84a6a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6c1b1b77-2f7c-4f14-97be-c5c5f07b9bec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c1b1b77-2f7c-4f14-97be-c5c5f07b9bec
Content-Type: application/json

--- request body ---
{"handle":"qa-8ac535a97659","displayName":"QA 8ac535a97659","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c1b1b77-2f7c-4f14-97be-c5c5f07b9bec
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
Location: /v1/accounts/qa-8ac535a97659
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9cc38437-41b0-41f9-a9a5-efd0acea19ba","handle":"qa-8ac535a97659","displayName":"QA 8ac535a97659","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.973373960Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8e22ba69-5905-4081-8e54-1b8a482f049c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e22ba69-5905-4081-8e54-1b8a482f049c
Content-Type: application/json

--- request body ---
{"handle":"qa-8ac535a97659","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e22ba69-5905-4081-8e54-1b8a482f049c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9cc38437-41b0-41f9-a9a5-efd0acea19ba"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-5be38bb8-e0e1-4e0a-9218-883a3d160677

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5be38bb8-e0e1-4e0a-9218-883a3d160677
Content-Type: application/json

--- response: 403 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5be38bb8-e0e1-4e0a-9218-883a3d160677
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-5be38bb8-e0e1-4e0a-9218-883a3d160677"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd35473f-59b4-44d3-ae27-3e232ff85b34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd35473f-59b4-44d3-ae27-3e232ff85b34
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd35473f-59b4-44d3-ae27-3e232ff85b34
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
correlation: qa-00945530-934d-46f6-86ff-94b5d3e84a6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00945530-934d-46f6-86ff-94b5d3e84a6a
Content-Type: application/json

--- request body ---
{"handle":"qa-8ac535a97659","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00945530-934d-46f6-86ff-94b5d3e84a6a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00945530-934d-46f6-86ff-94b5d3e84a6a"}
```
