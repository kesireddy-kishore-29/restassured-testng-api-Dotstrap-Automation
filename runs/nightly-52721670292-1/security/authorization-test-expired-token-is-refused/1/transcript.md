# Transcript: A token stops working when it expires

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#expiredTokenIsRefused` |
| Features | FEAT-SEC-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 345 | `qa-d8d42241-941e-45e4-bf99-7260b71f9936` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-af1f4dc5-7378-4885-9f3a-1414ae9b819e` |
| 3 | `GET /v1/accounts/me` | 200 | 19 | `qa-042d67bf-5351-42e6-9c9b-ffaef5dd94b2` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-8ec0f0dc-903f-40bb-b95f-eeefc2e31cbc` |
| 5 | `GET /v1/accounts/me` | 200 | 13 | `qa-afa2cfc3-a6b6-4280-adbd-35fb67d2992c` |
| 6 | `GET /v1/accounts/me` | 401 | 3 | `qa-7173d405-faae-4ce7-b9b6-a25c113145eb` |
| 7 | `GET /v1/accounts/me` | 401 | 7 | `qa-acdf4a3a-1f94-493e-8712-976182c2a441` |
| 8 | `POST /v1/auth/token` | 200 | 9 | `qa-613ccfa4-3bb2-4f0c-a687-d58dd7e70481` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-653ea4ab-2b4f-4a07-9399-627c9df3da05` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-b57a64ec-fcf6-44ad-b0ae-9d9ddfe21433` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d8d42241-941e-45e4-bf99-7260b71f9936

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8d42241-941e-45e4-bf99-7260b71f9936
Content-Type: application/json

--- request body ---
{"handle":"qa-a2fd776da5f3","displayName":"QA a2fd776da5f3","password":"****","region":"eu"}

--- response: 201 in 345 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8d42241-941e-45e4-bf99-7260b71f9936
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-a2fd776da5f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9daadfac-fbb1-41e1-9423-c88fff8cb976","handle":"qa-a2fd776da5f3","displayName":"QA a2fd776da5f3","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.797371846Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-af1f4dc5-7378-4885-9f3a-1414ae9b819e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af1f4dc5-7378-4885-9f3a-1414ae9b819e
Content-Type: application/json

--- request body ---
{"handle":"qa-a2fd776da5f3","password":"****","ttlSeconds":1}

--- response: 200 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-af1f4dc5-7378-4885-9f3a-1414ae9b819e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_9daadfac-fbb1-41e1-9423-c88fff8cb976"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-042d67bf-5351-42e6-9c9b-ffaef5dd94b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-042d67bf-5351-42e6-9c9b-ffaef5dd94b2
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-042d67bf-5351-42e6-9c9b-ffaef5dd94b2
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9daadfac-fbb1-41e1-9423-c88fff8cb976","handle":"qa-a2fd776da5f3","displayName":"QA a2fd776da5f3","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.797371846Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-8ec0f0dc-903f-40bb-b95f-eeefc2e31cbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ec0f0dc-903f-40bb-b95f-eeefc2e31cbc
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ec0f0dc-903f-40bb-b95f-eeefc2e31cbc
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
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9daadfac-fbb1-41e1-9423-c88fff8cb976","handle":"qa-a2fd776da5f3","displayName":"QA a2fd776da5f3","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.797371846Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-afa2cfc3-a6b6-4280-adbd-35fb67d2992c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afa2cfc3-a6b6-4280-adbd-35fb67d2992c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-afa2cfc3-a6b6-4280-adbd-35fb67d2992c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9daadfac-fbb1-41e1-9423-c88fff8cb976","handle":"qa-a2fd776da5f3","displayName":"QA a2fd776da5f3","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.797371846Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-7173d405-faae-4ce7-b9b6-a25c113145eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7173d405-faae-4ce7-b9b6-a25c113145eb
Content-Type: application/json

--- response: 401 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7173d405-faae-4ce7-b9b6-a25c113145eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-7173d405-faae-4ce7-b9b6-a25c113145eb"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-acdf4a3a-1f94-493e-8712-976182c2a441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acdf4a3a-1f94-493e-8712-976182c2a441
Content-Type: application/json

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-acdf4a3a-1f94-493e-8712-976182c2a441
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 223

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-acdf4a3a-1f94-493e-8712-976182c2a441"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-613ccfa4-3bb2-4f0c-a687-d58dd7e70481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-613ccfa4-3bb2-4f0c-a687-d58dd7e70481
Content-Type: application/json

--- request body ---
{"handle":"qa-a2fd776da5f3","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-613ccfa4-3bb2-4f0c-a687-d58dd7e70481
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9daadfac-fbb1-41e1-9423-c88fff8cb976"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-653ea4ab-2b4f-4a07-9399-627c9df3da05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-653ea4ab-2b4f-4a07-9399-627c9df3da05
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-653ea4ab-2b4f-4a07-9399-627c9df3da05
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
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b57a64ec-fcf6-44ad-b0ae-9d9ddfe21433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b57a64ec-fcf6-44ad-b0ae-9d9ddfe21433
Content-Type: application/json

--- request body ---
{"handle":"qa-a2fd776da5f3","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b57a64ec-fcf6-44ad-b0ae-9d9ddfe21433
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b57a64ec-fcf6-44ad-b0ae-9d9ddfe21433"}
```
