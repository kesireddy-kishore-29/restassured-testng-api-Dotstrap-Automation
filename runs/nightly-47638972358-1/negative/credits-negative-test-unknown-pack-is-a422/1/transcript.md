# Transcript: An unknown credit pack is a 422 on packId

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#unknownPackIsA422` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-34ae6858-ff44-475e-bc70-2738b07423cb` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-b0212c38-dd46-4655-8753-378f5fc7487e` |
| 3 | `POST /v1/credits/purchases` | 422 | 7 | `qa-c9cfa5c1-4eda-46e4-8c89-82866c543665` |
| 4 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-736b456a-64d0-46e9-86f7-56696b236dae` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-676eb174-cc3d-41cf-b416-d7e0e2326b59` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34ae6858-ff44-475e-bc70-2738b07423cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34ae6858-ff44-475e-bc70-2738b07423cb
Content-Type: application/json

--- request body ---
{"handle":"qa-ab85c4c93918","displayName":"QA ab85c4c93918","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-34ae6858-ff44-475e-bc70-2738b07423cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-ab85c4c93918
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ea22cf3-00e5-4a28-8983-9d3a2f704621","handle":"qa-ab85c4c93918","displayName":"QA ab85c4c93918","region":"eu","role":"user","createdAt":"2026-12-06T10:32:51.938251326Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b0212c38-dd46-4655-8753-378f5fc7487e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0212c38-dd46-4655-8753-378f5fc7487e
Content-Type: application/json

--- request body ---
{"handle":"qa-ab85c4c93918","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0212c38-dd46-4655-8753-378f5fc7487e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ea22cf3-00e5-4a28-8983-9d3a2f704621"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c9cfa5c1-4eda-46e4-8c89-82866c543665

--- request headers ---
Accept: application/json
Idempotency-Key: qa-64eb2cffd3f84f5fabee44b0593a0cac
X-Correlation-Id: qa-c9cfa5c1-4eda-46e4-8c89-82866c543665
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9cfa5c1-4eda-46e4-8c89-82866c543665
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-c9cfa5c1-4eda-46e4-8c89-82866c543665","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-736b456a-64d0-46e9-86f7-56696b236dae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-736b456a-64d0-46e9-86f7-56696b236dae
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-736b456a-64d0-46e9-86f7-56696b236dae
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-676eb174-cc3d-41cf-b416-d7e0e2326b59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-676eb174-cc3d-41cf-b416-d7e0e2326b59
Content-Type: application/json

--- request body ---
{"handle":"qa-ab85c4c93918","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-676eb174-cc3d-41cf-b416-d7e0e2326b59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-676eb174-cc3d-41cf-b416-d7e0e2326b59"}
```
