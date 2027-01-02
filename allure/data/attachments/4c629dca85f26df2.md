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
| 1 | `POST /v1/accounts` | 201 | 386 | `qa-d4b13492-475b-4faf-a759-8386472c0cdb` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-9b83c766-287a-4060-944e-e6f9d7eb92dc` |
| 3 | `GET /v1/accounts/me` | 200 | 41 | `qa-7fd1405b-9ab9-4ed6-a31e-f7eecdda3ad0` |
| 4 | `GET /v1/accounts/me` | 200 | 24 | `qa-b119f8c8-b0f5-408e-ae90-5014fe9f1ff3` |
| 5 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-623bef7f-bdc6-4a5e-afad-40a14cf28ac4` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-0d000ec3-5ae7-496a-80df-52db2169e4a2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d4b13492-475b-4faf-a759-8386472c0cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4b13492-475b-4faf-a759-8386472c0cdb
Content-Type: application/json

--- request body ---
{"handle":"qa-abcd67e5f89c","displayName":"QA abcd67e5f89c","password":"****","region":"eu"}

--- response: 201 in 386 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4b13492-475b-4faf-a759-8386472c0cdb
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
Location: /v1/accounts/qa-abcd67e5f89c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_00dcbe18-f478-44c1-a28b-8e48aad1e85c","handle":"qa-abcd67e5f89c","displayName":"QA abcd67e5f89c","region":"eu","role":"user","createdAt":"2027-01-02T09:19:37.212768119Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9b83c766-287a-4060-944e-e6f9d7eb92dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b83c766-287a-4060-944e-e6f9d7eb92dc
Content-Type: application/json

--- request body ---
{"handle":"qa-abcd67e5f89c","password":"****"}

--- response: 200 in 54 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b83c766-287a-4060-944e-e6f9d7eb92dc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00dcbe18-f478-44c1-a28b-8e48aad1e85c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-7fd1405b-9ab9-4ed6-a31e-f7eecdda3ad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fd1405b-9ab9-4ed6-a31e-f7eecdda3ad0
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fd1405b-9ab9-4ed6-a31e-f7eecdda3ad0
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

{"id":"acc_00dcbe18-f478-44c1-a28b-8e48aad1e85c","handle":"qa-abcd67e5f89c","displayName":"QA abcd67e5f89c","region":"eu","role":"user","createdAt":"2027-01-02T09:19:37.212768119Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-b119f8c8-b0f5-408e-ae90-5014fe9f1ff3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b119f8c8-b0f5-408e-ae90-5014fe9f1ff3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-b119f8c8-b0f5-408e-ae90-5014fe9f1ff3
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

{"id":"acc_00dcbe18-f478-44c1-a28b-8e48aad1e85c","handle":"qa-abcd67e5f89c","displayName":"QA abcd67e5f89c","region":"eu","role":"user","createdAt":"2027-01-02T09:19:37.212768119Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-623bef7f-bdc6-4a5e-afad-40a14cf28ac4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-623bef7f-bdc6-4a5e-afad-40a14cf28ac4
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-623bef7f-bdc6-4a5e-afad-40a14cf28ac4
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
correlation: qa-0d000ec3-5ae7-496a-80df-52db2169e4a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d000ec3-5ae7-496a-80df-52db2169e4a2
Content-Type: application/json

--- request body ---
{"handle":"qa-abcd67e5f89c","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d000ec3-5ae7-496a-80df-52db2169e4a2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d000ec3-5ae7-496a-80df-52db2169e4a2"}
```
