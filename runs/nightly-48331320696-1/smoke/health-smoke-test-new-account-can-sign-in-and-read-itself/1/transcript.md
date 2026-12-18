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
| 1 | `POST /v1/accounts` | 201 | 313 | `qa-3bf1b84d-4fda-49af-ba75-0573a09aa1c8` |
| 2 | `POST /v1/auth/token` | 200 | 60 | `qa-186b7121-8ba6-4bcd-9681-d47effd8b18c` |
| 3 | `GET /v1/accounts/me` | 200 | 26 | `qa-1df23aea-9c58-4726-8344-afe4f14ab125` |
| 4 | `GET /v1/accounts/me` | 200 | 6 | `qa-bc88aeec-9b5e-4e04-8a1b-2122df1c0f28` |
| 5 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-8832eca4-add5-4e91-83a7-883f86a798cc` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-ab974344-fd18-4770-8f30-49391f455f17` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3bf1b84d-4fda-49af-ba75-0573a09aa1c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bf1b84d-4fda-49af-ba75-0573a09aa1c8
Content-Type: application/json

--- request body ---
{"handle":"qa-40d84d16b0cc","displayName":"QA 40d84d16b0cc","password":"****","region":"eu"}

--- response: 201 in 313 ms ---
Date: Wed, 09 Dec 2026 15:03:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bf1b84d-4fda-49af-ba75-0573a09aa1c8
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
Location: /v1/accounts/qa-40d84d16b0cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b91b3431-9a2c-419d-a9aa-859fc0c051cb","handle":"qa-40d84d16b0cc","displayName":"QA 40d84d16b0cc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:17.804675313Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-186b7121-8ba6-4bcd-9681-d47effd8b18c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-186b7121-8ba6-4bcd-9681-d47effd8b18c
Content-Type: application/json

--- request body ---
{"handle":"qa-40d84d16b0cc","password":"****"}

--- response: 200 in 60 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-186b7121-8ba6-4bcd-9681-d47effd8b18c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b91b3431-9a2c-419d-a9aa-859fc0c051cb"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1df23aea-9c58-4726-8344-afe4f14ab125

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1df23aea-9c58-4726-8344-afe4f14ab125
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1df23aea-9c58-4726-8344-afe4f14ab125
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

{"id":"acc_b91b3431-9a2c-419d-a9aa-859fc0c051cb","handle":"qa-40d84d16b0cc","displayName":"QA 40d84d16b0cc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:17.804675313Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc88aeec-9b5e-4e04-8a1b-2122df1c0f28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc88aeec-9b5e-4e04-8a1b-2122df1c0f28
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc88aeec-9b5e-4e04-8a1b-2122df1c0f28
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

{"id":"acc_b91b3431-9a2c-419d-a9aa-859fc0c051cb","handle":"qa-40d84d16b0cc","displayName":"QA 40d84d16b0cc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:17.804675313Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8832eca4-add5-4e91-83a7-883f86a798cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8832eca4-add5-4e91-83a7-883f86a798cc
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8832eca4-add5-4e91-83a7-883f86a798cc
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
correlation: qa-ab974344-fd18-4770-8f30-49391f455f17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab974344-fd18-4770-8f30-49391f455f17
Content-Type: application/json

--- request body ---
{"handle":"qa-40d84d16b0cc","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab974344-fd18-4770-8f30-49391f455f17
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ab974344-fd18-4770-8f30-49391f455f17"}
```
