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
| 1 | `POST /v1/accounts` | 201 | 550 | `qa-63a1adc9-6cd3-4f19-9720-eb7b0c320b05` |
| 2 | `POST /v1/auth/token` | 200 | 97 | `qa-6ac78ee5-a9f3-41c2-b069-4c51a8804f29` |
| 3 | `GET /v1/accounts/me` | 200 | 76 | `qa-05d3ef7b-2466-4529-a5d0-4d88e3aefd9e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-026f4dbe-9b5d-49f3-b6aa-92db65868378` |
| 5 | `POST /v1/auth/token` | 401 | 50 | `qa-1ac1255e-aa94-4c31-8311-2a27cfdf0444` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63a1adc9-6cd3-4f19-9720-eb7b0c320b05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63a1adc9-6cd3-4f19-9720-eb7b0c320b05
Content-Type: application/json

--- request body ---
{"handle":"qa-2f6d4b8c7ded","displayName":"QA 2f6d4b8c7ded","password":"****","region":"us"}

--- response: 201 in 550 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-63a1adc9-6cd3-4f19-9720-eb7b0c320b05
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
Location: /v1/accounts/qa-2f6d4b8c7ded
X-Served-Region: us
Content-Length: 181

{"id":"acc_17eeeb34-50c0-4019-acbe-ab19228f7536","handle":"qa-2f6d4b8c7ded","displayName":"QA 2f6d4b8c7ded","region":"us","role":"user","createdAt":"2026-12-29T09:44:18.728273502Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6ac78ee5-a9f3-41c2-b069-4c51a8804f29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ac78ee5-a9f3-41c2-b069-4c51a8804f29
Content-Type: application/json

--- request body ---
{"handle":"qa-2f6d4b8c7ded","password":"****"}

--- response: 200 in 97 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ac78ee5-a9f3-41c2-b069-4c51a8804f29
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_17eeeb34-50c0-4019-acbe-ab19228f7536"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-05d3ef7b-2466-4529-a5d0-4d88e3aefd9e

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-05d3ef7b-2466-4529-a5d0-4d88e3aefd9e
Content-Type: application/json

--- response: 200 in 76 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-05d3ef7b-2466-4529-a5d0-4d88e3aefd9e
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

{"id":"acc_17eeeb34-50c0-4019-acbe-ab19228f7536","handle":"qa-2f6d4b8c7ded","displayName":"QA 2f6d4b8c7ded","region":"us","role":"user","createdAt":"2026-12-29T09:44:18.728273502Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-026f4dbe-9b5d-49f3-b6aa-92db65868378

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-026f4dbe-9b5d-49f3-b6aa-92db65868378
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-026f4dbe-9b5d-49f3-b6aa-92db65868378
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
correlation: qa-1ac1255e-aa94-4c31-8311-2a27cfdf0444

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ac1255e-aa94-4c31-8311-2a27cfdf0444
Content-Type: application/json

--- request body ---
{"handle":"qa-2f6d4b8c7ded","password":"****"}

--- response: 401 in 50 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ac1255e-aa94-4c31-8311-2a27cfdf0444
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1ac1255e-aa94-4c31-8311-2a27cfdf0444"}
```
