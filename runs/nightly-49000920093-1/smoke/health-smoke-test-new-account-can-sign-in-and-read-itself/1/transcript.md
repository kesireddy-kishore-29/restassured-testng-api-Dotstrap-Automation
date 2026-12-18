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
| 1 | `POST /v1/accounts` | 201 | 356 | `qa-9c7b7017-5ada-4e7e-a590-dd591c9daac5` |
| 2 | `POST /v1/auth/token` | 200 | 52 | `qa-92b83a50-c09d-4fb5-a037-0880854b3cd4` |
| 3 | `GET /v1/accounts/me` | 200 | 23 | `qa-1f208fd3-2925-4d88-85a0-522a4abf6502` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-63c2ec1b-733d-41e1-93a1-afdcd4f75f04` |
| 5 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-42e64c40-1028-48f4-88bc-5793ed849225` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-ccd59293-f4db-4278-82d6-9f37365ac97e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9c7b7017-5ada-4e7e-a590-dd591c9daac5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c7b7017-5ada-4e7e-a590-dd591c9daac5
Content-Type: application/json

--- request body ---
{"handle":"qa-a6ce2fd4e2b0","displayName":"QA a6ce2fd4e2b0","password":"****","region":"eu"}

--- response: 201 in 356 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c7b7017-5ada-4e7e-a590-dd591c9daac5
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
Location: /v1/accounts/qa-a6ce2fd4e2b0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_263611c7-7494-433d-afec-b5a7baa69ded","handle":"qa-a6ce2fd4e2b0","displayName":"QA a6ce2fd4e2b0","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.876609071Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-92b83a50-c09d-4fb5-a037-0880854b3cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92b83a50-c09d-4fb5-a037-0880854b3cd4
Content-Type: application/json

--- request body ---
{"handle":"qa-a6ce2fd4e2b0","password":"****"}

--- response: 200 in 52 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-92b83a50-c09d-4fb5-a037-0880854b3cd4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_263611c7-7494-433d-afec-b5a7baa69ded"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f208fd3-2925-4d88-85a0-522a4abf6502

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f208fd3-2925-4d88-85a0-522a4abf6502
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f208fd3-2925-4d88-85a0-522a4abf6502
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

{"id":"acc_263611c7-7494-433d-afec-b5a7baa69ded","handle":"qa-a6ce2fd4e2b0","displayName":"QA a6ce2fd4e2b0","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.876609071Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-63c2ec1b-733d-41e1-93a1-afdcd4f75f04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63c2ec1b-733d-41e1-93a1-afdcd4f75f04
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-63c2ec1b-733d-41e1-93a1-afdcd4f75f04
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

{"id":"acc_263611c7-7494-433d-afec-b5a7baa69ded","handle":"qa-a6ce2fd4e2b0","displayName":"QA a6ce2fd4e2b0","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.876609071Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42e64c40-1028-48f4-88bc-5793ed849225

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42e64c40-1028-48f4-88bc-5793ed849225
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42e64c40-1028-48f4-88bc-5793ed849225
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
correlation: qa-ccd59293-f4db-4278-82d6-9f37365ac97e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccd59293-f4db-4278-82d6-9f37365ac97e
Content-Type: application/json

--- request body ---
{"handle":"qa-a6ce2fd4e2b0","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccd59293-f4db-4278-82d6-9f37365ac97e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ccd59293-f4db-4278-82d6-9f37365ac97e"}
```
