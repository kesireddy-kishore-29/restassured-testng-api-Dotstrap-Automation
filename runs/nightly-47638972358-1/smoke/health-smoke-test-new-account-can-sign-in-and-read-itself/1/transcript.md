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
| 1 | `POST /v1/accounts` | 201 | 273 | `qa-a6f78017-0443-443f-87ca-315936ccc85b` |
| 2 | `POST /v1/auth/token` | 200 | 51 | `qa-99960489-acb8-48a9-869c-43a79ae032e9` |
| 3 | `GET /v1/accounts/me` | 200 | 41 | `qa-29e8f1e8-09d1-4039-8e92-840f20fa7451` |
| 4 | `GET /v1/accounts/me` | 200 | 16 | `qa-7ce116ca-061a-4810-8fc1-45f1e0abff58` |
| 5 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-0ff11c3e-938d-4e5c-b970-41f3ab8fdeda` |
| 6 | `POST /v1/auth/token` | 401 | 35 | `qa-5c24b7ce-4438-4e47-8ffc-a23bf53237dc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a6f78017-0443-443f-87ca-315936ccc85b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6f78017-0443-443f-87ca-315936ccc85b
Content-Type: application/json

--- request body ---
{"handle":"qa-d9decda10265","displayName":"QA d9decda10265","password":"****","region":"eu"}

--- response: 201 in 273 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6f78017-0443-443f-87ca-315936ccc85b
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
Location: /v1/accounts/qa-d9decda10265
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bceadb39-3b43-4132-8dd7-98d637170bdf","handle":"qa-d9decda10265","displayName":"QA d9decda10265","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.657548303Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-99960489-acb8-48a9-869c-43a79ae032e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99960489-acb8-48a9-869c-43a79ae032e9
Content-Type: application/json

--- request body ---
{"handle":"qa-d9decda10265","password":"****"}

--- response: 200 in 51 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-99960489-acb8-48a9-869c-43a79ae032e9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bceadb39-3b43-4132-8dd7-98d637170bdf"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-29e8f1e8-09d1-4039-8e92-840f20fa7451

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29e8f1e8-09d1-4039-8e92-840f20fa7451
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-29e8f1e8-09d1-4039-8e92-840f20fa7451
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

{"id":"acc_bceadb39-3b43-4132-8dd7-98d637170bdf","handle":"qa-d9decda10265","displayName":"QA d9decda10265","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.657548303Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-7ce116ca-061a-4810-8fc1-45f1e0abff58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ce116ca-061a-4810-8fc1-45f1e0abff58
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ce116ca-061a-4810-8fc1-45f1e0abff58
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

{"id":"acc_bceadb39-3b43-4132-8dd7-98d637170bdf","handle":"qa-d9decda10265","displayName":"QA d9decda10265","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.657548303Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ff11c3e-938d-4e5c-b970-41f3ab8fdeda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff11c3e-938d-4e5c-b970-41f3ab8fdeda
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ff11c3e-938d-4e5c-b970-41f3ab8fdeda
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
correlation: qa-5c24b7ce-4438-4e47-8ffc-a23bf53237dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c24b7ce-4438-4e47-8ffc-a23bf53237dc
Content-Type: application/json

--- request body ---
{"handle":"qa-d9decda10265","password":"****"}

--- response: 401 in 35 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c24b7ce-4438-4e47-8ffc-a23bf53237dc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c24b7ce-4438-4e47-8ffc-a23bf53237dc"}
```
