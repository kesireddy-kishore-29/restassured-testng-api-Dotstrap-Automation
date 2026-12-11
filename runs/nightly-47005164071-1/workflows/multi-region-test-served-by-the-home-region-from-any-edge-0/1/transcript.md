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
| 1 | `POST /v1/accounts` | 201 | 356 | `qa-8663ea67-37a0-4671-94a6-05ad1a1e08b0` |
| 2 | `POST /v1/auth/token` | 200 | 48 | `qa-ad26de94-5fc2-4e69-847a-2ae6140f9e0d` |
| 3 | `GET /v1/accounts/me` | 200 | 54 | `qa-f55faa3e-c187-4c80-b6a6-caa10ed93108` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-012fb713-fd45-43fb-918c-3e01bb9f987e` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-068ba5ae-a3ef-422b-a3b0-a8e7b4099d4b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8663ea67-37a0-4671-94a6-05ad1a1e08b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8663ea67-37a0-4671-94a6-05ad1a1e08b0
Content-Type: application/json

--- request body ---
{"handle":"qa-99bdd0f97862","displayName":"QA 99bdd0f97862","password":"****","region":"in"}

--- response: 201 in 356 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-8663ea67-37a0-4671-94a6-05ad1a1e08b0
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
Location: /v1/accounts/qa-99bdd0f97862
X-Served-Region: in
Content-Length: 181

{"id":"acc_3a0658ce-c88f-4790-83bb-08503a2c66d4","handle":"qa-99bdd0f97862","displayName":"QA 99bdd0f97862","region":"in","role":"user","createdAt":"2026-12-03T00:40:39.042860129Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ad26de94-5fc2-4e69-847a-2ae6140f9e0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad26de94-5fc2-4e69-847a-2ae6140f9e0d
Content-Type: application/json

--- request body ---
{"handle":"qa-99bdd0f97862","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad26de94-5fc2-4e69-847a-2ae6140f9e0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a0658ce-c88f-4790-83bb-08503a2c66d4"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f55faa3e-c187-4c80-b6a6-caa10ed93108

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-f55faa3e-c187-4c80-b6a6-caa10ed93108
Content-Type: application/json

--- response: 200 in 54 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f55faa3e-c187-4c80-b6a6-caa10ed93108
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

{"id":"acc_3a0658ce-c88f-4790-83bb-08503a2c66d4","handle":"qa-99bdd0f97862","displayName":"QA 99bdd0f97862","region":"in","role":"user","createdAt":"2026-12-03T00:40:39.042860129Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-012fb713-fd45-43fb-918c-3e01bb9f987e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-012fb713-fd45-43fb-918c-3e01bb9f987e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-012fb713-fd45-43fb-918c-3e01bb9f987e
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
correlation: qa-068ba5ae-a3ef-422b-a3b0-a8e7b4099d4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-068ba5ae-a3ef-422b-a3b0-a8e7b4099d4b
Content-Type: application/json

--- request body ---
{"handle":"qa-99bdd0f97862","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-068ba5ae-a3ef-422b-a3b0-a8e7b4099d4b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-068ba5ae-a3ef-422b-a3b0-a8e7b4099d4b"}
```
