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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-b6ebe98f-0353-48d9-bc50-200f44477d0c` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-13bd9c03-5585-4bb0-995c-13ee9e4a3877` |
| 3 | `GET /v1/accounts/me` | 200 | 8 | `qa-70b9020e-0150-40e4-b7b6-d24aa29f96a2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e0700bfc-c5ec-4665-8fad-7836e1c9446b` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-bdde64f6-c215-426f-8c73-548afbac4772` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6ebe98f-0353-48d9-bc50-200f44477d0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6ebe98f-0353-48d9-bc50-200f44477d0c
Content-Type: application/json

--- request body ---
{"handle":"qa-34a34ebdea22","displayName":"QA 34a34ebdea22","password":"****","region":"in"}

--- response: 201 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6ebe98f-0353-48d9-bc50-200f44477d0c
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
Location: /v1/accounts/qa-34a34ebdea22
X-Served-Region: in
Content-Length: 181

{"id":"acc_ee3dd7df-e4e4-4a33-a48b-714d465b864f","handle":"qa-34a34ebdea22","displayName":"QA 34a34ebdea22","region":"in","role":"user","createdAt":"2026-12-07T11:44:48.193548019Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-13bd9c03-5585-4bb0-995c-13ee9e4a3877

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13bd9c03-5585-4bb0-995c-13ee9e4a3877
Content-Type: application/json

--- request body ---
{"handle":"qa-34a34ebdea22","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-13bd9c03-5585-4bb0-995c-13ee9e4a3877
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee3dd7df-e4e4-4a33-a48b-714d465b864f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-70b9020e-0150-40e4-b7b6-d24aa29f96a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70b9020e-0150-40e4-b7b6-d24aa29f96a2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-70b9020e-0150-40e4-b7b6-d24aa29f96a2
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

{"id":"acc_ee3dd7df-e4e4-4a33-a48b-714d465b864f","handle":"qa-34a34ebdea22","displayName":"QA 34a34ebdea22","region":"in","role":"user","createdAt":"2026-12-07T11:44:48.193548019Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e0700bfc-c5ec-4665-8fad-7836e1c9446b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0700bfc-c5ec-4665-8fad-7836e1c9446b
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e0700bfc-c5ec-4665-8fad-7836e1c9446b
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
correlation: qa-bdde64f6-c215-426f-8c73-548afbac4772

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdde64f6-c215-426f-8c73-548afbac4772
Content-Type: application/json

--- request body ---
{"handle":"qa-34a34ebdea22","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bdde64f6-c215-426f-8c73-548afbac4772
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bdde64f6-c215-426f-8c73-548afbac4772"}
```
