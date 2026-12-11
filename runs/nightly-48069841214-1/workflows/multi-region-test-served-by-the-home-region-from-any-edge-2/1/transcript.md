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
| 1 | `POST /v1/accounts` | 201 | 490 | `qa-c631918a-37b1-4d41-9c3f-5916d8242096` |
| 2 | `POST /v1/auth/token` | 200 | 81 | `qa-4a7d2dbc-ee3b-4bff-adfc-d43d79b37dd9` |
| 3 | `GET /v1/accounts/me` | 200 | 74 | `qa-2bde9b98-8a7b-4817-92cf-144636a8e2b1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-020b107a-ceac-4083-9cf5-3ffd7320ebdc` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-404540ec-0ebf-43f9-bfcf-6d4f8b853366` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c631918a-37b1-4d41-9c3f-5916d8242096

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c631918a-37b1-4d41-9c3f-5916d8242096
Content-Type: application/json

--- request body ---
{"handle":"qa-0477d44d030b","displayName":"QA 0477d44d030b","password":"****","region":"us"}

--- response: 201 in 490 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c631918a-37b1-4d41-9c3f-5916d8242096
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
Location: /v1/accounts/qa-0477d44d030b
X-Served-Region: us
Content-Length: 181

{"id":"acc_4198b930-7b59-45d3-8b77-78faa78e6b91","handle":"qa-0477d44d030b","displayName":"QA 0477d44d030b","region":"us","role":"user","createdAt":"2026-12-08T13:25:21.006250221Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4a7d2dbc-ee3b-4bff-adfc-d43d79b37dd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a7d2dbc-ee3b-4bff-adfc-d43d79b37dd9
Content-Type: application/json

--- request body ---
{"handle":"qa-0477d44d030b","password":"****"}

--- response: 200 in 81 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a7d2dbc-ee3b-4bff-adfc-d43d79b37dd9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4198b930-7b59-45d3-8b77-78faa78e6b91"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-2bde9b98-8a7b-4817-92cf-144636a8e2b1

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-2bde9b98-8a7b-4817-92cf-144636a8e2b1
Content-Type: application/json

--- response: 200 in 74 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bde9b98-8a7b-4817-92cf-144636a8e2b1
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

{"id":"acc_4198b930-7b59-45d3-8b77-78faa78e6b91","handle":"qa-0477d44d030b","displayName":"QA 0477d44d030b","region":"us","role":"user","createdAt":"2026-12-08T13:25:21.006250221Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-020b107a-ceac-4083-9cf5-3ffd7320ebdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-020b107a-ceac-4083-9cf5-3ffd7320ebdc
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-020b107a-ceac-4083-9cf5-3ffd7320ebdc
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
correlation: qa-404540ec-0ebf-43f9-bfcf-6d4f8b853366

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-404540ec-0ebf-43f9-bfcf-6d4f8b853366
Content-Type: application/json

--- request body ---
{"handle":"qa-0477d44d030b","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-404540ec-0ebf-43f9-bfcf-6d4f8b853366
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-404540ec-0ebf-43f9-bfcf-6d4f8b853366"}
```
