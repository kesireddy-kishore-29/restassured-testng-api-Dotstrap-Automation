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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-a7789871-371e-4c1b-b0a8-9974f030e710` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-f41d4695-bde0-4e11-9059-43bb847e74fa` |
| 3 | `GET /v1/accounts/me` | 200 | 10 | `qa-0c595cb5-be34-4973-8abf-6d4c8f6a0056` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-fcf31bb0-e149-49e0-ac99-213d49d822b2` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-c28a284b-b7ee-4b80-95c8-48ac31cdb873` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a7789871-371e-4c1b-b0a8-9974f030e710

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7789871-371e-4c1b-b0a8-9974f030e710
Content-Type: application/json

--- request body ---
{"handle":"qa-2b2edcb43e36","displayName":"QA 2b2edcb43e36","password":"****","region":"in"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7789871-371e-4c1b-b0a8-9974f030e710
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-2b2edcb43e36
X-Served-Region: in
Content-Length: 181

{"id":"acc_29a30395-074f-4124-b602-0a66dddf74c9","handle":"qa-2b2edcb43e36","displayName":"QA 2b2edcb43e36","region":"in","role":"user","createdAt":"2026-12-30T09:31:14.734493369Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f41d4695-bde0-4e11-9059-43bb847e74fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f41d4695-bde0-4e11-9059-43bb847e74fa
Content-Type: application/json

--- request body ---
{"handle":"qa-2b2edcb43e36","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f41d4695-bde0-4e11-9059-43bb847e74fa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29a30395-074f-4124-b602-0a66dddf74c9"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-0c595cb5-be34-4973-8abf-6d4c8f6a0056

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c595cb5-be34-4973-8abf-6d4c8f6a0056
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c595cb5-be34-4973-8abf-6d4c8f6a0056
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

{"id":"acc_29a30395-074f-4124-b602-0a66dddf74c9","handle":"qa-2b2edcb43e36","displayName":"QA 2b2edcb43e36","region":"in","role":"user","createdAt":"2026-12-30T09:31:14.734493369Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fcf31bb0-e149-49e0-ac99-213d49d822b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf31bb0-e149-49e0-ac99-213d49d822b2
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fcf31bb0-e149-49e0-ac99-213d49d822b2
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
correlation: qa-c28a284b-b7ee-4b80-95c8-48ac31cdb873

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c28a284b-b7ee-4b80-95c8-48ac31cdb873
Content-Type: application/json

--- request body ---
{"handle":"qa-2b2edcb43e36","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c28a284b-b7ee-4b80-95c8-48ac31cdb873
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c28a284b-b7ee-4b80-95c8-48ac31cdb873"}
```
