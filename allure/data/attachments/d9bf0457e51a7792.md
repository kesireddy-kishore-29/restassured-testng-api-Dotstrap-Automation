# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-dbada4c9-95be-4f98-b633-54396410ea4f` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-71de71ad-4073-496c-a251-fa2792392c5d` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-8d1f0b60-cc02-4d16-9b89-c55ca187e51b` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-020ae7ce-3e4f-491b-b048-4c5608da4ab8` |
| 5 | `POST /v1/auth/token` | 200 | 7 | `qa-6ff47176-bc8c-438d-8707-8e3b9e92ff0f` |
| 6 | `GET /v1/admin/stats` | 200 | 13 | `qa-87788351-fe51-4d87-8952-d1bf1c42efb4` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-f190e866-c6ce-4199-a221-0c53d19e17db` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1154ae81-b471-4ee7-8ba5-e4bc603e7996` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-585882fe-5a75-4e1d-8537-26f252d2f2fb` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-dce93d7a-5753-4850-b93b-6ba34ed562f4` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-06a3bf9a-7223-404c-8ac1-a4538c0ef92f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dbada4c9-95be-4f98-b633-54396410ea4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbada4c9-95be-4f98-b633-54396410ea4f
Content-Type: application/json

--- request body ---
{"handle":"qa-071bf0742ca0","displayName":"QA 071bf0742ca0","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbada4c9-95be-4f98-b633-54396410ea4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Location: /v1/accounts/qa-071bf0742ca0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a116d90-47c3-475d-9f18-1e2caf68628a","handle":"qa-071bf0742ca0","displayName":"QA 071bf0742ca0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.154791710Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-71de71ad-4073-496c-a251-fa2792392c5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71de71ad-4073-496c-a251-fa2792392c5d
Content-Type: application/json

--- request body ---
{"handle":"qa-bbcc313f4294","displayName":"QA bbcc313f4294","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-71de71ad-4073-496c-a251-fa2792392c5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Location: /v1/accounts/qa-bbcc313f4294
X-Served-Region: eu
Content-Length: 181

{"id":"acc_17324e75-f3a1-4de1-bcdc-9fae3cc8adb7","handle":"qa-bbcc313f4294","displayName":"QA bbcc313f4294","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.167444122Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8d1f0b60-cc02-4d16-9b89-c55ca187e51b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d1f0b60-cc02-4d16-9b89-c55ca187e51b
Content-Type: application/json

--- request body ---
{"handle":"qa-071bf0742ca0","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d1f0b60-cc02-4d16-9b89-c55ca187e51b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a116d90-47c3-475d-9f18-1e2caf68628a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-020ae7ce-3e4f-491b-b048-4c5608da4ab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-020ae7ce-3e4f-491b-b048-4c5608da4ab8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bbcc313f4294","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-020ae7ce-3e4f-491b-b048-4c5608da4ab8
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
Location: /v1/conversations/cnv_2a12eb36-e3c5-423a-ad3d-f011efc8ee84
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2a12eb36-e3c5-423a-ad3d-f011efc8ee84","subject":"Error contract","status":"open","region":"eu","participants":["qa-071bf0742ca0","qa-bbcc313f4294"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.209895071Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6ff47176-bc8c-438d-8707-8e3b9e92ff0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ff47176-bc8c-438d-8707-8e3b9e92ff0f
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ff47176-bc8c-438d-8707-8e3b9e92ff0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0efbdb28-01c6-43d7-aff9-3f4276aea733"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-87788351-fe51-4d87-8952-d1bf1c42efb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87788351-fe51-4d87-8952-d1bf1c42efb4
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-87788351-fe51-4d87-8952-d1bf1c42efb4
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
Content-Length: 47

{"accounts":10,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f190e866-c6ce-4199-a221-0c53d19e17db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f190e866-c6ce-4199-a221-0c53d19e17db
Content-Type: application/json

--- request body ---
{"handle":"qa-bbcc313f4294","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f190e866-c6ce-4199-a221-0c53d19e17db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_17324e75-f3a1-4de1-bcdc-9fae3cc8adb7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1154ae81-b471-4ee7-8ba5-e4bc603e7996

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1154ae81-b471-4ee7-8ba5-e4bc603e7996
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1154ae81-b471-4ee7-8ba5-e4bc603e7996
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
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-585882fe-5a75-4e1d-8537-26f252d2f2fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-585882fe-5a75-4e1d-8537-26f252d2f2fb
Content-Type: application/json

--- request body ---
{"handle":"qa-bbcc313f4294","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-585882fe-5a75-4e1d-8537-26f252d2f2fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-585882fe-5a75-4e1d-8537-26f252d2f2fb"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dce93d7a-5753-4850-b93b-6ba34ed562f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dce93d7a-5753-4850-b93b-6ba34ed562f4
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dce93d7a-5753-4850-b93b-6ba34ed562f4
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-06a3bf9a-7223-404c-8ac1-a4538c0ef92f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06a3bf9a-7223-404c-8ac1-a4538c0ef92f
Content-Type: application/json

--- request body ---
{"handle":"qa-071bf0742ca0","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06a3bf9a-7223-404c-8ac1-a4538c0ef92f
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06a3bf9a-7223-404c-8ac1-a4538c0ef92f"}
```
