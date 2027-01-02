# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 341 | `qa-712755cb-5342-48d7-bc8a-cfdde8bbda43` |
| 2 | `POST /v1/auth/token` | 200 | 26 | `qa-e51c6426-eb06-4a42-bee0-e7b570d009b8` |
| 3 | `GET /v1/accounts/me` | error | 812 | `qa-9f516f93-93e9-4c6d-bfb9-32157caf487f` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-6bf6fce5-33c2-403f-b0f2-26ba4d5a1ee0` |
| 5 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-137dede8-ccb6-45e6-a16b-1aff9edf44d6` |
| 6 | `POST /v1/auth/token` | 401 | 4 | `qa-5075249c-b50f-4b29-a712-397a4d2cbfb0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-712755cb-5342-48d7-bc8a-cfdde8bbda43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-712755cb-5342-48d7-bc8a-cfdde8bbda43
Content-Type: application/json

--- request body ---
{"handle":"qa-5029145905a4","displayName":"QA 5029145905a4","password":"****","region":"eu"}

--- response: 201 in 341 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-712755cb-5342-48d7-bc8a-cfdde8bbda43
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
Location: /v1/accounts/qa-5029145905a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e53de4e8-b6a1-4d0c-8820-81aa4b452cac","handle":"qa-5029145905a4","displayName":"QA 5029145905a4","region":"eu","role":"user","createdAt":"2027-01-02T09:19:46.288123343Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e51c6426-eb06-4a42-bee0-e7b570d009b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e51c6426-eb06-4a42-bee0-e7b570d009b8
Content-Type: application/json

--- request body ---
{"handle":"qa-5029145905a4","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-e51c6426-eb06-4a42-bee0-e7b570d009b8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e53de4e8-b6a1-4d0c-8820-81aa4b452cac"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f516f93-93e9-4c6d-bfb9-32157caf487f

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 33e866b9-8c95-455f-87f1-db9aa1280941
X-Correlation-Id: qa-9f516f93-93e9-4c6d-bfb9-32157caf487f
Content-Type: application/json

--- response: none in 812 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6bf6fce5-33c2-403f-b0f2-26ba4d5a1ee0

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 33e866b9-8c95-455f-87f1-db9aa1280941
X-Correlation-Id: qa-6bf6fce5-33c2-403f-b0f2-26ba4d5a1ee0
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-137dede8-ccb6-45e6-a16b-1aff9edf44d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-137dede8-ccb6-45e6-a16b-1aff9edf44d6
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-137dede8-ccb6-45e6-a16b-1aff9edf44d6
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5075249c-b50f-4b29-a712-397a4d2cbfb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5075249c-b50f-4b29-a712-397a4d2cbfb0
Content-Type: application/json

--- request body ---
{"handle":"qa-5029145905a4","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 02 Jan 2027 09:19:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5075249c-b50f-4b29-a712-397a4d2cbfb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5075249c-b50f-4b29-a712-397a4d2cbfb0"}
```
