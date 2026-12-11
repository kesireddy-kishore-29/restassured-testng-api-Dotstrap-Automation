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
| 1 | `POST /v1/accounts` | 201 | 347 | `qa-f1a1feba-72c1-4022-9206-47edc419d65b` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-9c8e56c1-7f81-4dd4-aa69-6d497aa58e83` |
| 3 | `GET /v1/accounts/me` | 200 | 35 | `qa-59931fc3-8689-493e-a7c6-93130ef58593` |
| 4 | `GET /v1/accounts/me` | 200 | 25 | `qa-56be1e5a-802a-47d7-864a-c5be74612e6f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-c904a60f-12e4-4331-9dc2-0002fb3fe37b` |
| 6 | `POST /v1/auth/token` | 401 | 14 | `qa-44aefad5-ee23-484c-895a-56734f35c652` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f1a1feba-72c1-4022-9206-47edc419d65b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1a1feba-72c1-4022-9206-47edc419d65b
Content-Type: application/json

--- request body ---
{"handle":"qa-b97fe9f79435","displayName":"QA b97fe9f79435","password":"****","region":"eu"}

--- response: 201 in 347 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1a1feba-72c1-4022-9206-47edc419d65b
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
Location: /v1/accounts/qa-b97fe9f79435
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a703d09b-4ffe-4cc9-b79a-2e37c3ea4a75","handle":"qa-b97fe9f79435","displayName":"QA b97fe9f79435","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.510796938Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9c8e56c1-7f81-4dd4-aa69-6d497aa58e83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c8e56c1-7f81-4dd4-aa69-6d497aa58e83
Content-Type: application/json

--- request body ---
{"handle":"qa-b97fe9f79435","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c8e56c1-7f81-4dd4-aa69-6d497aa58e83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a703d09b-4ffe-4cc9-b79a-2e37c3ea4a75"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-59931fc3-8689-493e-a7c6-93130ef58593

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59931fc3-8689-493e-a7c6-93130ef58593
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-59931fc3-8689-493e-a7c6-93130ef58593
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

{"id":"acc_a703d09b-4ffe-4cc9-b79a-2e37c3ea4a75","handle":"qa-b97fe9f79435","displayName":"QA b97fe9f79435","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.510796938Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-56be1e5a-802a-47d7-864a-c5be74612e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56be1e5a-802a-47d7-864a-c5be74612e6f
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-56be1e5a-802a-47d7-864a-c5be74612e6f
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

{"id":"acc_a703d09b-4ffe-4cc9-b79a-2e37c3ea4a75","handle":"qa-b97fe9f79435","displayName":"QA b97fe9f79435","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.510796938Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c904a60f-12e4-4331-9dc2-0002fb3fe37b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c904a60f-12e4-4331-9dc2-0002fb3fe37b
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c904a60f-12e4-4331-9dc2-0002fb3fe37b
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
correlation: qa-44aefad5-ee23-484c-895a-56734f35c652

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44aefad5-ee23-484c-895a-56734f35c652
Content-Type: application/json

--- request body ---
{"handle":"qa-b97fe9f79435","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44aefad5-ee23-484c-895a-56734f35c652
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-44aefad5-ee23-484c-895a-56734f35c652"}
```
