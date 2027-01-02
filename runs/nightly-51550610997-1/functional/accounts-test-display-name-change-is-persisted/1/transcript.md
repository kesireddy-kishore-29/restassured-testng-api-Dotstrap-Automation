# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 369 | `qa-008e1121-d60d-4ecc-9515-da1f4cedebad` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-f31564e5-76a7-4405-9fa9-2e006ef46741` |
| 3 | `PATCH /v1/accounts/me` | 200 | 45 | `qa-4967b36f-e77a-4ca9-b1ad-5a811b999750` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-4470dd4c-db62-43e3-ac8b-309ca5e888a3` |
| 5 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-da6ffef8-3c8b-4a76-8f3c-15c222e49894` |
| 6 | `POST /v1/auth/token` | 401 | 22 | `qa-c8cca30e-4d0f-47c4-8254-c66e23965392` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-008e1121-d60d-4ecc-9515-da1f4cedebad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-008e1121-d60d-4ecc-9515-da1f4cedebad
Content-Type: application/json

--- request body ---
{"handle":"qa-59b243d43648","displayName":"QA 59b243d43648","password":"****","region":"eu"}

--- response: 201 in 369 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-008e1121-d60d-4ecc-9515-da1f4cedebad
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
Location: /v1/accounts/qa-59b243d43648
X-Served-Region: eu
Content-Length: 181

{"id":"acc_34ddc3b7-407a-4fdb-b040-9977d1ff36b6","handle":"qa-59b243d43648","displayName":"QA 59b243d43648","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.157168106Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f31564e5-76a7-4405-9fa9-2e006ef46741

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f31564e5-76a7-4405-9fa9-2e006ef46741
Content-Type: application/json

--- request body ---
{"handle":"qa-59b243d43648","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-f31564e5-76a7-4405-9fa9-2e006ef46741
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_34ddc3b7-407a-4fdb-b040-9977d1ff36b6"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-4967b36f-e77a-4ca9-b1ad-5a811b999750

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4967b36f-e77a-4ca9-b1ad-5a811b999750
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 45 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4967b36f-e77a-4ca9-b1ad-5a811b999750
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
Content-Length: 179

{"id":"acc_34ddc3b7-407a-4fdb-b040-9977d1ff36b6","handle":"qa-59b243d43648","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.157168106Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-4470dd4c-db62-43e3-ac8b-309ca5e888a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4470dd4c-db62-43e3-ac8b-309ca5e888a3
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-4470dd4c-db62-43e3-ac8b-309ca5e888a3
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
Content-Length: 179

{"id":"acc_34ddc3b7-407a-4fdb-b040-9977d1ff36b6","handle":"qa-59b243d43648","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.157168106Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da6ffef8-3c8b-4a76-8f3c-15c222e49894

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da6ffef8-3c8b-4a76-8f3c-15c222e49894
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da6ffef8-3c8b-4a76-8f3c-15c222e49894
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
correlation: qa-c8cca30e-4d0f-47c4-8254-c66e23965392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8cca30e-4d0f-47c4-8254-c66e23965392
Content-Type: application/json

--- request body ---
{"handle":"qa-59b243d43648","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8cca30e-4d0f-47c4-8254-c66e23965392
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c8cca30e-4d0f-47c4-8254-c66e23965392"}
```
