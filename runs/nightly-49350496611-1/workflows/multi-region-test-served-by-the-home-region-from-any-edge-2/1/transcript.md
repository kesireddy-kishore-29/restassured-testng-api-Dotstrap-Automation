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
| 1 | `POST /v1/accounts` | 201 | 421 | `qa-83ad0faf-42af-4ee2-a670-ac538c42cfac` |
| 2 | `POST /v1/auth/token` | 200 | 46 | `qa-168a7bd9-fe4f-44a6-9920-a1b8fb1b930b` |
| 3 | `GET /v1/accounts/me` | 200 | 47 | `qa-665433dd-fa60-4e2b-901c-460a4271032f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-ce2ae1a5-72eb-4c15-b731-fe26ec7356d5` |
| 5 | `POST /v1/auth/token` | 401 | 32 | `qa-8e3b07dc-fca2-41d5-9a55-b4a609ca6d3f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-83ad0faf-42af-4ee2-a670-ac538c42cfac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83ad0faf-42af-4ee2-a670-ac538c42cfac
Content-Type: application/json

--- request body ---
{"handle":"qa-a46fb680d2ea","displayName":"QA a46fb680d2ea","password":"****","region":"us"}

--- response: 201 in 421 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-83ad0faf-42af-4ee2-a670-ac538c42cfac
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
Location: /v1/accounts/qa-a46fb680d2ea
X-Served-Region: us
Content-Length: 181

{"id":"acc_a1e391ac-44b7-4c43-bfe3-c949a93c9712","handle":"qa-a46fb680d2ea","displayName":"QA a46fb680d2ea","region":"us","role":"user","createdAt":"2026-12-14T17:40:26.943141759Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-168a7bd9-fe4f-44a6-9920-a1b8fb1b930b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-168a7bd9-fe4f-44a6-9920-a1b8fb1b930b
Content-Type: application/json

--- request body ---
{"handle":"qa-a46fb680d2ea","password":"****"}

--- response: 200 in 46 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-168a7bd9-fe4f-44a6-9920-a1b8fb1b930b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1e391ac-44b7-4c43-bfe3-c949a93c9712"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-665433dd-fa60-4e2b-901c-460a4271032f

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-665433dd-fa60-4e2b-901c-460a4271032f
Content-Type: application/json

--- response: 200 in 47 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-665433dd-fa60-4e2b-901c-460a4271032f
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

{"id":"acc_a1e391ac-44b7-4c43-bfe3-c949a93c9712","handle":"qa-a46fb680d2ea","displayName":"QA a46fb680d2ea","region":"us","role":"user","createdAt":"2026-12-14T17:40:26.943141759Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce2ae1a5-72eb-4c15-b731-fe26ec7356d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce2ae1a5-72eb-4c15-b731-fe26ec7356d5
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce2ae1a5-72eb-4c15-b731-fe26ec7356d5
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
correlation: qa-8e3b07dc-fca2-41d5-9a55-b4a609ca6d3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e3b07dc-fca2-41d5-9a55-b4a609ca6d3f
Content-Type: application/json

--- request body ---
{"handle":"qa-a46fb680d2ea","password":"****"}

--- response: 401 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e3b07dc-fca2-41d5-9a55-b4a609ca6d3f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e3b07dc-fca2-41d5-9a55-b4a609ca6d3f"}
```
