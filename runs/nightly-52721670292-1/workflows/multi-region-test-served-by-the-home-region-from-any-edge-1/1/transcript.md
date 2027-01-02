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
| 1 | `POST /v1/accounts` | 201 | 399 | `qa-74b62227-ff8a-49d6-bb4f-f3d3acf622cf` |
| 2 | `POST /v1/auth/token` | 200 | 52 | `qa-e1150437-3f84-489e-86e5-c90a7c810a59` |
| 3 | `GET /v1/accounts/me` | 200 | 65 | `qa-9598f509-f854-4980-8c71-7fd69a000d9a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-48d1415c-adc3-4f07-839f-a535b364d1de` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-abc58a01-01aa-424c-82dd-211a99576083` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-74b62227-ff8a-49d6-bb4f-f3d3acf622cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74b62227-ff8a-49d6-bb4f-f3d3acf622cf
Content-Type: application/json

--- request body ---
{"handle":"qa-737b878e51de","displayName":"QA 737b878e51de","password":"****","region":"eu"}

--- response: 201 in 399 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-74b62227-ff8a-49d6-bb4f-f3d3acf622cf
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
Location: /v1/accounts/qa-737b878e51de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5f59587e-40c7-47f5-9e1e-afcbd0bc439a","handle":"qa-737b878e51de","displayName":"QA 737b878e51de","region":"eu","role":"user","createdAt":"2026-12-30T09:31:14.982153202Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e1150437-3f84-489e-86e5-c90a7c810a59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1150437-3f84-489e-86e5-c90a7c810a59
Content-Type: application/json

--- request body ---
{"handle":"qa-737b878e51de","password":"****"}

--- response: 200 in 52 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1150437-3f84-489e-86e5-c90a7c810a59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f59587e-40c7-47f5-9e1e-afcbd0bc439a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-9598f509-f854-4980-8c71-7fd69a000d9a

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-9598f509-f854-4980-8c71-7fd69a000d9a
Content-Type: application/json

--- response: 200 in 65 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9598f509-f854-4980-8c71-7fd69a000d9a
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

{"id":"acc_5f59587e-40c7-47f5-9e1e-afcbd0bc439a","handle":"qa-737b878e51de","displayName":"QA 737b878e51de","region":"eu","role":"user","createdAt":"2026-12-30T09:31:14.982153202Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-48d1415c-adc3-4f07-839f-a535b364d1de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48d1415c-adc3-4f07-839f-a535b364d1de
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-48d1415c-adc3-4f07-839f-a535b364d1de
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
correlation: qa-abc58a01-01aa-424c-82dd-211a99576083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abc58a01-01aa-424c-82dd-211a99576083
Content-Type: application/json

--- request body ---
{"handle":"qa-737b878e51de","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-abc58a01-01aa-424c-82dd-211a99576083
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-abc58a01-01aa-424c-82dd-211a99576083"}
```
