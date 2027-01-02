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
| 1 | `POST /v1/accounts` | 201 | 444 | `qa-32293766-a6eb-4c46-b05c-048357582e5e` |
| 2 | `POST /v1/auth/token` | 200 | 103 | `qa-d942d5e0-6f34-4989-95f6-26f3465999ca` |
| 3 | `GET /v1/accounts/me` | 200 | 78 | `qa-f15cd43d-d62b-4649-b8de-d6a20e58111e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-34f579a0-9ef0-4d29-b18c-e7ff7585f63a` |
| 5 | `POST /v1/auth/token` | 401 | 32 | `qa-4d13bba4-d386-46dc-aed8-30cf62b66180` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-32293766-a6eb-4c46-b05c-048357582e5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32293766-a6eb-4c46-b05c-048357582e5e
Content-Type: application/json

--- request body ---
{"handle":"qa-d71dc0e09fc5","displayName":"QA d71dc0e09fc5","password":"****","region":"eu"}

--- response: 201 in 444 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-32293766-a6eb-4c46-b05c-048357582e5e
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
Location: /v1/accounts/qa-d71dc0e09fc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4ebedc3a-9e08-4ba5-bc6c-c00e6e064b91","handle":"qa-d71dc0e09fc5","displayName":"QA d71dc0e09fc5","region":"eu","role":"user","createdAt":"2026-12-31T09:35:30.892158801Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d942d5e0-6f34-4989-95f6-26f3465999ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d942d5e0-6f34-4989-95f6-26f3465999ca
Content-Type: application/json

--- request body ---
{"handle":"qa-d71dc0e09fc5","password":"****"}

--- response: 200 in 103 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d942d5e0-6f34-4989-95f6-26f3465999ca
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4ebedc3a-9e08-4ba5-bc6c-c00e6e064b91"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f15cd43d-d62b-4649-b8de-d6a20e58111e

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-f15cd43d-d62b-4649-b8de-d6a20e58111e
Content-Type: application/json

--- response: 200 in 78 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-f15cd43d-d62b-4649-b8de-d6a20e58111e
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

{"id":"acc_4ebedc3a-9e08-4ba5-bc6c-c00e6e064b91","handle":"qa-d71dc0e09fc5","displayName":"QA d71dc0e09fc5","region":"eu","role":"user","createdAt":"2026-12-31T09:35:30.892158801Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-34f579a0-9ef0-4d29-b18c-e7ff7585f63a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34f579a0-9ef0-4d29-b18c-e7ff7585f63a
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-34f579a0-9ef0-4d29-b18c-e7ff7585f63a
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
correlation: qa-4d13bba4-d386-46dc-aed8-30cf62b66180

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d13bba4-d386-46dc-aed8-30cf62b66180
Content-Type: application/json

--- request body ---
{"handle":"qa-d71dc0e09fc5","password":"****"}

--- response: 401 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d13bba4-d386-46dc-aed8-30cf62b66180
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d13bba4-d386-46dc-aed8-30cf62b66180"}
```
