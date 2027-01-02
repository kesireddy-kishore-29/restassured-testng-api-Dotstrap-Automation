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
| 1 | `POST /v1/accounts` | 201 | 411 | `qa-d3460598-f770-45ab-9f53-48806106fce9` |
| 2 | `POST /v1/auth/token` | 200 | 67 | `qa-30af5bd2-6c0d-4b67-8804-04830808e549` |
| 3 | `GET /v1/accounts/me` | 200 | 46 | `qa-38d2ea8d-59f0-41d0-88d9-d785db0fbcee` |
| 4 | `GET /v1/accounts/me` | 200 | 20 | `qa-5e6576f3-36ab-4e97-a4bc-b029cb0b6944` |
| 5 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-5315cd90-5e2b-4ae0-afb9-e82f6c5ac2b9` |
| 6 | `POST /v1/auth/token` | 401 | 21 | `qa-6913ec35-dc82-45e8-8fc8-b897ebd9af75` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d3460598-f770-45ab-9f53-48806106fce9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3460598-f770-45ab-9f53-48806106fce9
Content-Type: application/json

--- request body ---
{"handle":"qa-a20beffb9d82","displayName":"QA a20beffb9d82","password":"****","region":"eu"}

--- response: 201 in 411 ms ---
Date: Wed, 30 Dec 2026 09:31:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3460598-f770-45ab-9f53-48806106fce9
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
Location: /v1/accounts/qa-a20beffb9d82
X-Served-Region: eu
Content-Length: 181

{"id":"acc_28f199d9-6c06-4f76-8b13-844951c48e23","handle":"qa-a20beffb9d82","displayName":"QA a20beffb9d82","region":"eu","role":"user","createdAt":"2026-12-30T09:31:26.839173473Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-30af5bd2-6c0d-4b67-8804-04830808e549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30af5bd2-6c0d-4b67-8804-04830808e549
Content-Type: application/json

--- request body ---
{"handle":"qa-a20beffb9d82","password":"****"}

--- response: 200 in 67 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-30af5bd2-6c0d-4b67-8804-04830808e549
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_28f199d9-6c06-4f76-8b13-844951c48e23"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-38d2ea8d-59f0-41d0-88d9-d785db0fbcee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38d2ea8d-59f0-41d0-88d9-d785db0fbcee
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-38d2ea8d-59f0-41d0-88d9-d785db0fbcee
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

{"id":"acc_28f199d9-6c06-4f76-8b13-844951c48e23","handle":"qa-a20beffb9d82","displayName":"QA a20beffb9d82","region":"eu","role":"user","createdAt":"2026-12-30T09:31:26.839173473Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5e6576f3-36ab-4e97-a4bc-b029cb0b6944

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e6576f3-36ab-4e97-a4bc-b029cb0b6944
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e6576f3-36ab-4e97-a4bc-b029cb0b6944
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

{"id":"acc_28f199d9-6c06-4f76-8b13-844951c48e23","handle":"qa-a20beffb9d82","displayName":"QA a20beffb9d82","region":"eu","role":"user","createdAt":"2026-12-30T09:31:26.839173473Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5315cd90-5e2b-4ae0-afb9-e82f6c5ac2b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5315cd90-5e2b-4ae0-afb9-e82f6c5ac2b9
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5315cd90-5e2b-4ae0-afb9-e82f6c5ac2b9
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
correlation: qa-6913ec35-dc82-45e8-8fc8-b897ebd9af75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6913ec35-dc82-45e8-8fc8-b897ebd9af75
Content-Type: application/json

--- request body ---
{"handle":"qa-a20beffb9d82","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6913ec35-dc82-45e8-8fc8-b897ebd9af75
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6913ec35-dc82-45e8-8fc8-b897ebd9af75"}
```
