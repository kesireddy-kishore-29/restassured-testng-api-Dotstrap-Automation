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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-e1f3dbfd-20c5-4d91-9cc7-078b0e7d5948` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-066bc6b6-e3cb-423b-b7e2-9966b637edfb` |
| 3 | `GET /v1/accounts/me` | 200 | 8 | `qa-b55ea828-53d8-470a-a27f-a3a98ea712a2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-235e6501-085c-461b-be25-eeaa09909fe2` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-563616cd-a603-41b6-985b-9e60050d6844` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e1f3dbfd-20c5-4d91-9cc7-078b0e7d5948

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1f3dbfd-20c5-4d91-9cc7-078b0e7d5948
Content-Type: application/json

--- request body ---
{"handle":"qa-ec916e2849bd","displayName":"QA ec916e2849bd","password":"****","region":"in"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1f3dbfd-20c5-4d91-9cc7-078b0e7d5948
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
Location: /v1/accounts/qa-ec916e2849bd
X-Served-Region: in
Content-Length: 181

{"id":"acc_6646a119-1c28-43ee-bb42-85bdbe2ba163","handle":"qa-ec916e2849bd","displayName":"QA ec916e2849bd","region":"in","role":"user","createdAt":"2026-12-03T00:40:35.616294469Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-066bc6b6-e3cb-423b-b7e2-9966b637edfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-066bc6b6-e3cb-423b-b7e2-9966b637edfb
Content-Type: application/json

--- request body ---
{"handle":"qa-ec916e2849bd","password":"****"}

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-066bc6b6-e3cb-423b-b7e2-9966b637edfb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6646a119-1c28-43ee-bb42-85bdbe2ba163"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-b55ea828-53d8-470a-a27f-a3a98ea712a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b55ea828-53d8-470a-a27f-a3a98ea712a2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-b55ea828-53d8-470a-a27f-a3a98ea712a2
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

{"id":"acc_6646a119-1c28-43ee-bb42-85bdbe2ba163","handle":"qa-ec916e2849bd","displayName":"QA ec916e2849bd","region":"in","role":"user","createdAt":"2026-12-03T00:40:35.616294469Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-235e6501-085c-461b-be25-eeaa09909fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-235e6501-085c-461b-be25-eeaa09909fe2
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-235e6501-085c-461b-be25-eeaa09909fe2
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
correlation: qa-563616cd-a603-41b6-985b-9e60050d6844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-563616cd-a603-41b6-985b-9e60050d6844
Content-Type: application/json

--- request body ---
{"handle":"qa-ec916e2849bd","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-563616cd-a603-41b6-985b-9e60050d6844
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-563616cd-a603-41b6-985b-9e60050d6844"}
```
