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
| 1 | `POST /v1/accounts` | 201 | 481 | `qa-c88a8075-70df-43be-85e6-da0185aa654e` |
| 2 | `POST /v1/auth/token` | 200 | 115 | `qa-290690cd-141c-4128-8f7f-bcdc024bedb5` |
| 3 | `GET /v1/accounts/me` | 200 | 99 | `qa-2515a12b-c058-4d4a-9aab-c5bbfbe0eb6b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-95ded9e8-a81b-4e0f-bbf4-890f0fed274e` |
| 5 | `POST /v1/auth/token` | 401 | 39 | `qa-18e0d95b-aa6c-42ab-b53c-39ac5df6d7ab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c88a8075-70df-43be-85e6-da0185aa654e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c88a8075-70df-43be-85e6-da0185aa654e
Content-Type: application/json

--- request body ---
{"handle":"qa-52888c9a87ad","displayName":"QA 52888c9a87ad","password":"****","region":"eu"}

--- response: 201 in 481 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c88a8075-70df-43be-85e6-da0185aa654e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-52888c9a87ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_61ca9111-ed2a-46b1-ac00-feedb7de0fba","handle":"qa-52888c9a87ad","displayName":"QA 52888c9a87ad","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.898535480Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-290690cd-141c-4128-8f7f-bcdc024bedb5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-290690cd-141c-4128-8f7f-bcdc024bedb5
Content-Type: application/json

--- request body ---
{"handle":"qa-52888c9a87ad","password":"****"}

--- response: 200 in 115 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-290690cd-141c-4128-8f7f-bcdc024bedb5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_61ca9111-ed2a-46b1-ac00-feedb7de0fba"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-2515a12b-c058-4d4a-9aab-c5bbfbe0eb6b

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-2515a12b-c058-4d4a-9aab-c5bbfbe0eb6b
Content-Type: application/json

--- response: 200 in 99 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-2515a12b-c058-4d4a-9aab-c5bbfbe0eb6b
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

{"id":"acc_61ca9111-ed2a-46b1-ac00-feedb7de0fba","handle":"qa-52888c9a87ad","displayName":"QA 52888c9a87ad","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.898535480Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95ded9e8-a81b-4e0f-bbf4-890f0fed274e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95ded9e8-a81b-4e0f-bbf4-890f0fed274e
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95ded9e8-a81b-4e0f-bbf4-890f0fed274e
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
correlation: qa-18e0d95b-aa6c-42ab-b53c-39ac5df6d7ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18e0d95b-aa6c-42ab-b53c-39ac5df6d7ab
Content-Type: application/json

--- request body ---
{"handle":"qa-52888c9a87ad","password":"****"}

--- response: 401 in 39 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18e0d95b-aa6c-42ab-b53c-39ac5df6d7ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18e0d95b-aa6c-42ab-b53c-39ac5df6d7ab"}
```
