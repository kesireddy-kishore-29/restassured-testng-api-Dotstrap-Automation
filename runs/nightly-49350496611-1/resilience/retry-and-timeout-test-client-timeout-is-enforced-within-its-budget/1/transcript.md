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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-7cf9daae-5c02-4a92-8710-d19eaf895512` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-b022e66e-0b23-4144-8a04-d4307b677f8a` |
| 3 | `GET /v1/accounts/me` | error | 810 | `qa-9f9cfebd-7a43-4f0c-a123-ce8c4922f835` |
| 4 | `GET /v1/accounts/me` | error | 806 | `qa-3f4b764f-1e8e-4f30-8872-345bea8ed861` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-190d097d-93f2-4976-a62e-6c8d5ddd4c49` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-b37f51f2-cce8-4429-981d-acff76ce2843` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7cf9daae-5c02-4a92-8710-d19eaf895512

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cf9daae-5c02-4a92-8710-d19eaf895512
Content-Type: application/json

--- request body ---
{"handle":"qa-980bae3f8cf6","displayName":"QA 980bae3f8cf6","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cf9daae-5c02-4a92-8710-d19eaf895512
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-980bae3f8cf6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12e3d195-0522-4c59-a9ef-dd7968bc4d1f","handle":"qa-980bae3f8cf6","displayName":"QA 980bae3f8cf6","region":"eu","role":"user","createdAt":"2026-12-14T17:40:33.459282836Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b022e66e-0b23-4144-8a04-d4307b677f8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b022e66e-0b23-4144-8a04-d4307b677f8a
Content-Type: application/json

--- request body ---
{"handle":"qa-980bae3f8cf6","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b022e66e-0b23-4144-8a04-d4307b677f8a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12e3d195-0522-4c59-a9ef-dd7968bc4d1f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9f9cfebd-7a43-4f0c-a123-ce8c4922f835

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: acb59870-92d0-4850-a79e-84c8eedfaf08
X-Correlation-Id: qa-9f9cfebd-7a43-4f0c-a123-ce8c4922f835
Content-Type: application/json

--- response: none in 810 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-3f4b764f-1e8e-4f30-8872-345bea8ed861

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: acb59870-92d0-4850-a79e-84c8eedfaf08
X-Correlation-Id: qa-3f4b764f-1e8e-4f30-8872-345bea8ed861
Content-Type: application/json

--- response: none in 806 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-190d097d-93f2-4976-a62e-6c8d5ddd4c49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-190d097d-93f2-4976-a62e-6c8d5ddd4c49
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-190d097d-93f2-4976-a62e-6c8d5ddd4c49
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
correlation: qa-b37f51f2-cce8-4429-981d-acff76ce2843

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b37f51f2-cce8-4429-981d-acff76ce2843
Content-Type: application/json

--- request body ---
{"handle":"qa-980bae3f8cf6","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b37f51f2-cce8-4429-981d-acff76ce2843
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b37f51f2-cce8-4429-981d-acff76ce2843"}
```
