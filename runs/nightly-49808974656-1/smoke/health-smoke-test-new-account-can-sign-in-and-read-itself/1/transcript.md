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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-5b393e3f-ff4e-4317-add9-78ae97718c6e` |
| 2 | `POST /v1/auth/token` | 200 | 61 | `qa-84b947e0-cc8e-44df-b959-ac6e47e0f239` |
| 3 | `GET /v1/accounts/me` | 200 | 49 | `qa-7dee976e-b9e2-4aa8-a62c-219273f1207b` |
| 4 | `GET /v1/accounts/me` | 200 | 21 | `qa-ab67c5e8-49cd-4d48-8bec-d002c0262212` |
| 5 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-20137b52-0667-47d5-83f8-96f655af3fc9` |
| 6 | `POST /v1/auth/token` | 401 | 16 | `qa-9f648778-c718-4532-9299-e1f73440da40` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5b393e3f-ff4e-4317-add9-78ae97718c6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b393e3f-ff4e-4317-add9-78ae97718c6e
Content-Type: application/json

--- request body ---
{"handle":"qa-8d355992a934","displayName":"QA 8d355992a934","password":"****","region":"eu"}

--- response: 201 in 484 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b393e3f-ff4e-4317-add9-78ae97718c6e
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
Location: /v1/accounts/qa-8d355992a934
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8239856-2b0e-496d-8412-12bb119f62cb","handle":"qa-8d355992a934","displayName":"QA 8d355992a934","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.805008116Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-84b947e0-cc8e-44df-b959-ac6e47e0f239

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84b947e0-cc8e-44df-b959-ac6e47e0f239
Content-Type: application/json

--- request body ---
{"handle":"qa-8d355992a934","password":"****"}

--- response: 200 in 61 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-84b947e0-cc8e-44df-b959-ac6e47e0f239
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8239856-2b0e-496d-8412-12bb119f62cb"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-7dee976e-b9e2-4aa8-a62c-219273f1207b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dee976e-b9e2-4aa8-a62c-219273f1207b
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dee976e-b9e2-4aa8-a62c-219273f1207b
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

{"id":"acc_a8239856-2b0e-496d-8412-12bb119f62cb","handle":"qa-8d355992a934","displayName":"QA 8d355992a934","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.805008116Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-ab67c5e8-49cd-4d48-8bec-d002c0262212

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab67c5e8-49cd-4d48-8bec-d002c0262212
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab67c5e8-49cd-4d48-8bec-d002c0262212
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

{"id":"acc_a8239856-2b0e-496d-8412-12bb119f62cb","handle":"qa-8d355992a934","displayName":"QA 8d355992a934","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.805008116Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20137b52-0667-47d5-83f8-96f655af3fc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20137b52-0667-47d5-83f8-96f655af3fc9
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20137b52-0667-47d5-83f8-96f655af3fc9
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
correlation: qa-9f648778-c718-4532-9299-e1f73440da40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f648778-c718-4532-9299-e1f73440da40
Content-Type: application/json

--- request body ---
{"handle":"qa-8d355992a934","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f648778-c718-4532-9299-e1f73440da40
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f648778-c718-4532-9299-e1f73440da40"}
```
