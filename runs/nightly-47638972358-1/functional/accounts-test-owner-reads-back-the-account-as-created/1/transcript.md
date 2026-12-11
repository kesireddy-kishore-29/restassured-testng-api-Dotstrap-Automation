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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-1127512f-68db-40b7-987f-c853735dc855` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-3da12ba8-09be-44b7-8e6f-55462ccaeae7` |
| 3 | `GET /v1/accounts/me` | 200 | 7 | `qa-745f943d-5947-45fd-b3a5-99f904ad1ed4` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-6b0cd7a2-5e33-450b-a477-c0a104e53aab` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-fbaff283-1f0f-482b-afaf-cf29485490a2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1127512f-68db-40b7-987f-c853735dc855

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1127512f-68db-40b7-987f-c853735dc855
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7703a15f0e","displayName":"QA 4e7703a15f0e","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1127512f-68db-40b7-987f-c853735dc855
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
Location: /v1/accounts/qa-4e7703a15f0e
X-Served-Region: in
Content-Length: 181

{"id":"acc_71bd7678-5254-4ef3-9e7b-ac0568a2f9af","handle":"qa-4e7703a15f0e","displayName":"QA 4e7703a15f0e","region":"in","role":"user","createdAt":"2026-12-06T10:32:55.586336358Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3da12ba8-09be-44b7-8e6f-55462ccaeae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3da12ba8-09be-44b7-8e6f-55462ccaeae7
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7703a15f0e","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3da12ba8-09be-44b7-8e6f-55462ccaeae7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71bd7678-5254-4ef3-9e7b-ac0568a2f9af"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-745f943d-5947-45fd-b3a5-99f904ad1ed4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-745f943d-5947-45fd-b3a5-99f904ad1ed4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-745f943d-5947-45fd-b3a5-99f904ad1ed4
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

{"id":"acc_71bd7678-5254-4ef3-9e7b-ac0568a2f9af","handle":"qa-4e7703a15f0e","displayName":"QA 4e7703a15f0e","region":"in","role":"user","createdAt":"2026-12-06T10:32:55.586336358Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b0cd7a2-5e33-450b-a477-c0a104e53aab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b0cd7a2-5e33-450b-a477-c0a104e53aab
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b0cd7a2-5e33-450b-a477-c0a104e53aab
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
correlation: qa-fbaff283-1f0f-482b-afaf-cf29485490a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbaff283-1f0f-482b-afaf-cf29485490a2
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7703a15f0e","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbaff283-1f0f-482b-afaf-cf29485490a2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbaff283-1f0f-482b-afaf-cf29485490a2"}
```
