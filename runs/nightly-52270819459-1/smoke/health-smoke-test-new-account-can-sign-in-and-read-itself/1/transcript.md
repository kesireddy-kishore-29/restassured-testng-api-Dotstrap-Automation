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
| 1 | `POST /v1/accounts` | 201 | 382 | `qa-679f2330-9204-4665-b1e6-c01dde489cc0` |
| 2 | `POST /v1/auth/token` | 200 | 71 | `qa-6aaf28bb-0a8f-4718-b127-a73c7e8109e7` |
| 3 | `GET /v1/accounts/me` | 200 | 53 | `qa-939f2d76-eb84-4da5-b2f9-534e9bf8cb87` |
| 4 | `GET /v1/accounts/me` | 200 | 22 | `qa-5fe185f1-ed05-4560-87ca-a65598a73d75` |
| 5 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-98a02d59-13ab-4a1d-8de3-8835d8bb1735` |
| 6 | `POST /v1/auth/token` | 401 | 19 | `qa-60c46720-bc70-425c-8f4e-31a084014c96` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-679f2330-9204-4665-b1e6-c01dde489cc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-679f2330-9204-4665-b1e6-c01dde489cc0
Content-Type: application/json

--- request body ---
{"handle":"qa-93a544d47b4e","displayName":"QA 93a544d47b4e","password":"****","region":"eu"}

--- response: 201 in 382 ms ---
Date: Mon, 28 Dec 2026 09:57:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-679f2330-9204-4665-b1e6-c01dde489cc0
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
Location: /v1/accounts/qa-93a544d47b4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1da360d-4c6a-49bd-8fe6-ac3785404c75","handle":"qa-93a544d47b4e","displayName":"QA 93a544d47b4e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:21.761375757Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6aaf28bb-0a8f-4718-b127-a73c7e8109e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aaf28bb-0a8f-4718-b127-a73c7e8109e7
Content-Type: application/json

--- request body ---
{"handle":"qa-93a544d47b4e","password":"****"}

--- response: 200 in 71 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aaf28bb-0a8f-4718-b127-a73c7e8109e7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1da360d-4c6a-49bd-8fe6-ac3785404c75"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-939f2d76-eb84-4da5-b2f9-534e9bf8cb87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-939f2d76-eb84-4da5-b2f9-534e9bf8cb87
Content-Type: application/json

--- response: 200 in 53 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-939f2d76-eb84-4da5-b2f9-534e9bf8cb87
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

{"id":"acc_a1da360d-4c6a-49bd-8fe6-ac3785404c75","handle":"qa-93a544d47b4e","displayName":"QA 93a544d47b4e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:21.761375757Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5fe185f1-ed05-4560-87ca-a65598a73d75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fe185f1-ed05-4560-87ca-a65598a73d75
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fe185f1-ed05-4560-87ca-a65598a73d75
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

{"id":"acc_a1da360d-4c6a-49bd-8fe6-ac3785404c75","handle":"qa-93a544d47b4e","displayName":"QA 93a544d47b4e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:21.761375757Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-98a02d59-13ab-4a1d-8de3-8835d8bb1735

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98a02d59-13ab-4a1d-8de3-8835d8bb1735
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-98a02d59-13ab-4a1d-8de3-8835d8bb1735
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
correlation: qa-60c46720-bc70-425c-8f4e-31a084014c96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60c46720-bc70-425c-8f4e-31a084014c96
Content-Type: application/json

--- request body ---
{"handle":"qa-93a544d47b4e","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60c46720-bc70-425c-8f4e-31a084014c96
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60c46720-bc70-425c-8f4e-31a084014c96"}
```
