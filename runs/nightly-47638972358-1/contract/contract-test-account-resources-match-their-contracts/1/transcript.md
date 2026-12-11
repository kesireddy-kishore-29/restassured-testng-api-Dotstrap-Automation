# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 272 | `qa-3f15574e-ab76-49eb-8f9b-714f947dcc28` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-762037e6-51a5-489e-b903-70f2b1120647` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-559e12dd-6744-4f22-b005-687672e7053f` |
| 4 | `POST /v1/auth/token` | 200 | 24 | `qa-0ce52328-6538-41b2-8c7a-ec6ce4e10c01` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-e242e6be-0871-48ba-8d09-88ef003351a9` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 22 | `qa-58401fbb-71ab-4bd5-881d-125c7dc37b24` |
| 7 | `POST /v1/auth/token` | 200 | 18 | `qa-0616873e-9822-4cb5-b2a2-854e5a180cf1` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-01706284-739f-4ce8-92d0-e3710c65c00d` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-258539ee-520c-441d-8337-45badb6c18bd` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5e461e63-166a-4a61-a8fb-139609fffce6` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-f8141126-b505-4bf4-b6f5-7e8b2774df86` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3f15574e-ab76-49eb-8f9b-714f947dcc28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f15574e-ab76-49eb-8f9b-714f947dcc28
Content-Type: application/json

--- request body ---
{"handle":"qa-c9f46625f9dc","displayName":"QA c9f46625f9dc","password":"****","region":"eu"}

--- response: 201 in 272 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f15574e-ab76-49eb-8f9b-714f947dcc28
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
Location: /v1/accounts/qa-c9f46625f9dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d688b71b-a8fd-4df1-bb8f-ea83014f5742","handle":"qa-c9f46625f9dc","displayName":"QA c9f46625f9dc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.656448071Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-762037e6-51a5-489e-b903-70f2b1120647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-762037e6-51a5-489e-b903-70f2b1120647
Content-Type: application/json

--- request body ---
{"handle":"qa-782ea3d742cc","displayName":"QA 782ea3d742cc","password":"****","region":"us"}

--- response: 201 in 33 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-762037e6-51a5-489e-b903-70f2b1120647
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-782ea3d742cc
X-Served-Region: us
Content-Length: 181

{"id":"acc_d2959fb6-173f-4612-a1a7-33b048319d57","handle":"qa-782ea3d742cc","displayName":"QA 782ea3d742cc","region":"us","role":"user","createdAt":"2026-12-06T10:32:57.013832062Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-559e12dd-6744-4f22-b005-687672e7053f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-559e12dd-6744-4f22-b005-687672e7053f
Content-Type: application/json

--- request body ---
{"handle":"qa-c9f46625f9dc","password":"****"}

--- response: 200 in 28 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-559e12dd-6744-4f22-b005-687672e7053f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d688b71b-a8fd-4df1-bb8f-ea83014f5742"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-0ce52328-6538-41b2-8c7a-ec6ce4e10c01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ce52328-6538-41b2-8c7a-ec6ce4e10c01
Content-Type: application/json

--- request body ---
{"handle":"qa-c9f46625f9dc","password":"****"}

--- response: 200 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ce52328-6538-41b2-8c7a-ec6ce4e10c01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d688b71b-a8fd-4df1-bb8f-ea83014f5742"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-e242e6be-0871-48ba-8d09-88ef003351a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e242e6be-0871-48ba-8d09-88ef003351a9
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-e242e6be-0871-48ba-8d09-88ef003351a9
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

{"id":"acc_d688b71b-a8fd-4df1-bb8f-ea83014f5742","handle":"qa-c9f46625f9dc","displayName":"QA c9f46625f9dc","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.656448071Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-782ea3d742cc
correlation: qa-58401fbb-71ab-4bd5-881d-125c7dc37b24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58401fbb-71ab-4bd5-881d-125c7dc37b24
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-58401fbb-71ab-4bd5-881d-125c7dc37b24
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
Content-Length: 74

{"handle":"qa-782ea3d742cc","displayName":"QA 782ea3d742cc","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-0616873e-9822-4cb5-b2a2-854e5a180cf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0616873e-9822-4cb5-b2a2-854e5a180cf1
Content-Type: application/json

--- request body ---
{"handle":"qa-782ea3d742cc","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-0616873e-9822-4cb5-b2a2-854e5a180cf1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2959fb6-173f-4612-a1a7-33b048319d57"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01706284-739f-4ce8-92d0-e3710c65c00d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01706284-739f-4ce8-92d0-e3710c65c00d
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01706284-739f-4ce8-92d0-e3710c65c00d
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-258539ee-520c-441d-8337-45badb6c18bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-258539ee-520c-441d-8337-45badb6c18bd
Content-Type: application/json

--- request body ---
{"handle":"qa-782ea3d742cc","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-258539ee-520c-441d-8337-45badb6c18bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-258539ee-520c-441d-8337-45badb6c18bd"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5e461e63-166a-4a61-a8fb-139609fffce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e461e63-166a-4a61-a8fb-139609fffce6
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5e461e63-166a-4a61-a8fb-139609fffce6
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-f8141126-b505-4bf4-b6f5-7e8b2774df86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8141126-b505-4bf4-b6f5-7e8b2774df86
Content-Type: application/json

--- request body ---
{"handle":"qa-c9f46625f9dc","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8141126-b505-4bf4-b6f5-7e8b2774df86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8141126-b505-4bf4-b6f5-7e8b2774df86"}
```
