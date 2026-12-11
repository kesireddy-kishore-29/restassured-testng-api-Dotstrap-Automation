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
| 1 | `POST /v1/accounts` | 201 | 483 | `qa-d29055f7-c423-4ddc-bad4-ae21026ea5cd` |
| 2 | `POST /v1/auth/token` | 200 | 81 | `qa-bed9eb0b-b851-4201-b3ee-396f2f4b2da8` |
| 3 | `GET /v1/accounts/me` | 200 | 52 | `qa-5656992c-906f-4ed5-b128-77823d55801f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-77c3f426-201d-4131-8abd-e0543bc5c740` |
| 5 | `POST /v1/auth/token` | 401 | 49 | `qa-d537dbea-0fda-487b-aee6-f4d438e62f70` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d29055f7-c423-4ddc-bad4-ae21026ea5cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d29055f7-c423-4ddc-bad4-ae21026ea5cd
Content-Type: application/json

--- request body ---
{"handle":"qa-79fad0be5442","displayName":"QA 79fad0be5442","password":"****","region":"eu"}

--- response: 201 in 483 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-d29055f7-c423-4ddc-bad4-ae21026ea5cd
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
Location: /v1/accounts/qa-79fad0be5442
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c008f673-659d-4824-99cd-71a594848a94","handle":"qa-79fad0be5442","displayName":"QA 79fad0be5442","region":"eu","role":"user","createdAt":"2026-12-10T16:58:16.506008292Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bed9eb0b-b851-4201-b3ee-396f2f4b2da8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bed9eb0b-b851-4201-b3ee-396f2f4b2da8
Content-Type: application/json

--- request body ---
{"handle":"qa-79fad0be5442","password":"****"}

--- response: 200 in 81 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bed9eb0b-b851-4201-b3ee-396f2f4b2da8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c008f673-659d-4824-99cd-71a594848a94"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-5656992c-906f-4ed5-b128-77823d55801f

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-5656992c-906f-4ed5-b128-77823d55801f
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5656992c-906f-4ed5-b128-77823d55801f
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

{"id":"acc_c008f673-659d-4824-99cd-71a594848a94","handle":"qa-79fad0be5442","displayName":"QA 79fad0be5442","region":"eu","role":"user","createdAt":"2026-12-10T16:58:16.506008292Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-77c3f426-201d-4131-8abd-e0543bc5c740

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77c3f426-201d-4131-8abd-e0543bc5c740
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-77c3f426-201d-4131-8abd-e0543bc5c740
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
correlation: qa-d537dbea-0fda-487b-aee6-f4d438e62f70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d537dbea-0fda-487b-aee6-f4d438e62f70
Content-Type: application/json

--- request body ---
{"handle":"qa-79fad0be5442","password":"****"}

--- response: 401 in 49 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d537dbea-0fda-487b-aee6-f4d438e62f70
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d537dbea-0fda-487b-aee6-f4d438e62f70"}
```
