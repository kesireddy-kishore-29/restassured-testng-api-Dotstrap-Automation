# Transcript: The owner reads back exactly what was created

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#ownerReadsBackTheAccountAsCreated` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-ed304af5-a308-452d-a778-075ce54f942c` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-68cf220d-3335-4eaf-be98-e2e6d6f7d1de` |
| 3 | `GET /v1/accounts/me` | 200 | 4 | `qa-c9666d96-014a-4824-9f0a-64a0d70c6544` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-52fdf848-9b1d-4273-8453-1451d08b4678` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-926940ea-ce17-4aae-b249-cb9aabc52ade` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ed304af5-a308-452d-a778-075ce54f942c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed304af5-a308-452d-a778-075ce54f942c
Content-Type: application/json

--- request body ---
{"handle":"qa-6938ba934810","displayName":"QA 6938ba934810","password":"****","region":"in"}

--- response: 201 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed304af5-a308-452d-a778-075ce54f942c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-6938ba934810
X-Served-Region: in
Content-Length: 181

{"id":"acc_7ffdd74a-3a7b-48a7-8635-ac9e168066b2","handle":"qa-6938ba934810","displayName":"QA 6938ba934810","region":"in","role":"user","createdAt":"2026-12-31T09:35:26.965939381Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-68cf220d-3335-4eaf-be98-e2e6d6f7d1de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68cf220d-3335-4eaf-be98-e2e6d6f7d1de
Content-Type: application/json

--- request body ---
{"handle":"qa-6938ba934810","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-68cf220d-3335-4eaf-be98-e2e6d6f7d1de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ffdd74a-3a7b-48a7-8635-ac9e168066b2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-c9666d96-014a-4824-9f0a-64a0d70c6544

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9666d96-014a-4824-9f0a-64a0d70c6544
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9666d96-014a-4824-9f0a-64a0d70c6544
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_7ffdd74a-3a7b-48a7-8635-ac9e168066b2","handle":"qa-6938ba934810","displayName":"QA 6938ba934810","region":"in","role":"user","createdAt":"2026-12-31T09:35:26.965939381Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52fdf848-9b1d-4273-8453-1451d08b4678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52fdf848-9b1d-4273-8453-1451d08b4678
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52fdf848-9b1d-4273-8453-1451d08b4678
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
correlation: qa-926940ea-ce17-4aae-b249-cb9aabc52ade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-926940ea-ce17-4aae-b249-cb9aabc52ade
Content-Type: application/json

--- request body ---
{"handle":"qa-6938ba934810","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-926940ea-ce17-4aae-b249-cb9aabc52ade
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-926940ea-ce17-4aae-b249-cb9aabc52ade"}
```
