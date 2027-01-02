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
| 1 | `POST /v1/accounts` | 201 | 531 | `qa-53732bfe-fb92-403c-af06-fd985dce1db3` |
| 2 | `POST /v1/auth/token` | 200 | 112 | `qa-b0d93c94-0e47-4e11-b7d4-0dfad3328f2a` |
| 3 | `GET /v1/accounts/me` | 200 | 71 | `qa-fdc2c8b2-15bd-4620-9a45-834c8b2fcccb` |
| 4 | `DELETE /v1/accounts/me` | 204 | 56 | `qa-4d06b5db-1205-4760-b196-175e050a76ea` |
| 5 | `POST /v1/auth/token` | 401 | 20 | `qa-7640e1dc-5e7e-4b8d-abe1-9335829c78b2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-53732bfe-fb92-403c-af06-fd985dce1db3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53732bfe-fb92-403c-af06-fd985dce1db3
Content-Type: application/json

--- request body ---
{"handle":"qa-edf2bd97a760","displayName":"QA edf2bd97a760","password":"****","region":"eu"}

--- response: 201 in 531 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-53732bfe-fb92-403c-af06-fd985dce1db3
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
Location: /v1/accounts/qa-edf2bd97a760
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c56ae426-63b7-4ebb-8b73-799e3f12747a","handle":"qa-edf2bd97a760","displayName":"QA edf2bd97a760","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.152881046Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b0d93c94-0e47-4e11-b7d4-0dfad3328f2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0d93c94-0e47-4e11-b7d4-0dfad3328f2a
Content-Type: application/json

--- request body ---
{"handle":"qa-edf2bd97a760","password":"****"}

--- response: 200 in 112 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0d93c94-0e47-4e11-b7d4-0dfad3328f2a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c56ae426-63b7-4ebb-8b73-799e3f12747a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdc2c8b2-15bd-4620-9a45-834c8b2fcccb

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-fdc2c8b2-15bd-4620-9a45-834c8b2fcccb
Content-Type: application/json

--- response: 200 in 71 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdc2c8b2-15bd-4620-9a45-834c8b2fcccb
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

{"id":"acc_c56ae426-63b7-4ebb-8b73-799e3f12747a","handle":"qa-edf2bd97a760","displayName":"QA edf2bd97a760","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.152881046Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d06b5db-1205-4760-b196-175e050a76ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d06b5db-1205-4760-b196-175e050a76ea
Content-Type: application/json

--- response: 204 in 56 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d06b5db-1205-4760-b196-175e050a76ea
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
correlation: qa-7640e1dc-5e7e-4b8d-abe1-9335829c78b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7640e1dc-5e7e-4b8d-abe1-9335829c78b2
Content-Type: application/json

--- request body ---
{"handle":"qa-edf2bd97a760","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7640e1dc-5e7e-4b8d-abe1-9335829c78b2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7640e1dc-5e7e-4b8d-abe1-9335829c78b2"}
```
