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
| 1 | `POST /v1/accounts` | 201 | 501 | `qa-a2df5f6b-5b64-4a23-bc4a-a3b1e10e71c5` |
| 2 | `POST /v1/auth/token` | 200 | 69 | `qa-320e34d0-45f4-454b-85fd-237c2f911492` |
| 3 | `GET /v1/accounts/me` | 200 | 84 | `qa-49245b2f-6dbb-4d96-b8f9-09da840e89e9` |
| 4 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-59cb065b-1310-4771-9d22-38ae5a8f2e00` |
| 5 | `POST /v1/auth/token` | 401 | 25 | `qa-f3b87c52-374f-4f5a-9041-8db027363984` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a2df5f6b-5b64-4a23-bc4a-a3b1e10e71c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2df5f6b-5b64-4a23-bc4a-a3b1e10e71c5
Content-Type: application/json

--- request body ---
{"handle":"qa-dc528c0c65f7","displayName":"QA dc528c0c65f7","password":"****","region":"eu"}

--- response: 201 in 501 ms ---
Date: Wed, 16 Dec 2026 13:34:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2df5f6b-5b64-4a23-bc4a-a3b1e10e71c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-dc528c0c65f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_599ecd69-0947-405e-ade0-aea413e1c965","handle":"qa-dc528c0c65f7","displayName":"QA dc528c0c65f7","region":"eu","role":"user","createdAt":"2026-12-16T13:34:39.639294872Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-320e34d0-45f4-454b-85fd-237c2f911492

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-320e34d0-45f4-454b-85fd-237c2f911492
Content-Type: application/json

--- request body ---
{"handle":"qa-dc528c0c65f7","password":"****"}

--- response: 200 in 69 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-320e34d0-45f4-454b-85fd-237c2f911492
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_599ecd69-0947-405e-ade0-aea413e1c965"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-49245b2f-6dbb-4d96-b8f9-09da840e89e9

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-49245b2f-6dbb-4d96-b8f9-09da840e89e9
Content-Type: application/json

--- response: 200 in 84 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-49245b2f-6dbb-4d96-b8f9-09da840e89e9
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

{"id":"acc_599ecd69-0947-405e-ade0-aea413e1c965","handle":"qa-dc528c0c65f7","displayName":"QA dc528c0c65f7","region":"eu","role":"user","createdAt":"2026-12-16T13:34:39.639294872Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59cb065b-1310-4771-9d22-38ae5a8f2e00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59cb065b-1310-4771-9d22-38ae5a8f2e00
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59cb065b-1310-4771-9d22-38ae5a8f2e00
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
correlation: qa-f3b87c52-374f-4f5a-9041-8db027363984

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3b87c52-374f-4f5a-9041-8db027363984
Content-Type: application/json

--- request body ---
{"handle":"qa-dc528c0c65f7","password":"****"}

--- response: 401 in 25 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3b87c52-374f-4f5a-9041-8db027363984
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3b87c52-374f-4f5a-9041-8db027363984"}
```
