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
| 1 | `POST /v1/accounts` | 201 | 291 | `qa-396ac604-9d36-4088-96af-c6aaa33e4fb0` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-0bc1929a-02ac-4e90-9fef-a5868643371b` |
| 3 | `GET /v1/accounts/me` | 200 | 35 | `qa-9be350b6-7933-47f8-a1bc-1b7c2864b0e6` |
| 4 | `GET /v1/accounts/me` | 200 | 18 | `qa-079f9b44-64e7-4a45-a9cd-a744ee913cec` |
| 5 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-86484cd8-0b4d-4681-b16d-6616de055c62` |
| 6 | `POST /v1/auth/token` | 401 | 16 | `qa-5465b663-520d-4000-ab7f-355daf9408c0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-396ac604-9d36-4088-96af-c6aaa33e4fb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-396ac604-9d36-4088-96af-c6aaa33e4fb0
Content-Type: application/json

--- request body ---
{"handle":"qa-d3b39b693873","displayName":"QA d3b39b693873","password":"****","region":"eu"}

--- response: 201 in 291 ms ---
Date: Thu, 31 Dec 2026 09:35:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-396ac604-9d36-4088-96af-c6aaa33e4fb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-d3b39b693873
X-Served-Region: eu
Content-Length: 181

{"id":"acc_74f9c94d-8f6a-4495-b1d3-899ccac0023c","handle":"qa-d3b39b693873","displayName":"QA d3b39b693873","region":"eu","role":"user","createdAt":"2026-12-31T09:35:15.839506564Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0bc1929a-02ac-4e90-9fef-a5868643371b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bc1929a-02ac-4e90-9fef-a5868643371b
Content-Type: application/json

--- request body ---
{"handle":"qa-d3b39b693873","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bc1929a-02ac-4e90-9fef-a5868643371b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_74f9c94d-8f6a-4495-b1d3-899ccac0023c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9be350b6-7933-47f8-a1bc-1b7c2864b0e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be350b6-7933-47f8-a1bc-1b7c2864b0e6
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9be350b6-7933-47f8-a1bc-1b7c2864b0e6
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

{"id":"acc_74f9c94d-8f6a-4495-b1d3-899ccac0023c","handle":"qa-d3b39b693873","displayName":"QA d3b39b693873","region":"eu","role":"user","createdAt":"2026-12-31T09:35:15.839506564Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-079f9b44-64e7-4a45-a9cd-a744ee913cec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-079f9b44-64e7-4a45-a9cd-a744ee913cec
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-079f9b44-64e7-4a45-a9cd-a744ee913cec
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

{"id":"acc_74f9c94d-8f6a-4495-b1d3-899ccac0023c","handle":"qa-d3b39b693873","displayName":"QA d3b39b693873","region":"eu","role":"user","createdAt":"2026-12-31T09:35:15.839506564Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-86484cd8-0b4d-4681-b16d-6616de055c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86484cd8-0b4d-4681-b16d-6616de055c62
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-86484cd8-0b4d-4681-b16d-6616de055c62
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
correlation: qa-5465b663-520d-4000-ab7f-355daf9408c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5465b663-520d-4000-ab7f-355daf9408c0
Content-Type: application/json

--- request body ---
{"handle":"qa-d3b39b693873","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5465b663-520d-4000-ab7f-355daf9408c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5465b663-520d-4000-ab7f-355daf9408c0"}
```
