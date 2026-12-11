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
| 1 | `POST /v1/accounts` | 201 | 482 | `qa-75991891-a541-4532-886e-79820ac836f7` |
| 2 | `POST /v1/auth/token` | 200 | 105 | `qa-795eb4cc-2c98-4dfd-b241-6aef95d2aef8` |
| 3 | `GET /v1/accounts/me` | 200 | 77 | `qa-22acf94f-d432-4d09-8341-5141c06f5292` |
| 4 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-d9426771-4118-4b4e-9d64-f2d6ef8df5b3` |
| 5 | `POST /v1/auth/token` | 401 | 46 | `qa-45c3a92a-737d-4e0f-aec4-115e3767d3e9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-75991891-a541-4532-886e-79820ac836f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75991891-a541-4532-886e-79820ac836f7
Content-Type: application/json

--- request body ---
{"handle":"qa-3947e4ea5dbb","displayName":"QA 3947e4ea5dbb","password":"****","region":"in"}

--- response: 201 in 482 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-75991891-a541-4532-886e-79820ac836f7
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
Location: /v1/accounts/qa-3947e4ea5dbb
X-Served-Region: in
Content-Length: 181

{"id":"acc_96df031a-c6b2-44c0-b1cc-bb5af0866d3e","handle":"qa-3947e4ea5dbb","displayName":"QA 3947e4ea5dbb","region":"in","role":"user","createdAt":"2026-12-10T16:58:16.505340632Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-795eb4cc-2c98-4dfd-b241-6aef95d2aef8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-795eb4cc-2c98-4dfd-b241-6aef95d2aef8
Content-Type: application/json

--- request body ---
{"handle":"qa-3947e4ea5dbb","password":"****"}

--- response: 200 in 105 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-795eb4cc-2c98-4dfd-b241-6aef95d2aef8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96df031a-c6b2-44c0-b1cc-bb5af0866d3e"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-22acf94f-d432-4d09-8341-5141c06f5292

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-22acf94f-d432-4d09-8341-5141c06f5292
Content-Type: application/json

--- response: 200 in 77 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-22acf94f-d432-4d09-8341-5141c06f5292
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

{"id":"acc_96df031a-c6b2-44c0-b1cc-bb5af0866d3e","handle":"qa-3947e4ea5dbb","displayName":"QA 3947e4ea5dbb","region":"in","role":"user","createdAt":"2026-12-10T16:58:16.505340632Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d9426771-4118-4b4e-9d64-f2d6ef8df5b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9426771-4118-4b4e-9d64-f2d6ef8df5b3
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d9426771-4118-4b4e-9d64-f2d6ef8df5b3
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
correlation: qa-45c3a92a-737d-4e0f-aec4-115e3767d3e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45c3a92a-737d-4e0f-aec4-115e3767d3e9
Content-Type: application/json

--- request body ---
{"handle":"qa-3947e4ea5dbb","password":"****"}

--- response: 401 in 46 ms ---
Date: Thu, 10 Dec 2026 16:58:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45c3a92a-737d-4e0f-aec4-115e3767d3e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45c3a92a-737d-4e0f-aec4-115e3767d3e9"}
```
