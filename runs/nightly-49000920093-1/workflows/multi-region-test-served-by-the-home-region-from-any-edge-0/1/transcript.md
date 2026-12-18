# Transcript: Requests are served by the home region, whichever edge they arrive at [IN, eu]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[0]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 460 | `qa-72cfd079-34f3-4252-a34d-cf3b707fc823` |
| 2 | `POST /v1/auth/token` | 200 | 56 | `qa-49c5464e-7847-46a9-bd44-3061394c8b3d` |
| 3 | `GET /v1/accounts/me` | 200 | 55 | `qa-1961f3dc-259d-478e-98e4-1e2ec2112690` |
| 4 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-e18aa5d7-e6f4-4198-9b6e-acfdcda4035d` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-3ce83e74-3adc-4db9-b5c8-82d62e3c7bff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-72cfd079-34f3-4252-a34d-cf3b707fc823

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72cfd079-34f3-4252-a34d-cf3b707fc823
Content-Type: application/json

--- request body ---
{"handle":"qa-29ae66d23c3f","displayName":"QA 29ae66d23c3f","password":"****","region":"in"}

--- response: 201 in 460 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-72cfd079-34f3-4252-a34d-cf3b707fc823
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
Location: /v1/accounts/qa-29ae66d23c3f
X-Served-Region: in
Content-Length: 181

{"id":"acc_62d1096f-68db-45ec-8e22-9690b8406524","handle":"qa-29ae66d23c3f","displayName":"QA 29ae66d23c3f","region":"in","role":"user","createdAt":"2026-12-12T17:00:11.866984217Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-49c5464e-7847-46a9-bd44-3061394c8b3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49c5464e-7847-46a9-bd44-3061394c8b3d
Content-Type: application/json

--- request body ---
{"handle":"qa-29ae66d23c3f","password":"****"}

--- response: 200 in 56 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-49c5464e-7847-46a9-bd44-3061394c8b3d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62d1096f-68db-45ec-8e22-9690b8406524"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1961f3dc-259d-478e-98e4-1e2ec2112690

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-1961f3dc-259d-478e-98e4-1e2ec2112690
Content-Type: application/json

--- response: 200 in 55 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-1961f3dc-259d-478e-98e4-1e2ec2112690
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: eu
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_62d1096f-68db-45ec-8e22-9690b8406524","handle":"qa-29ae66d23c3f","displayName":"QA 29ae66d23c3f","region":"in","role":"user","createdAt":"2026-12-12T17:00:11.866984217Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e18aa5d7-e6f4-4198-9b6e-acfdcda4035d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e18aa5d7-e6f4-4198-9b6e-acfdcda4035d
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e18aa5d7-e6f4-4198-9b6e-acfdcda4035d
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
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3ce83e74-3adc-4db9-b5c8-82d62e3c7bff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ce83e74-3adc-4db9-b5c8-82d62e3c7bff
Content-Type: application/json

--- request body ---
{"handle":"qa-29ae66d23c3f","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ce83e74-3adc-4db9-b5c8-82d62e3c7bff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ce83e74-3adc-4db9-b5c8-82d62e3c7bff"}
```
