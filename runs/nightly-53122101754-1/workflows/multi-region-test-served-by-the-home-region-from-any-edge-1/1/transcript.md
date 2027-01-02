# Transcript: Requests are served by the home region, whichever edge they arrive at [EU, us]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[1]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 405 | `qa-7d4e8053-7761-4d3d-858f-9a3bd067707f` |
| 2 | `POST /v1/auth/token` | 200 | 117 | `qa-43b30e0c-2975-4723-86da-9d83496809c5` |
| 3 | `GET /v1/accounts/me` | 200 | 58 | `qa-cc4e761e-006f-4de5-8787-70c19c231c5d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-adb66f16-dfcf-4d54-b773-22d90ab9ae96` |
| 5 | `POST /v1/auth/token` | 401 | 29 | `qa-404b086c-a629-4213-ae7f-4b94d1f640f1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7d4e8053-7761-4d3d-858f-9a3bd067707f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d4e8053-7761-4d3d-858f-9a3bd067707f
Content-Type: application/json

--- request body ---
{"handle":"qa-0585cd9a90be","displayName":"QA 0585cd9a90be","password":"****","region":"eu"}

--- response: 201 in 405 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d4e8053-7761-4d3d-858f-9a3bd067707f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-0585cd9a90be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16fff8d1-3405-4f77-9026-bd4238780daf","handle":"qa-0585cd9a90be","displayName":"QA 0585cd9a90be","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.267682107Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-43b30e0c-2975-4723-86da-9d83496809c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43b30e0c-2975-4723-86da-9d83496809c5
Content-Type: application/json

--- request body ---
{"handle":"qa-0585cd9a90be","password":"****"}

--- response: 200 in 117 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-43b30e0c-2975-4723-86da-9d83496809c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16fff8d1-3405-4f77-9026-bd4238780daf"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-cc4e761e-006f-4de5-8787-70c19c231c5d

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-cc4e761e-006f-4de5-8787-70c19c231c5d
Content-Type: application/json

--- response: 200 in 58 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc4e761e-006f-4de5-8787-70c19c231c5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: us
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16fff8d1-3405-4f77-9026-bd4238780daf","handle":"qa-0585cd9a90be","displayName":"QA 0585cd9a90be","region":"eu","role":"user","createdAt":"2027-01-01T09:55:08.267682107Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-adb66f16-dfcf-4d54-b773-22d90ab9ae96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adb66f16-dfcf-4d54-b773-22d90ab9ae96
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-adb66f16-dfcf-4d54-b773-22d90ab9ae96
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
correlation: qa-404b086c-a629-4213-ae7f-4b94d1f640f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-404b086c-a629-4213-ae7f-4b94d1f640f1
Content-Type: application/json

--- request body ---
{"handle":"qa-0585cd9a90be","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-404b086c-a629-4213-ae7f-4b94d1f640f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-404b086c-a629-4213-ae7f-4b94d1f640f1"}
```
