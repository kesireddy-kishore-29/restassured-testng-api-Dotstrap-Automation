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
| 1 | `POST /v1/accounts` | 201 | 417 | `qa-c7581e70-c2a7-4cf5-8629-e4eb51f88302` |
| 2 | `POST /v1/auth/token` | 200 | 46 | `qa-171b459c-7048-4fa1-bb1e-0d9a14f05ca8` |
| 3 | `GET /v1/accounts/me` | 200 | 59 | `qa-fe0c883a-3dbb-4a61-a463-ead250e97cda` |
| 4 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-ae7b9e46-a3dd-4852-89b3-aecc6e3a9103` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-95919f51-7693-4691-83e1-c97616d35070` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7581e70-c2a7-4cf5-8629-e4eb51f88302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7581e70-c2a7-4cf5-8629-e4eb51f88302
Content-Type: application/json

--- request body ---
{"handle":"qa-d12df3d79753","displayName":"QA d12df3d79753","password":"****","region":"eu"}

--- response: 201 in 417 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7581e70-c2a7-4cf5-8629-e4eb51f88302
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
Location: /v1/accounts/qa-d12df3d79753
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dc9fe1a4-19f2-4f81-b18c-3d41b4000cd3","handle":"qa-d12df3d79753","displayName":"QA d12df3d79753","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.944926838Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-171b459c-7048-4fa1-bb1e-0d9a14f05ca8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-171b459c-7048-4fa1-bb1e-0d9a14f05ca8
Content-Type: application/json

--- request body ---
{"handle":"qa-d12df3d79753","password":"****"}

--- response: 200 in 46 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-171b459c-7048-4fa1-bb1e-0d9a14f05ca8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dc9fe1a4-19f2-4f81-b18c-3d41b4000cd3"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-fe0c883a-3dbb-4a61-a463-ead250e97cda

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-fe0c883a-3dbb-4a61-a463-ead250e97cda
Content-Type: application/json

--- response: 200 in 59 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe0c883a-3dbb-4a61-a463-ead250e97cda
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

{"id":"acc_dc9fe1a4-19f2-4f81-b18c-3d41b4000cd3","handle":"qa-d12df3d79753","displayName":"QA d12df3d79753","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.944926838Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae7b9e46-a3dd-4852-89b3-aecc6e3a9103

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae7b9e46-a3dd-4852-89b3-aecc6e3a9103
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae7b9e46-a3dd-4852-89b3-aecc6e3a9103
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
correlation: qa-95919f51-7693-4691-83e1-c97616d35070

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95919f51-7693-4691-83e1-c97616d35070
Content-Type: application/json

--- request body ---
{"handle":"qa-d12df3d79753","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95919f51-7693-4691-83e1-c97616d35070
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-95919f51-7693-4691-83e1-c97616d35070"}
```
