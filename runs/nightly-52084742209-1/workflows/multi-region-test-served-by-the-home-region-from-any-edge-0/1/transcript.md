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
| 1 | `POST /v1/accounts` | 201 | 409 | `qa-09c2ab04-2659-4221-bb51-934c6db901fe` |
| 2 | `POST /v1/auth/token` | 200 | 63 | `qa-92be2703-60b3-42ec-9c27-f1a3ba84c218` |
| 3 | `GET /v1/accounts/me` | 200 | 70 | `qa-6d1d6bdd-dfbb-4469-a2ec-967d2464841c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-ec9f344d-efdb-42ac-8d9e-79b960822aa8` |
| 5 | `POST /v1/auth/token` | 401 | 49 | `qa-7aefb5fb-1909-475c-9e02-32733dccefa4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-09c2ab04-2659-4221-bb51-934c6db901fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c2ab04-2659-4221-bb51-934c6db901fe
Content-Type: application/json

--- request body ---
{"handle":"qa-fc914ea929ee","displayName":"QA fc914ea929ee","password":"****","region":"in"}

--- response: 201 in 409 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-09c2ab04-2659-4221-bb51-934c6db901fe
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
Location: /v1/accounts/qa-fc914ea929ee
X-Served-Region: in
Content-Length: 181

{"id":"acc_39eaae0b-3e8b-4f3e-8885-b887d9cfd015","handle":"qa-fc914ea929ee","displayName":"QA fc914ea929ee","region":"in","role":"user","createdAt":"2026-12-27T08:59:06.130561778Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-92be2703-60b3-42ec-9c27-f1a3ba84c218

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92be2703-60b3-42ec-9c27-f1a3ba84c218
Content-Type: application/json

--- request body ---
{"handle":"qa-fc914ea929ee","password":"****"}

--- response: 200 in 63 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-92be2703-60b3-42ec-9c27-f1a3ba84c218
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_39eaae0b-3e8b-4f3e-8885-b887d9cfd015"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6d1d6bdd-dfbb-4469-a2ec-967d2464841c

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-6d1d6bdd-dfbb-4469-a2ec-967d2464841c
Content-Type: application/json

--- response: 200 in 70 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d1d6bdd-dfbb-4469-a2ec-967d2464841c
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

{"id":"acc_39eaae0b-3e8b-4f3e-8885-b887d9cfd015","handle":"qa-fc914ea929ee","displayName":"QA fc914ea929ee","region":"in","role":"user","createdAt":"2026-12-27T08:59:06.130561778Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec9f344d-efdb-42ac-8d9e-79b960822aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec9f344d-efdb-42ac-8d9e-79b960822aa8
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec9f344d-efdb-42ac-8d9e-79b960822aa8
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
correlation: qa-7aefb5fb-1909-475c-9e02-32733dccefa4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aefb5fb-1909-475c-9e02-32733dccefa4
Content-Type: application/json

--- request body ---
{"handle":"qa-fc914ea929ee","password":"****"}

--- response: 401 in 49 ms ---
Date: Sun, 27 Dec 2026 08:59:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7aefb5fb-1909-475c-9e02-32733dccefa4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7aefb5fb-1909-475c-9e02-32733dccefa4"}
```
