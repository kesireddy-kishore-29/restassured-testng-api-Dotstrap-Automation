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
| 1 | `POST /v1/accounts` | 201 | 497 | `qa-5bc22647-31aa-4bbd-aa67-f1ca0d6b81de` |
| 2 | `POST /v1/auth/token` | 200 | 59 | `qa-2482158a-7320-445c-885f-c929ae01caef` |
| 3 | `GET /v1/accounts/me` | 200 | 69 | `qa-fd1719b9-3fb2-4d83-8a8a-7a22ba448ae7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-f87db405-8d45-4e01-b654-9c9dd4d06b1c` |
| 5 | `POST /v1/auth/token` | 401 | 22 | `qa-ccaa4fad-b05b-4272-ba84-b499b3f796da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bc22647-31aa-4bbd-aa67-f1ca0d6b81de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bc22647-31aa-4bbd-aa67-f1ca0d6b81de
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a443a8e0a7","displayName":"QA e2a443a8e0a7","password":"****","region":"in"}

--- response: 201 in 497 ms ---
Date: Wed, 16 Dec 2026 13:34:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bc22647-31aa-4bbd-aa67-f1ca0d6b81de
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
Location: /v1/accounts/qa-e2a443a8e0a7
X-Served-Region: in
Content-Length: 181

{"id":"acc_5f2e0bc9-3191-4a1b-ac3e-3a419d4abc83","handle":"qa-e2a443a8e0a7","displayName":"QA e2a443a8e0a7","region":"in","role":"user","createdAt":"2026-12-16T13:34:39.632688982Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2482158a-7320-445c-885f-c929ae01caef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2482158a-7320-445c-885f-c929ae01caef
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a443a8e0a7","password":"****"}

--- response: 200 in 59 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2482158a-7320-445c-885f-c929ae01caef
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f2e0bc9-3191-4a1b-ac3e-3a419d4abc83"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd1719b9-3fb2-4d83-8a8a-7a22ba448ae7

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-fd1719b9-3fb2-4d83-8a8a-7a22ba448ae7
Content-Type: application/json

--- response: 200 in 69 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd1719b9-3fb2-4d83-8a8a-7a22ba448ae7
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

{"id":"acc_5f2e0bc9-3191-4a1b-ac3e-3a419d4abc83","handle":"qa-e2a443a8e0a7","displayName":"QA e2a443a8e0a7","region":"in","role":"user","createdAt":"2026-12-16T13:34:39.632688982Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f87db405-8d45-4e01-b654-9c9dd4d06b1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f87db405-8d45-4e01-b654-9c9dd4d06b1c
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f87db405-8d45-4e01-b654-9c9dd4d06b1c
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
correlation: qa-ccaa4fad-b05b-4272-ba84-b499b3f796da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccaa4fad-b05b-4272-ba84-b499b3f796da
Content-Type: application/json

--- request body ---
{"handle":"qa-e2a443a8e0a7","password":"****"}

--- response: 401 in 22 ms ---
Date: Wed, 16 Dec 2026 13:34:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccaa4fad-b05b-4272-ba84-b499b3f796da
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ccaa4fad-b05b-4272-ba84-b499b3f796da"}
```
