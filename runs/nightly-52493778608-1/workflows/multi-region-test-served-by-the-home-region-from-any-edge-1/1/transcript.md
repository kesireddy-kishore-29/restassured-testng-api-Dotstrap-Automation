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
| 1 | `POST /v1/accounts` | 201 | 565 | `qa-14dc8632-5491-4056-b173-2187f9798623` |
| 2 | `POST /v1/auth/token` | 200 | 107 | `qa-7f8ed422-0ae0-4d5d-ba4a-f6946362ab2b` |
| 3 | `GET /v1/accounts/me` | 200 | 73 | `qa-4b49dd26-fe2f-428b-8db0-52762713d4fe` |
| 4 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-2d64b2fe-0f01-47b8-91c6-40b2a7a281ad` |
| 5 | `POST /v1/auth/token` | 401 | 42 | `qa-53f8806b-7cb9-4886-81d8-74484de44425` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-14dc8632-5491-4056-b173-2187f9798623

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14dc8632-5491-4056-b173-2187f9798623
Content-Type: application/json

--- request body ---
{"handle":"qa-fd70b26d5eef","displayName":"QA fd70b26d5eef","password":"****","region":"eu"}

--- response: 201 in 565 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-14dc8632-5491-4056-b173-2187f9798623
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
Location: /v1/accounts/qa-fd70b26d5eef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4624b950-ec59-445c-872d-46edb5e3cc4f","handle":"qa-fd70b26d5eef","displayName":"QA fd70b26d5eef","region":"eu","role":"user","createdAt":"2026-12-29T09:44:18.731604993Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7f8ed422-0ae0-4d5d-ba4a-f6946362ab2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f8ed422-0ae0-4d5d-ba4a-f6946362ab2b
Content-Type: application/json

--- request body ---
{"handle":"qa-fd70b26d5eef","password":"****"}

--- response: 200 in 107 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f8ed422-0ae0-4d5d-ba4a-f6946362ab2b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4624b950-ec59-445c-872d-46edb5e3cc4f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-4b49dd26-fe2f-428b-8db0-52762713d4fe

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-4b49dd26-fe2f-428b-8db0-52762713d4fe
Content-Type: application/json

--- response: 200 in 73 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b49dd26-fe2f-428b-8db0-52762713d4fe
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

{"id":"acc_4624b950-ec59-445c-872d-46edb5e3cc4f","handle":"qa-fd70b26d5eef","displayName":"QA fd70b26d5eef","region":"eu","role":"user","createdAt":"2026-12-29T09:44:18.731604993Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2d64b2fe-0f01-47b8-91c6-40b2a7a281ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d64b2fe-0f01-47b8-91c6-40b2a7a281ad
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2d64b2fe-0f01-47b8-91c6-40b2a7a281ad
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
correlation: qa-53f8806b-7cb9-4886-81d8-74484de44425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53f8806b-7cb9-4886-81d8-74484de44425
Content-Type: application/json

--- request body ---
{"handle":"qa-fd70b26d5eef","password":"****"}

--- response: 401 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53f8806b-7cb9-4886-81d8-74484de44425
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53f8806b-7cb9-4886-81d8-74484de44425"}
```
