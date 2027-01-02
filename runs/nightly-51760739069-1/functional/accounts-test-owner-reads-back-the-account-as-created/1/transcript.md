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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-4bf5d05d-795f-423a-bd90-356b766e6369` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-596a3a24-11ac-4e6e-a390-0a171112d3c6` |
| 3 | `GET /v1/accounts/me` | 200 | 13 | `qa-1bf5c5f4-6e2c-47e3-ad4c-4e7ed72ab086` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-7f909b09-c51d-475a-aa20-ffa20bedb5a5` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-e4827fde-d443-4062-a809-0203315a04f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4bf5d05d-795f-423a-bd90-356b766e6369

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf5d05d-795f-423a-bd90-356b766e6369
Content-Type: application/json

--- request body ---
{"handle":"qa-79a3ee4aba13","displayName":"QA 79a3ee4aba13","password":"****","region":"in"}

--- response: 201 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-4bf5d05d-795f-423a-bd90-356b766e6369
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
Location: /v1/accounts/qa-79a3ee4aba13
X-Served-Region: in
Content-Length: 181

{"id":"acc_6c0e1a75-bdd0-42cd-aa80-165d843c4d9c","handle":"qa-79a3ee4aba13","displayName":"QA 79a3ee4aba13","region":"in","role":"user","createdAt":"2026-12-25T09:11:04.127771608Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-596a3a24-11ac-4e6e-a390-0a171112d3c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-596a3a24-11ac-4e6e-a390-0a171112d3c6
Content-Type: application/json

--- request body ---
{"handle":"qa-79a3ee4aba13","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-596a3a24-11ac-4e6e-a390-0a171112d3c6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c0e1a75-bdd0-42cd-aa80-165d843c4d9c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1bf5c5f4-6e2c-47e3-ad4c-4e7ed72ab086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bf5c5f4-6e2c-47e3-ad4c-4e7ed72ab086
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bf5c5f4-6e2c-47e3-ad4c-4e7ed72ab086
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

{"id":"acc_6c0e1a75-bdd0-42cd-aa80-165d843c4d9c","handle":"qa-79a3ee4aba13","displayName":"QA 79a3ee4aba13","region":"in","role":"user","createdAt":"2026-12-25T09:11:04.127771608Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f909b09-c51d-475a-aa20-ffa20bedb5a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f909b09-c51d-475a-aa20-ffa20bedb5a5
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f909b09-c51d-475a-aa20-ffa20bedb5a5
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
correlation: qa-e4827fde-d443-4062-a809-0203315a04f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4827fde-d443-4062-a809-0203315a04f7
Content-Type: application/json

--- request body ---
{"handle":"qa-79a3ee4aba13","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e4827fde-d443-4062-a809-0203315a04f7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e4827fde-d443-4062-a809-0203315a04f7"}
```
