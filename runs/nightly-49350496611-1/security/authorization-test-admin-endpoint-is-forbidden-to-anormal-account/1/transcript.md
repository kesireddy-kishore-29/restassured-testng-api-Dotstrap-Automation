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
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-b45dba04-d2d7-48d4-abac-f2cb8cac4103` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-6ce8d332-91a2-4641-b375-1c16024f42b1` |
| 3 | `GET /v1/admin/stats` | 403 | 19 | `qa-7d517a79-8087-468c-aef9-812fa1bc4fc7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f3cf501f-a37a-4e3d-bcba-341a871f7b1e` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-c13a57a3-f1e4-45d7-a973-feaf668140de` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b45dba04-d2d7-48d4-abac-f2cb8cac4103

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b45dba04-d2d7-48d4-abac-f2cb8cac4103
Content-Type: application/json

--- request body ---
{"handle":"qa-e7c713109185","displayName":"QA e7c713109185","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b45dba04-d2d7-48d4-abac-f2cb8cac4103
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
Location: /v1/accounts/qa-e7c713109185
X-Served-Region: eu
Content-Length: 181

{"id":"acc_02b000f1-3228-453a-b233-903883795efb","handle":"qa-e7c713109185","displayName":"QA e7c713109185","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.672033439Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6ce8d332-91a2-4641-b375-1c16024f42b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ce8d332-91a2-4641-b375-1c16024f42b1
Content-Type: application/json

--- request body ---
{"handle":"qa-e7c713109185","password":"****"}

--- response: 200 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ce8d332-91a2-4641-b375-1c16024f42b1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_02b000f1-3228-453a-b233-903883795efb"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-7d517a79-8087-468c-aef9-812fa1bc4fc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d517a79-8087-468c-aef9-812fa1bc4fc7
Content-Type: application/json

--- response: 403 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d517a79-8087-468c-aef9-812fa1bc4fc7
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-7d517a79-8087-468c-aef9-812fa1bc4fc7"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3cf501f-a37a-4e3d-bcba-341a871f7b1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3cf501f-a37a-4e3d-bcba-341a871f7b1e
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3cf501f-a37a-4e3d-bcba-341a871f7b1e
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
correlation: qa-c13a57a3-f1e4-45d7-a973-feaf668140de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13a57a3-f1e4-45d7-a973-feaf668140de
Content-Type: application/json

--- request body ---
{"handle":"qa-e7c713109185","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c13a57a3-f1e4-45d7-a973-feaf668140de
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c13a57a3-f1e4-45d7-a973-feaf668140de"}
```
