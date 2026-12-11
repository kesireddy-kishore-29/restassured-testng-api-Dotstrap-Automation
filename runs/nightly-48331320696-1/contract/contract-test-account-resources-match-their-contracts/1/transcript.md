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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-fe0e88fb-847b-44ec-9d04-a0ad046b698c` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-fa713401-ed11-43e2-a200-a562f5e4ee07` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-48f48075-bbf9-4f6a-a3cb-8f9d0a344aad` |
| 4 | `POST /v1/auth/token` | 200 | 8 | `qa-65d7434d-bce7-4bb9-845a-391cb3ccee5c` |
| 5 | `GET /v1/accounts/me` | 200 | 10 | `qa-fd701cb2-58e1-45d8-b7fb-066a3989ea22` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 13 | `qa-233fdc2d-79ea-4288-b1fe-be9e6de4eb09` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-ec80836a-a65b-4558-8126-fb8458231598` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-816eb758-ce26-47a4-b63d-73354e547c6a` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-42d54266-89ec-4116-b637-6138ea0ef2e9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-4ea8c6f4-f050-4eba-b7ac-2ab0f8c1008e` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-3a3a8146-9c99-4cb7-89d7-84abe2995fd4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe0e88fb-847b-44ec-9d04-a0ad046b698c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe0e88fb-847b-44ec-9d04-a0ad046b698c
Content-Type: application/json

--- request body ---
{"handle":"qa-b4a6ea800fe6","displayName":"QA b4a6ea800fe6","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe0e88fb-847b-44ec-9d04-a0ad046b698c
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
Location: /v1/accounts/qa-b4a6ea800fe6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_80912eaa-6609-49d0-9f95-2d7529f6c13a","handle":"qa-b4a6ea800fe6","displayName":"QA b4a6ea800fe6","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.366069344Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fa713401-ed11-43e2-a200-a562f5e4ee07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa713401-ed11-43e2-a200-a562f5e4ee07
Content-Type: application/json

--- request body ---
{"handle":"qa-d7660eed41f4","displayName":"QA d7660eed41f4","password":"****","region":"us"}

--- response: 201 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa713401-ed11-43e2-a200-a562f5e4ee07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-d7660eed41f4
X-Served-Region: us
Content-Length: 181

{"id":"acc_16a16630-cd87-4d9f-b605-91795c0d8f2b","handle":"qa-d7660eed41f4","displayName":"QA d7660eed41f4","region":"us","role":"user","createdAt":"2026-12-09T15:03:18.397836151Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-48f48075-bbf9-4f6a-a3cb-8f9d0a344aad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48f48075-bbf9-4f6a-a3cb-8f9d0a344aad
Content-Type: application/json

--- request body ---
{"handle":"qa-b4a6ea800fe6","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-48f48075-bbf9-4f6a-a3cb-8f9d0a344aad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80912eaa-6609-49d0-9f95-2d7529f6c13a"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-65d7434d-bce7-4bb9-845a-391cb3ccee5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65d7434d-bce7-4bb9-845a-391cb3ccee5c
Content-Type: application/json

--- request body ---
{"handle":"qa-b4a6ea800fe6","password":"****"}

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-65d7434d-bce7-4bb9-845a-391cb3ccee5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80912eaa-6609-49d0-9f95-2d7529f6c13a"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-fd701cb2-58e1-45d8-b7fb-066a3989ea22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd701cb2-58e1-45d8-b7fb-066a3989ea22
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd701cb2-58e1-45d8-b7fb-066a3989ea22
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

{"id":"acc_80912eaa-6609-49d0-9f95-2d7529f6c13a","handle":"qa-b4a6ea800fe6","displayName":"QA b4a6ea800fe6","region":"eu","role":"user","createdAt":"2026-12-09T15:03:18.366069344Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-d7660eed41f4
correlation: qa-233fdc2d-79ea-4288-b1fe-be9e6de4eb09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-233fdc2d-79ea-4288-b1fe-be9e6de4eb09
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-233fdc2d-79ea-4288-b1fe-be9e6de4eb09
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

{"handle":"qa-d7660eed41f4","displayName":"QA d7660eed41f4","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-ec80836a-a65b-4558-8126-fb8458231598

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec80836a-a65b-4558-8126-fb8458231598
Content-Type: application/json

--- request body ---
{"handle":"qa-d7660eed41f4","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec80836a-a65b-4558-8126-fb8458231598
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16a16630-cd87-4d9f-b605-91795c0d8f2b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-816eb758-ce26-47a4-b63d-73354e547c6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-816eb758-ce26-47a4-b63d-73354e547c6a
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-816eb758-ce26-47a4-b63d-73354e547c6a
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
correlation: qa-42d54266-89ec-4116-b637-6138ea0ef2e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42d54266-89ec-4116-b637-6138ea0ef2e9
Content-Type: application/json

--- request body ---
{"handle":"qa-d7660eed41f4","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42d54266-89ec-4116-b637-6138ea0ef2e9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42d54266-89ec-4116-b637-6138ea0ef2e9"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4ea8c6f4-f050-4eba-b7ac-2ab0f8c1008e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ea8c6f4-f050-4eba-b7ac-2ab0f8c1008e
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4ea8c6f4-f050-4eba-b7ac-2ab0f8c1008e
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
correlation: qa-3a3a8146-9c99-4cb7-89d7-84abe2995fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a3a8146-9c99-4cb7-89d7-84abe2995fd4
Content-Type: application/json

--- request body ---
{"handle":"qa-b4a6ea800fe6","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a3a8146-9c99-4cb7-89d7-84abe2995fd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3a3a8146-9c99-4cb7-89d7-84abe2995fd4"}
```
