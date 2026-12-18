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
| 1 | `POST /v1/accounts` | 201 | 459 | `qa-0ff62ec8-a092-44af-9aa5-25ef91757958` |
| 2 | `POST /v1/auth/token` | 200 | 67 | `qa-82300f5e-831f-4711-a6a9-ea2f365de4ee` |
| 3 | `GET /v1/accounts/me` | 200 | 69 | `qa-05cb772b-b0dd-4f05-a909-aecdcfdaded0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-42e194ce-477b-465b-a056-da619fea08a7` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-b64e9b4f-c14a-4a1b-a921-c8a0889e9b2d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0ff62ec8-a092-44af-9aa5-25ef91757958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ff62ec8-a092-44af-9aa5-25ef91757958
Content-Type: application/json

--- request body ---
{"handle":"qa-c55f2d53a4c0","displayName":"QA c55f2d53a4c0","password":"****","region":"us"}

--- response: 201 in 459 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ff62ec8-a092-44af-9aa5-25ef91757958
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-c55f2d53a4c0
X-Served-Region: us
Content-Length: 181

{"id":"acc_c71f1515-6f3e-4339-9ca2-bef239d95de4","handle":"qa-c55f2d53a4c0","displayName":"QA c55f2d53a4c0","region":"us","role":"user","createdAt":"2026-12-12T17:00:11.894670263Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-82300f5e-831f-4711-a6a9-ea2f365de4ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82300f5e-831f-4711-a6a9-ea2f365de4ee
Content-Type: application/json

--- request body ---
{"handle":"qa-c55f2d53a4c0","password":"****"}

--- response: 200 in 67 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-82300f5e-831f-4711-a6a9-ea2f365de4ee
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c71f1515-6f3e-4339-9ca2-bef239d95de4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-05cb772b-b0dd-4f05-a909-aecdcfdaded0

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-05cb772b-b0dd-4f05-a909-aecdcfdaded0
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-05cb772b-b0dd-4f05-a909-aecdcfdaded0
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

{"id":"acc_c71f1515-6f3e-4339-9ca2-bef239d95de4","handle":"qa-c55f2d53a4c0","displayName":"QA c55f2d53a4c0","region":"us","role":"user","createdAt":"2026-12-12T17:00:11.894670263Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42e194ce-477b-465b-a056-da619fea08a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42e194ce-477b-465b-a056-da619fea08a7
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42e194ce-477b-465b-a056-da619fea08a7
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
correlation: qa-b64e9b4f-c14a-4a1b-a921-c8a0889e9b2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b64e9b4f-c14a-4a1b-a921-c8a0889e9b2d
Content-Type: application/json

--- request body ---
{"handle":"qa-c55f2d53a4c0","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b64e9b4f-c14a-4a1b-a921-c8a0889e9b2d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b64e9b4f-c14a-4a1b-a921-c8a0889e9b2d"}
```
