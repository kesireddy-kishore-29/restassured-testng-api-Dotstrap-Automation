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
| 1 | `POST /v1/accounts` | 201 | 403 | `qa-502c953a-b52d-418a-8495-467ba56b35a5` |
| 2 | `POST /v1/auth/token` | 200 | 82 | `qa-74007a14-8044-4d75-a8df-7348373d41a1` |
| 3 | `GET /v1/accounts/me` | 200 | 77 | `qa-f74cd3c9-498f-4b52-bc81-aa3f35020724` |
| 4 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-db42ddde-5e71-4877-9567-7e8d4b78b8db` |
| 5 | `POST /v1/auth/token` | 401 | 18 | `qa-230be1a8-1d98-4aa8-aec2-81c4b5be55f3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-502c953a-b52d-418a-8495-467ba56b35a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-502c953a-b52d-418a-8495-467ba56b35a5
Content-Type: application/json

--- request body ---
{"handle":"qa-d2ae3a6c3c97","displayName":"QA d2ae3a6c3c97","password":"****","region":"us"}

--- response: 201 in 403 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-502c953a-b52d-418a-8495-467ba56b35a5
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
Location: /v1/accounts/qa-d2ae3a6c3c97
X-Served-Region: us
Content-Length: 181

{"id":"acc_4e559be8-d2ef-4b4d-b7c5-74e43e98c90f","handle":"qa-d2ae3a6c3c97","displayName":"QA d2ae3a6c3c97","region":"us","role":"user","createdAt":"2027-01-01T09:55:08.278692747Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-74007a14-8044-4d75-a8df-7348373d41a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74007a14-8044-4d75-a8df-7348373d41a1
Content-Type: application/json

--- request body ---
{"handle":"qa-d2ae3a6c3c97","password":"****"}

--- response: 200 in 82 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-74007a14-8044-4d75-a8df-7348373d41a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e559be8-d2ef-4b4d-b7c5-74e43e98c90f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f74cd3c9-498f-4b52-bc81-aa3f35020724

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-f74cd3c9-498f-4b52-bc81-aa3f35020724
Content-Type: application/json

--- response: 200 in 77 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-f74cd3c9-498f-4b52-bc81-aa3f35020724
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

{"id":"acc_4e559be8-d2ef-4b4d-b7c5-74e43e98c90f","handle":"qa-d2ae3a6c3c97","displayName":"QA d2ae3a6c3c97","region":"us","role":"user","createdAt":"2027-01-01T09:55:08.278692747Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db42ddde-5e71-4877-9567-7e8d4b78b8db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db42ddde-5e71-4877-9567-7e8d4b78b8db
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db42ddde-5e71-4877-9567-7e8d4b78b8db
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
correlation: qa-230be1a8-1d98-4aa8-aec2-81c4b5be55f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-230be1a8-1d98-4aa8-aec2-81c4b5be55f3
Content-Type: application/json

--- request body ---
{"handle":"qa-d2ae3a6c3c97","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-230be1a8-1d98-4aa8-aec2-81c4b5be55f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-230be1a8-1d98-4aa8-aec2-81c4b5be55f3"}
```
