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
| 1 | `POST /v1/accounts` | 201 | 451 | `qa-9caedd1d-0f7a-466d-882e-d9e0c2af6544` |
| 2 | `POST /v1/auth/token` | 200 | 53 | `qa-c1485ec9-d5f0-47f5-bec1-2c1af62e9ca2` |
| 3 | `GET /v1/accounts/me` | 200 | 48 | `qa-0d0baee1-56f5-46f8-8da1-d31ff211e15d` |
| 4 | `GET /v1/accounts/me` | 200 | 23 | `qa-647ec8f4-840b-48b3-8860-f0c28b3ff67f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-6a63446d-d4dd-4728-8ef3-2a990b975ad8` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-36acfb73-a6de-40b4-b752-c9aad2e4a70c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9caedd1d-0f7a-466d-882e-d9e0c2af6544

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9caedd1d-0f7a-466d-882e-d9e0c2af6544
Content-Type: application/json

--- request body ---
{"handle":"qa-1c87fd9eef8f","displayName":"QA 1c87fd9eef8f","password":"****","region":"eu"}

--- response: 201 in 451 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9caedd1d-0f7a-466d-882e-d9e0c2af6544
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
Location: /v1/accounts/qa-1c87fd9eef8f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6621c9f-6a58-4b5b-8e6b-cdc3504f5b5b","handle":"qa-1c87fd9eef8f","displayName":"QA 1c87fd9eef8f","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.633019184Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c1485ec9-d5f0-47f5-bec1-2c1af62e9ca2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1485ec9-d5f0-47f5-bec1-2c1af62e9ca2
Content-Type: application/json

--- request body ---
{"handle":"qa-1c87fd9eef8f","password":"****"}

--- response: 200 in 53 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1485ec9-d5f0-47f5-bec1-2c1af62e9ca2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6621c9f-6a58-4b5b-8e6b-cdc3504f5b5b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d0baee1-56f5-46f8-8da1-d31ff211e15d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d0baee1-56f5-46f8-8da1-d31ff211e15d
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d0baee1-56f5-46f8-8da1-d31ff211e15d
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

{"id":"acc_e6621c9f-6a58-4b5b-8e6b-cdc3504f5b5b","handle":"qa-1c87fd9eef8f","displayName":"QA 1c87fd9eef8f","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.633019184Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-647ec8f4-840b-48b3-8860-f0c28b3ff67f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-647ec8f4-840b-48b3-8860-f0c28b3ff67f
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-647ec8f4-840b-48b3-8860-f0c28b3ff67f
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

{"id":"acc_e6621c9f-6a58-4b5b-8e6b-cdc3504f5b5b","handle":"qa-1c87fd9eef8f","displayName":"QA 1c87fd9eef8f","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.633019184Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a63446d-d4dd-4728-8ef3-2a990b975ad8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a63446d-d4dd-4728-8ef3-2a990b975ad8
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a63446d-d4dd-4728-8ef3-2a990b975ad8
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
correlation: qa-36acfb73-a6de-40b4-b752-c9aad2e4a70c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36acfb73-a6de-40b4-b752-c9aad2e4a70c
Content-Type: application/json

--- request body ---
{"handle":"qa-1c87fd9eef8f","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36acfb73-a6de-40b4-b752-c9aad2e4a70c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36acfb73-a6de-40b4-b752-c9aad2e4a70c"}
```
