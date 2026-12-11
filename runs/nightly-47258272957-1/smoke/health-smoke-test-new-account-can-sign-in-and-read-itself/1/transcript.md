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
| 1 | `POST /v1/accounts` | 201 | 339 | `qa-30a8ecd9-9f52-49a4-a262-b2d93005572c` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-aa550e6d-af76-4fe1-b258-6f29c99f136d` |
| 3 | `GET /v1/accounts/me` | 200 | 35 | `qa-27915bee-6b9c-4b4d-b2c3-b9dce5c32b3f` |
| 4 | `GET /v1/accounts/me` | 200 | 11 | `qa-7482c1b2-8cd3-47af-af65-d535fe726a3f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-443b726a-7b64-47c0-8c79-740116ac3d21` |
| 6 | `POST /v1/auth/token` | 401 | 30 | `qa-8d56883a-a0c3-4168-86ac-d1e4ed24f288` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-30a8ecd9-9f52-49a4-a262-b2d93005572c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30a8ecd9-9f52-49a4-a262-b2d93005572c
Content-Type: application/json

--- request body ---
{"handle":"qa-1e359ed1a9a7","displayName":"QA 1e359ed1a9a7","password":"****","region":"eu"}

--- response: 201 in 339 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-30a8ecd9-9f52-49a4-a262-b2d93005572c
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
Location: /v1/accounts/qa-1e359ed1a9a7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18f3c98b-4e98-4489-9559-43e98d06c239","handle":"qa-1e359ed1a9a7","displayName":"QA 1e359ed1a9a7","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.896798238Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-aa550e6d-af76-4fe1-b258-6f29c99f136d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa550e6d-af76-4fe1-b258-6f29c99f136d
Content-Type: application/json

--- request body ---
{"handle":"qa-1e359ed1a9a7","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa550e6d-af76-4fe1-b258-6f29c99f136d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18f3c98b-4e98-4489-9559-43e98d06c239"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-27915bee-6b9c-4b4d-b2c3-b9dce5c32b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27915bee-6b9c-4b4d-b2c3-b9dce5c32b3f
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-27915bee-6b9c-4b4d-b2c3-b9dce5c32b3f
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

{"id":"acc_18f3c98b-4e98-4489-9559-43e98d06c239","handle":"qa-1e359ed1a9a7","displayName":"QA 1e359ed1a9a7","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.896798238Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7482c1b2-8cd3-47af-af65-d535fe726a3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7482c1b2-8cd3-47af-af65-d535fe726a3f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7482c1b2-8cd3-47af-af65-d535fe726a3f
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

{"id":"acc_18f3c98b-4e98-4489-9559-43e98d06c239","handle":"qa-1e359ed1a9a7","displayName":"QA 1e359ed1a9a7","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.896798238Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-443b726a-7b64-47c0-8c79-740116ac3d21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-443b726a-7b64-47c0-8c79-740116ac3d21
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-443b726a-7b64-47c0-8c79-740116ac3d21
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
correlation: qa-8d56883a-a0c3-4168-86ac-d1e4ed24f288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d56883a-a0c3-4168-86ac-d1e4ed24f288
Content-Type: application/json

--- request body ---
{"handle":"qa-1e359ed1a9a7","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d56883a-a0c3-4168-86ac-d1e4ed24f288
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d56883a-a0c3-4168-86ac-d1e4ed24f288"}
```
