# Transcript: Requests are served by the home region, whichever edge they arrive at [EU, us]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[1]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 383 | `qa-dc0b1630-d5da-4738-93b5-72fcdae4f926` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-b1b56ded-4dd2-434a-9989-52314073e28c` |
| 3 | `GET /v1/accounts/me` | 200 | 51 | `qa-e4c0df26-3e48-459c-973a-c4b7fe0007f8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-396b9e54-8ed7-4327-84f0-daea57becd6f` |
| 5 | `POST /v1/auth/token` | 401 | 20 | `qa-88c210dc-7a25-4b18-bdb1-d02f6758f510` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dc0b1630-d5da-4738-93b5-72fcdae4f926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc0b1630-d5da-4738-93b5-72fcdae4f926
Content-Type: application/json

--- request body ---
{"handle":"qa-9d6e5cdb70af","displayName":"QA 9d6e5cdb70af","password":"****","region":"eu"}

--- response: 201 in 383 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc0b1630-d5da-4738-93b5-72fcdae4f926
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
Location: /v1/accounts/qa-9d6e5cdb70af
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e58ea181-7e15-4427-9b50-30c2e63d616d","handle":"qa-9d6e5cdb70af","displayName":"QA 9d6e5cdb70af","region":"eu","role":"user","createdAt":"2026-12-06T10:32:55.673235303Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b1b56ded-4dd2-434a-9989-52314073e28c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1b56ded-4dd2-434a-9989-52314073e28c
Content-Type: application/json

--- request body ---
{"handle":"qa-9d6e5cdb70af","password":"****"}

--- response: 200 in 38 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1b56ded-4dd2-434a-9989-52314073e28c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e58ea181-7e15-4427-9b50-30c2e63d616d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-e4c0df26-3e48-459c-973a-c4b7fe0007f8

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-e4c0df26-3e48-459c-973a-c4b7fe0007f8
Content-Type: application/json

--- response: 200 in 51 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4c0df26-3e48-459c-973a-c4b7fe0007f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: us
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e58ea181-7e15-4427-9b50-30c2e63d616d","handle":"qa-9d6e5cdb70af","displayName":"QA 9d6e5cdb70af","region":"eu","role":"user","createdAt":"2026-12-06T10:32:55.673235303Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-396b9e54-8ed7-4327-84f0-daea57becd6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-396b9e54-8ed7-4327-84f0-daea57becd6f
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-396b9e54-8ed7-4327-84f0-daea57becd6f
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
correlation: qa-88c210dc-7a25-4b18-bdb1-d02f6758f510

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88c210dc-7a25-4b18-bdb1-d02f6758f510
Content-Type: application/json

--- request body ---
{"handle":"qa-9d6e5cdb70af","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88c210dc-7a25-4b18-bdb1-d02f6758f510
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-88c210dc-7a25-4b18-bdb1-d02f6758f510"}
```
