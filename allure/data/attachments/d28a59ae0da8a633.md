# Transcript: A 503 with Retry-After is retried after the wait

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#unavailableIsRetriedAfterRetryAfter` |
| Features | FEAT-RES-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 341 | `qa-c99a4410-af0c-44ab-bbeb-a39a79b0fd0b` |
| 2 | `POST /v1/auth/token` | 200 | 55 | `qa-f0765433-84a8-4edc-a825-60152e1c8c9f` |
| 3 | `GET /v1/accounts/me` | 503 | 103 | `qa-d6d35452-2999-4849-a68a-2c10c8ebd3ae` |
| 4 | `GET /v1/accounts/me` | 200 | 3 | `qa-b4876a20-e3b5-47eb-9efd-74b304380f1b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-da59d8ae-d5a8-45b8-91bd-5b877402d2cb` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-02dd8a09-b86c-4a42-be2c-1d1797f90555` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c99a4410-af0c-44ab-bbeb-a39a79b0fd0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c99a4410-af0c-44ab-bbeb-a39a79b0fd0b
Content-Type: application/json

--- request body ---
{"handle":"qa-5130177e2ac3","displayName":"QA 5130177e2ac3","password":"****","region":"eu"}

--- response: 201 in 341 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-c99a4410-af0c-44ab-bbeb-a39a79b0fd0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-5130177e2ac3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aaefd8ff-3745-4bcf-b933-b4d8b95f97a5","handle":"qa-5130177e2ac3","displayName":"QA 5130177e2ac3","region":"eu","role":"user","createdAt":"2027-01-02T09:19:46.288879617Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f0765433-84a8-4edc-a825-60152e1c8c9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0765433-84a8-4edc-a825-60152e1c8c9f
Content-Type: application/json

--- request body ---
{"handle":"qa-5130177e2ac3","password":"****"}

--- response: 200 in 55 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0765433-84a8-4edc-a825-60152e1c8c9f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aaefd8ff-3745-4bcf-b933-b4d8b95f97a5"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d6d35452-2999-4849-a68a-2c10c8ebd3ae

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d1f2de7a-e4b2-4079-85ac-5c8924ab07dd
X-Correlation-Id: qa-d6d35452-2999-4849-a68a-2c10c8ebd3ae
Content-Type: application/json

--- response: 503 in 103 ms ---
Date: Sat, 02 Jan 2027 09:19:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6d35452-2999-4849-a68a-2c10c8ebd3ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-d6d35452-2999-4849-a68a-2c10c8ebd3ae"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-b4876a20-e3b5-47eb-9efd-74b304380f1b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d1f2de7a-e4b2-4079-85ac-5c8924ab07dd
X-Correlation-Id: qa-b4876a20-e3b5-47eb-9efd-74b304380f1b
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4876a20-e3b5-47eb-9efd-74b304380f1b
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

{"id":"acc_aaefd8ff-3745-4bcf-b933-b4d8b95f97a5","handle":"qa-5130177e2ac3","displayName":"QA 5130177e2ac3","region":"eu","role":"user","createdAt":"2027-01-02T09:19:46.288879617Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da59d8ae-d5a8-45b8-91bd-5b877402d2cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da59d8ae-d5a8-45b8-91bd-5b877402d2cb
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da59d8ae-d5a8-45b8-91bd-5b877402d2cb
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-02dd8a09-b86c-4a42-be2c-1d1797f90555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02dd8a09-b86c-4a42-be2c-1d1797f90555
Content-Type: application/json

--- request body ---
{"handle":"qa-5130177e2ac3","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 02 Jan 2027 09:19:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02dd8a09-b86c-4a42-be2c-1d1797f90555
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02dd8a09-b86c-4a42-be2c-1d1797f90555"}
```
