# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 337 | `qa-a8bc38a5-e94d-4a9b-8f59-8a0b5f5e3fdb` |
| 2 | `POST /v1/auth/token` | 200 | 40 | `qa-58eddf42-b3a3-4792-be36-49f3a2030695` |
| 3 | `GET /v1/accounts/me` | 200 | 36 | `qa-9c738375-0d8b-4271-8459-4479ca8707f9` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-07341163-8765-440b-b384-d141c68ef8e3` |
| 5 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-b3a1860e-c13b-42cb-b7ab-0188cf544df7` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-5cf90fcf-a6ff-41af-9fcc-0551aaf8951c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a8bc38a5-e94d-4a9b-8f59-8a0b5f5e3fdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8bc38a5-e94d-4a9b-8f59-8a0b5f5e3fdb
Content-Type: application/json

--- request body ---
{"handle":"qa-6fd735d53b1a","displayName":"QA 6fd735d53b1a","password":"****","region":"eu"}

--- response: 201 in 337 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8bc38a5-e94d-4a9b-8f59-8a0b5f5e3fdb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-6fd735d53b1a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be0057eb-bf3a-4b88-bcdf-d9940baa5c95","handle":"qa-6fd735d53b1a","displayName":"QA 6fd735d53b1a","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.867195721Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-58eddf42-b3a3-4792-be36-49f3a2030695

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58eddf42-b3a3-4792-be36-49f3a2030695
Content-Type: application/json

--- request body ---
{"handle":"qa-6fd735d53b1a","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-58eddf42-b3a3-4792-be36-49f3a2030695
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be0057eb-bf3a-4b88-bcdf-d9940baa5c95"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9c738375-0d8b-4271-8459-4479ca8707f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c738375-0d8b-4271-8459-4479ca8707f9
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c738375-0d8b-4271-8459-4479ca8707f9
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
Content-Length: 181

{"id":"acc_be0057eb-bf3a-4b88-bcdf-d9940baa5c95","handle":"qa-6fd735d53b1a","displayName":"QA 6fd735d53b1a","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.867195721Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-07341163-8765-440b-b384-d141c68ef8e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07341163-8765-440b-b384-d141c68ef8e3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-07341163-8765-440b-b384-d141c68ef8e3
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
Content-Length: 181

{"id":"acc_be0057eb-bf3a-4b88-bcdf-d9940baa5c95","handle":"qa-6fd735d53b1a","displayName":"QA 6fd735d53b1a","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.867195721Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3a1860e-c13b-42cb-b7ab-0188cf544df7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3a1860e-c13b-42cb-b7ab-0188cf544df7
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3a1860e-c13b-42cb-b7ab-0188cf544df7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5cf90fcf-a6ff-41af-9fcc-0551aaf8951c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cf90fcf-a6ff-41af-9fcc-0551aaf8951c
Content-Type: application/json

--- request body ---
{"handle":"qa-6fd735d53b1a","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cf90fcf-a6ff-41af-9fcc-0551aaf8951c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5cf90fcf-a6ff-41af-9fcc-0551aaf8951c"}
```
