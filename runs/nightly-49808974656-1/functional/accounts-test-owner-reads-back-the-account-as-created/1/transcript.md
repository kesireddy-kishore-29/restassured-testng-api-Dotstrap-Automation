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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-093db577-7485-4bd7-9dd0-a06eae986396` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-b18e0a5a-2d85-4d9d-abaf-ef33d071a5b9` |
| 3 | `GET /v1/accounts/me` | 200 | 8 | `qa-7d6eb0a6-7985-4553-b688-c9e8f57a9a9c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0079e90b-c3dc-4b18-bad5-8337905a5071` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-b9841fe7-cc6c-4f2d-aa36-b4c605bf2817` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-093db577-7485-4bd7-9dd0-a06eae986396

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-093db577-7485-4bd7-9dd0-a06eae986396
Content-Type: application/json

--- request body ---
{"handle":"qa-bde4dfa597b1","displayName":"QA bde4dfa597b1","password":"****","region":"in"}

--- response: 201 in 12 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-093db577-7485-4bd7-9dd0-a06eae986396
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-bde4dfa597b1
X-Served-Region: in
Content-Length: 181

{"id":"acc_e2a52dce-81f2-4890-9c9e-638bd2f665ac","handle":"qa-bde4dfa597b1","displayName":"QA bde4dfa597b1","region":"in","role":"user","createdAt":"2026-12-16T13:34:43.211673755Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b18e0a5a-2d85-4d9d-abaf-ef33d071a5b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b18e0a5a-2d85-4d9d-abaf-ef33d071a5b9
Content-Type: application/json

--- request body ---
{"handle":"qa-bde4dfa597b1","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b18e0a5a-2d85-4d9d-abaf-ef33d071a5b9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e2a52dce-81f2-4890-9c9e-638bd2f665ac"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-7d6eb0a6-7985-4553-b688-c9e8f57a9a9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d6eb0a6-7985-4553-b688-c9e8f57a9a9c
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d6eb0a6-7985-4553-b688-c9e8f57a9a9c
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

{"id":"acc_e2a52dce-81f2-4890-9c9e-638bd2f665ac","handle":"qa-bde4dfa597b1","displayName":"QA bde4dfa597b1","region":"in","role":"user","createdAt":"2026-12-16T13:34:43.211673755Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0079e90b-c3dc-4b18-bad5-8337905a5071

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0079e90b-c3dc-4b18-bad5-8337905a5071
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0079e90b-c3dc-4b18-bad5-8337905a5071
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
correlation: qa-b9841fe7-cc6c-4f2d-aa36-b4c605bf2817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9841fe7-cc6c-4f2d-aa36-b4c605bf2817
Content-Type: application/json

--- request body ---
{"handle":"qa-bde4dfa597b1","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b9841fe7-cc6c-4f2d-aa36-b4c605bf2817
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b9841fe7-cc6c-4f2d-aa36-b4c605bf2817"}
```
