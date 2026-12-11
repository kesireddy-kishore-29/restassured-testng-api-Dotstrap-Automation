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
| 1 | `POST /v1/accounts` | 201 | 342 | `qa-72e88ef1-1ed1-41fd-b09c-6c5d45f459cc` |
| 2 | `POST /v1/auth/token` | 200 | 56 | `qa-974e7530-24f7-4df2-a615-6bc0b0c60f16` |
| 3 | `GET /v1/accounts/me` | 200 | 61 | `qa-ed0d8959-21f6-4e95-90c2-fbc7faec8442` |
| 4 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-798688d4-28d6-48c5-89d9-8416cdc1f17f` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-91eab8c2-c1d0-4693-a02e-6e17f5bab251` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-72e88ef1-1ed1-41fd-b09c-6c5d45f459cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72e88ef1-1ed1-41fd-b09c-6c5d45f459cc
Content-Type: application/json

--- request body ---
{"handle":"qa-50bdfe962121","displayName":"QA 50bdfe962121","password":"****","region":"us"}

--- response: 201 in 342 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-72e88ef1-1ed1-41fd-b09c-6c5d45f459cc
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
Location: /v1/accounts/qa-50bdfe962121
X-Served-Region: us
Content-Length: 181

{"id":"acc_9692d191-a2dc-4b43-af22-ecfaf9e60e51","handle":"qa-50bdfe962121","displayName":"QA 50bdfe962121","region":"us","role":"user","createdAt":"2026-12-01T19:31:32.613526614Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-974e7530-24f7-4df2-a615-6bc0b0c60f16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-974e7530-24f7-4df2-a615-6bc0b0c60f16
Content-Type: application/json

--- request body ---
{"handle":"qa-50bdfe962121","password":"****"}

--- response: 200 in 56 ms ---
Date: Tue, 01 Dec 2026 19:31:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-974e7530-24f7-4df2-a615-6bc0b0c60f16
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9692d191-a2dc-4b43-af22-ecfaf9e60e51"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed0d8959-21f6-4e95-90c2-fbc7faec8442

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-ed0d8959-21f6-4e95-90c2-fbc7faec8442
Content-Type: application/json

--- response: 200 in 61 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed0d8959-21f6-4e95-90c2-fbc7faec8442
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

{"id":"acc_9692d191-a2dc-4b43-af22-ecfaf9e60e51","handle":"qa-50bdfe962121","displayName":"QA 50bdfe962121","region":"us","role":"user","createdAt":"2026-12-01T19:31:32.613526614Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-798688d4-28d6-48c5-89d9-8416cdc1f17f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-798688d4-28d6-48c5-89d9-8416cdc1f17f
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-798688d4-28d6-48c5-89d9-8416cdc1f17f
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
correlation: qa-91eab8c2-c1d0-4693-a02e-6e17f5bab251

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91eab8c2-c1d0-4693-a02e-6e17f5bab251
Content-Type: application/json

--- request body ---
{"handle":"qa-50bdfe962121","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91eab8c2-c1d0-4693-a02e-6e17f5bab251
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91eab8c2-c1d0-4693-a02e-6e17f5bab251"}
```
