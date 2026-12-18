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
| 1 | `POST /v1/accounts` | 201 | 286 | `qa-1f60295b-5ef1-4396-9f56-91a6a0aa5765` |
| 2 | `POST /v1/auth/token` | 200 | 37 | `qa-f1ff026d-acdb-49f0-97fe-80f6d51f4777` |
| 3 | `GET /v1/accounts/me` | 200 | 37 | `qa-45f964d5-9f46-4f21-9f36-2f21f2215a15` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-78a329ea-33cd-4617-95c3-b960752cfc4b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-29a33a0e-6296-4cae-97d9-2ea8bbf18b7f` |
| 6 | `POST /v1/auth/token` | 401 | 9 | `qa-27f7fb37-f143-41d1-92f1-7d4052892143` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1f60295b-5ef1-4396-9f56-91a6a0aa5765

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f60295b-5ef1-4396-9f56-91a6a0aa5765
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4e4639117d","displayName":"QA dd4e4639117d","password":"****","region":"eu"}

--- response: 201 in 286 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f60295b-5ef1-4396-9f56-91a6a0aa5765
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
Location: /v1/accounts/qa-dd4e4639117d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eafd4ced-3fe8-4c4f-a5b8-712c8c8e56ad","handle":"qa-dd4e4639117d","displayName":"QA dd4e4639117d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:07.471419023Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f1ff026d-acdb-49f0-97fe-80f6d51f4777

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1ff026d-acdb-49f0-97fe-80f6d51f4777
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4e4639117d","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-f1ff026d-acdb-49f0-97fe-80f6d51f4777
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eafd4ced-3fe8-4c4f-a5b8-712c8c8e56ad"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-45f964d5-9f46-4f21-9f36-2f21f2215a15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45f964d5-9f46-4f21-9f36-2f21f2215a15
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-45f964d5-9f46-4f21-9f36-2f21f2215a15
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

{"id":"acc_eafd4ced-3fe8-4c4f-a5b8-712c8c8e56ad","handle":"qa-dd4e4639117d","displayName":"QA dd4e4639117d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:07.471419023Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-78a329ea-33cd-4617-95c3-b960752cfc4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78a329ea-33cd-4617-95c3-b960752cfc4b
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-78a329ea-33cd-4617-95c3-b960752cfc4b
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

{"id":"acc_eafd4ced-3fe8-4c4f-a5b8-712c8c8e56ad","handle":"qa-dd4e4639117d","displayName":"QA dd4e4639117d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:07.471419023Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29a33a0e-6296-4cae-97d9-2ea8bbf18b7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29a33a0e-6296-4cae-97d9-2ea8bbf18b7f
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29a33a0e-6296-4cae-97d9-2ea8bbf18b7f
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
correlation: qa-27f7fb37-f143-41d1-92f1-7d4052892143

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27f7fb37-f143-41d1-92f1-7d4052892143
Content-Type: application/json

--- request body ---
{"handle":"qa-dd4e4639117d","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27f7fb37-f143-41d1-92f1-7d4052892143
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-27f7fb37-f143-41d1-92f1-7d4052892143"}
```
