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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-e05c7afd-159b-46d7-b86b-6dcc15945cb8` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-d967a736-786d-4300-856d-57b7b8a339b2` |
| 3 | `GET /v1/admin/stats` | 403 | 10 | `qa-325faf8c-1503-4038-b3a7-c30d82ac0a30` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-064436b4-0890-4e43-976b-f4bbf7605d96` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-b35e25df-83c6-4875-9601-c692f0d8e43d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e05c7afd-159b-46d7-b86b-6dcc15945cb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e05c7afd-159b-46d7-b86b-6dcc15945cb8
Content-Type: application/json

--- request body ---
{"handle":"qa-2bd2e21ad47c","displayName":"QA 2bd2e21ad47c","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e05c7afd-159b-46d7-b86b-6dcc15945cb8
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
Location: /v1/accounts/qa-2bd2e21ad47c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9acaf09-d000-4a54-8679-5f59c835c7e7","handle":"qa-2bd2e21ad47c","displayName":"QA 2bd2e21ad47c","region":"eu","role":"user","createdAt":"2027-01-02T09:19:43.147508271Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d967a736-786d-4300-856d-57b7b8a339b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d967a736-786d-4300-856d-57b7b8a339b2
Content-Type: application/json

--- request body ---
{"handle":"qa-2bd2e21ad47c","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d967a736-786d-4300-856d-57b7b8a339b2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9acaf09-d000-4a54-8679-5f59c835c7e7"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-325faf8c-1503-4038-b3a7-c30d82ac0a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-325faf8c-1503-4038-b3a7-c30d82ac0a30
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-325faf8c-1503-4038-b3a7-c30d82ac0a30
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-325faf8c-1503-4038-b3a7-c30d82ac0a30"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-064436b4-0890-4e43-976b-f4bbf7605d96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-064436b4-0890-4e43-976b-f4bbf7605d96
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-064436b4-0890-4e43-976b-f4bbf7605d96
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
correlation: qa-b35e25df-83c6-4875-9601-c692f0d8e43d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b35e25df-83c6-4875-9601-c692f0d8e43d
Content-Type: application/json

--- request body ---
{"handle":"qa-2bd2e21ad47c","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b35e25df-83c6-4875-9601-c692f0d8e43d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b35e25df-83c6-4875-9601-c692f0d8e43d"}
```
