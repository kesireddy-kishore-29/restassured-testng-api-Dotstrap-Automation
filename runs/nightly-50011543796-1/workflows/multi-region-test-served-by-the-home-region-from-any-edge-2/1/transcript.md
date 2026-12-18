# Transcript: Requests are served by the home region, whichever edge they arrive at [US, in]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[2]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 421 | `qa-70c86902-61e7-4a7b-938d-74579e356d15` |
| 2 | `POST /v1/auth/token` | 200 | 69 | `qa-6fe75feb-bf3d-424a-b34b-c1a6bc6e7491` |
| 3 | `GET /v1/accounts/me` | 200 | 73 | `qa-669bc2da-8e3a-4a0c-839a-76fcd33a2678` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-7b51bd27-ec4f-4248-b82f-8406eafaa0ab` |
| 5 | `POST /v1/auth/token` | 401 | 36 | `qa-f33d46cf-3d80-4565-9162-450a1c3185cd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-70c86902-61e7-4a7b-938d-74579e356d15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70c86902-61e7-4a7b-938d-74579e356d15
Content-Type: application/json

--- request body ---
{"handle":"qa-4ce0655b6390","displayName":"QA 4ce0655b6390","password":"****","region":"us"}

--- response: 201 in 421 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-70c86902-61e7-4a7b-938d-74579e356d15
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
Location: /v1/accounts/qa-4ce0655b6390
X-Served-Region: us
Content-Length: 181

{"id":"acc_523bd4c5-3142-474f-8fc8-817a8c5ab340","handle":"qa-4ce0655b6390","displayName":"QA 4ce0655b6390","region":"us","role":"user","createdAt":"2026-12-17T08:35:49.093568196Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6fe75feb-bf3d-424a-b34b-c1a6bc6e7491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe75feb-bf3d-424a-b34b-c1a6bc6e7491
Content-Type: application/json

--- request body ---
{"handle":"qa-4ce0655b6390","password":"****"}

--- response: 200 in 69 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe75feb-bf3d-424a-b34b-c1a6bc6e7491
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_523bd4c5-3142-474f-8fc8-817a8c5ab340"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-669bc2da-8e3a-4a0c-839a-76fcd33a2678

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-669bc2da-8e3a-4a0c-839a-76fcd33a2678
Content-Type: application/json

--- response: 200 in 73 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-669bc2da-8e3a-4a0c-839a-76fcd33a2678
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: in
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 181

{"id":"acc_523bd4c5-3142-474f-8fc8-817a8c5ab340","handle":"qa-4ce0655b6390","displayName":"QA 4ce0655b6390","region":"us","role":"user","createdAt":"2026-12-17T08:35:49.093568196Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7b51bd27-ec4f-4248-b82f-8406eafaa0ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b51bd27-ec4f-4248-b82f-8406eafaa0ab
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7b51bd27-ec4f-4248-b82f-8406eafaa0ab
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
X-Served-Region: us
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f33d46cf-3d80-4565-9162-450a1c3185cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f33d46cf-3d80-4565-9162-450a1c3185cd
Content-Type: application/json

--- request body ---
{"handle":"qa-4ce0655b6390","password":"****"}

--- response: 401 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f33d46cf-3d80-4565-9162-450a1c3185cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f33d46cf-3d80-4565-9162-450a1c3185cd"}
```
