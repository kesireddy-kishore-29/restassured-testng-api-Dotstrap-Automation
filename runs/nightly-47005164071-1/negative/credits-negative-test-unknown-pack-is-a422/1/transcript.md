# Transcript: An unknown credit pack is a 422 on packId

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#unknownPackIsA422` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-8b59dc25-71c3-41e4-840c-8dcdf3fccc0b` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-c1b786a3-b15e-4f92-b5b3-06cebcf8b324` |
| 3 | `POST /v1/credits/purchases` | 422 | 16 | `qa-6a397b23-1b69-4ece-9a46-85908db3e3c9` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-329bdfbe-1392-4cda-ae93-4c0b906aede0` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-59b2b9c6-bafd-4475-8f48-180e5f49df8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b59dc25-71c3-41e4-840c-8dcdf3fccc0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b59dc25-71c3-41e4-840c-8dcdf3fccc0b
Content-Type: application/json

--- request body ---
{"handle":"qa-465f07fa315d","displayName":"QA 465f07fa315d","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b59dc25-71c3-41e4-840c-8dcdf3fccc0b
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
Location: /v1/accounts/qa-465f07fa315d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0cea3365-5e5c-4b00-819f-679b0a030825","handle":"qa-465f07fa315d","displayName":"QA 465f07fa315d","region":"eu","role":"user","createdAt":"2026-12-03T00:40:53.321600001Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c1b786a3-b15e-4f92-b5b3-06cebcf8b324

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1b786a3-b15e-4f92-b5b3-06cebcf8b324
Content-Type: application/json

--- request body ---
{"handle":"qa-465f07fa315d","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1b786a3-b15e-4f92-b5b3-06cebcf8b324
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0cea3365-5e5c-4b00-819f-679b0a030825"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6a397b23-1b69-4ece-9a46-85908db3e3c9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-086d4e425cc34b0e9e87ac0df57909bc
X-Correlation-Id: qa-6a397b23-1b69-4ece-9a46-85908db3e3c9
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a397b23-1b69-4ece-9a46-85908db3e3c9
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-6a397b23-1b69-4ece-9a46-85908db3e3c9","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-329bdfbe-1392-4cda-ae93-4c0b906aede0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-329bdfbe-1392-4cda-ae93-4c0b906aede0
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-329bdfbe-1392-4cda-ae93-4c0b906aede0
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-59b2b9c6-bafd-4475-8f48-180e5f49df8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59b2b9c6-bafd-4475-8f48-180e5f49df8f
Content-Type: application/json

--- request body ---
{"handle":"qa-465f07fa315d","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59b2b9c6-bafd-4475-8f48-180e5f49df8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-59b2b9c6-bafd-4475-8f48-180e5f49df8f"}
```
