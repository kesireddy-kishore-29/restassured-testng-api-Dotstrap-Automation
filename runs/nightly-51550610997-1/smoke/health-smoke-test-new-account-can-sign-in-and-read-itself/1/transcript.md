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
| 1 | `POST /v1/accounts` | 201 | 362 | `qa-905eb891-05d0-46ac-bc4a-ff233b482315` |
| 2 | `POST /v1/auth/token` | 200 | 36 | `qa-6a9ab551-a5e4-40ca-b481-698223a7bf1f` |
| 3 | `GET /v1/accounts/me` | 200 | 48 | `qa-d675d3d9-26d9-47ba-b0f4-bc0f5d421ac2` |
| 4 | `GET /v1/accounts/me` | 200 | 10 | `qa-e5ace2c5-3197-42d3-a42f-2de6b32fb6c3` |
| 5 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-b1c4f214-9500-4bd0-9145-7482c28db49b` |
| 6 | `POST /v1/auth/token` | 401 | 14 | `qa-d3c3c47e-dea4-4537-90b3-a163a551d17e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-905eb891-05d0-46ac-bc4a-ff233b482315

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-905eb891-05d0-46ac-bc4a-ff233b482315
Content-Type: application/json

--- request body ---
{"handle":"qa-cd6224306c30","displayName":"QA cd6224306c30","password":"****","region":"eu"}

--- response: 201 in 362 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-905eb891-05d0-46ac-bc4a-ff233b482315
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
Location: /v1/accounts/qa-cd6224306c30
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35fe8de8-9042-4780-899f-982a1a12eea2","handle":"qa-cd6224306c30","displayName":"QA cd6224306c30","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.926104512Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6a9ab551-a5e4-40ca-b481-698223a7bf1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a9ab551-a5e4-40ca-b481-698223a7bf1f
Content-Type: application/json

--- request body ---
{"handle":"qa-cd6224306c30","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a9ab551-a5e4-40ca-b481-698223a7bf1f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35fe8de8-9042-4780-899f-982a1a12eea2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d675d3d9-26d9-47ba-b0f4-bc0f5d421ac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d675d3d9-26d9-47ba-b0f4-bc0f5d421ac2
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d675d3d9-26d9-47ba-b0f4-bc0f5d421ac2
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

{"id":"acc_35fe8de8-9042-4780-899f-982a1a12eea2","handle":"qa-cd6224306c30","displayName":"QA cd6224306c30","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.926104512Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e5ace2c5-3197-42d3-a42f-2de6b32fb6c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5ace2c5-3197-42d3-a42f-2de6b32fb6c3
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5ace2c5-3197-42d3-a42f-2de6b32fb6c3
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

{"id":"acc_35fe8de8-9042-4780-899f-982a1a12eea2","handle":"qa-cd6224306c30","displayName":"QA cd6224306c30","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.926104512Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b1c4f214-9500-4bd0-9145-7482c28db49b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1c4f214-9500-4bd0-9145-7482c28db49b
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b1c4f214-9500-4bd0-9145-7482c28db49b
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
correlation: qa-d3c3c47e-dea4-4537-90b3-a163a551d17e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3c3c47e-dea4-4537-90b3-a163a551d17e
Content-Type: application/json

--- request body ---
{"handle":"qa-cd6224306c30","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3c3c47e-dea4-4537-90b3-a163a551d17e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3c3c47e-dea4-4537-90b3-a163a551d17e"}
```
