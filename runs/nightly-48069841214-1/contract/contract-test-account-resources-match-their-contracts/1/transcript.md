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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-4a736863-f531-422c-a750-b68c1b235d6e` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-f227ed55-e353-4f5d-bb6e-2212439ffd0d` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-c0edce8d-3a12-4a15-afee-910b42f4ba3a` |
| 4 | `POST /v1/auth/token` | 200 | 13 | `qa-407aa253-2fc5-4ad0-8544-c7d90d8f7352` |
| 5 | `GET /v1/accounts/me` | 200 | 8 | `qa-edac4efe-4025-4eef-8cf4-94a6cc9e2c43` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 17 | `qa-17901154-e92a-4da5-b755-ce4dc50e985e` |
| 7 | `POST /v1/auth/token` | 200 | 14 | `qa-2a808e10-a5c8-439a-b93b-c2cb4c151395` |
| 8 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b2b1a6a6-81ae-45c7-a4cd-f39616b364d3` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-991dc2d0-1fca-4d81-9bdb-4449bc7d5de7` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1d561848-3f9d-48fe-a103-1f6c69e922d4` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-6cfbba32-4728-4017-801c-02a5ffa45311` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4a736863-f531-422c-a750-b68c1b235d6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a736863-f531-422c-a750-b68c1b235d6e
Content-Type: application/json

--- request body ---
{"handle":"qa-f123f1e61394","displayName":"QA f123f1e61394","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a736863-f531-422c-a750-b68c1b235d6e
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
Location: /v1/accounts/qa-f123f1e61394
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f33e6d64-ea09-4772-a370-500350bf593f","handle":"qa-f123f1e61394","displayName":"QA f123f1e61394","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.276196433Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f227ed55-e353-4f5d-bb6e-2212439ffd0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f227ed55-e353-4f5d-bb6e-2212439ffd0d
Content-Type: application/json

--- request body ---
{"handle":"qa-5ad8b8229185","displayName":"QA 5ad8b8229185","password":"****","region":"us"}

--- response: 201 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f227ed55-e353-4f5d-bb6e-2212439ffd0d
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
Location: /v1/accounts/qa-5ad8b8229185
X-Served-Region: us
Content-Length: 181

{"id":"acc_97b33fc7-f92f-4040-97d2-ea9879564087","handle":"qa-5ad8b8229185","displayName":"QA 5ad8b8229185","region":"us","role":"user","createdAt":"2026-12-08T13:25:20.320136284Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c0edce8d-3a12-4a15-afee-910b42f4ba3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0edce8d-3a12-4a15-afee-910b42f4ba3a
Content-Type: application/json

--- request body ---
{"handle":"qa-f123f1e61394","password":"****"}

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0edce8d-3a12-4a15-afee-910b42f4ba3a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f33e6d64-ea09-4772-a370-500350bf593f"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-407aa253-2fc5-4ad0-8544-c7d90d8f7352

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-407aa253-2fc5-4ad0-8544-c7d90d8f7352
Content-Type: application/json

--- request body ---
{"handle":"qa-f123f1e61394","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-407aa253-2fc5-4ad0-8544-c7d90d8f7352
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f33e6d64-ea09-4772-a370-500350bf593f"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-edac4efe-4025-4eef-8cf4-94a6cc9e2c43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edac4efe-4025-4eef-8cf4-94a6cc9e2c43
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-edac4efe-4025-4eef-8cf4-94a6cc9e2c43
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

{"id":"acc_f33e6d64-ea09-4772-a370-500350bf593f","handle":"qa-f123f1e61394","displayName":"QA f123f1e61394","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.276196433Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-5ad8b8229185
correlation: qa-17901154-e92a-4da5-b755-ce4dc50e985e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17901154-e92a-4da5-b755-ce4dc50e985e
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-17901154-e92a-4da5-b755-ce4dc50e985e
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

{"handle":"qa-5ad8b8229185","displayName":"QA 5ad8b8229185","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-2a808e10-a5c8-439a-b93b-c2cb4c151395

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a808e10-a5c8-439a-b93b-c2cb4c151395
Content-Type: application/json

--- request body ---
{"handle":"qa-5ad8b8229185","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a808e10-a5c8-439a-b93b-c2cb4c151395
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97b33fc7-f92f-4040-97d2-ea9879564087"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b2b1a6a6-81ae-45c7-a4cd-f39616b364d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2b1a6a6-81ae-45c7-a4cd-f39616b364d3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b2b1a6a6-81ae-45c7-a4cd-f39616b364d3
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
correlation: qa-991dc2d0-1fca-4d81-9bdb-4449bc7d5de7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-991dc2d0-1fca-4d81-9bdb-4449bc7d5de7
Content-Type: application/json

--- request body ---
{"handle":"qa-5ad8b8229185","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-991dc2d0-1fca-4d81-9bdb-4449bc7d5de7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-991dc2d0-1fca-4d81-9bdb-4449bc7d5de7"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1d561848-3f9d-48fe-a103-1f6c69e922d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d561848-3f9d-48fe-a103-1f6c69e922d4
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1d561848-3f9d-48fe-a103-1f6c69e922d4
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
correlation: qa-6cfbba32-4728-4017-801c-02a5ffa45311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cfbba32-4728-4017-801c-02a5ffa45311
Content-Type: application/json

--- request body ---
{"handle":"qa-f123f1e61394","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6cfbba32-4728-4017-801c-02a5ffa45311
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6cfbba32-4728-4017-801c-02a5ffa45311"}
```
