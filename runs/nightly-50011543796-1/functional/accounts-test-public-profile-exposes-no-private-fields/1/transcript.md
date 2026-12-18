# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-54a1395c-c380-4422-b114-0d204f86d63c` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-2e245a1c-7f7a-423b-b84b-cf0a63825afe` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-ad62976c-c757-4891-a050-aa5fcd28f4c4` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-66d1a5de-2e62-4f2c-a3ba-f98d3de78c76` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-60dc9de0-4f55-4da6-8fc8-5abdf5f94648` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 5 | `qa-b09409d9-a537-4691-ab74-fc757e99ea0f` |
| 7 | `POST /v1/auth/token` | 200 | 9 | `qa-b033fce5-c95a-43c9-b89a-56efe175755b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a35519ef-c088-4dda-a753-6414e8611818` |
| 9 | `POST /v1/auth/token` | 401 | 8 | `qa-83a19b2e-ea40-47a8-b59f-a9c6296fdf39` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-341d9283-b182-4982-a1d4-09e1cf1a3f74` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-6be8a7bc-b8e7-4ae8-ab77-c11977f2ea30` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-54a1395c-c380-4422-b114-0d204f86d63c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54a1395c-c380-4422-b114-0d204f86d63c
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4f792478d7","displayName":"QA 1e4f792478d7","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-54a1395c-c380-4422-b114-0d204f86d63c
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
Location: /v1/accounts/qa-1e4f792478d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e26e0b24-e38f-4a82-9ee0-d2159500cf2d","handle":"qa-1e4f792478d7","displayName":"QA 1e4f792478d7","region":"eu","role":"user","createdAt":"2026-12-17T08:35:46.446298232Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e245a1c-7f7a-423b-b84b-cf0a63825afe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e245a1c-7f7a-423b-b84b-cf0a63825afe
Content-Type: application/json

--- request body ---
{"handle":"qa-d4c0f11ab934","displayName":"QA d4c0f11ab934","password":"****","region":"us"}

--- response: 201 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e245a1c-7f7a-423b-b84b-cf0a63825afe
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
Location: /v1/accounts/qa-d4c0f11ab934
X-Served-Region: us
Content-Length: 181

{"id":"acc_70ccb3f1-4df2-4e56-b15a-bafc653936d0","handle":"qa-d4c0f11ab934","displayName":"QA d4c0f11ab934","region":"us","role":"user","createdAt":"2026-12-17T08:35:46.471449428Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ad62976c-c757-4891-a050-aa5fcd28f4c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad62976c-c757-4891-a050-aa5fcd28f4c4
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4f792478d7","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad62976c-c757-4891-a050-aa5fcd28f4c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e26e0b24-e38f-4a82-9ee0-d2159500cf2d"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-d4c0f11ab934
correlation: qa-66d1a5de-2e62-4f2c-a3ba-f98d3de78c76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66d1a5de-2e62-4f2c-a3ba-f98d3de78c76
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-66d1a5de-2e62-4f2c-a3ba-f98d3de78c76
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
Content-Length: 74

{"handle":"qa-d4c0f11ab934","displayName":"QA d4c0f11ab934","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-d4c0f11ab934
correlation: qa-60dc9de0-4f55-4da6-8fc8-5abdf5f94648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60dc9de0-4f55-4da6-8fc8-5abdf5f94648
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-60dc9de0-4f55-4da6-8fc8-5abdf5f94648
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

{"handle":"qa-d4c0f11ab934","displayName":"QA d4c0f11ab934","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-d4c0f11ab934
correlation: qa-b09409d9-a537-4691-ab74-fc757e99ea0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b09409d9-a537-4691-ab74-fc757e99ea0f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-b09409d9-a537-4691-ab74-fc757e99ea0f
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
Content-Length: 74

{"handle":"qa-d4c0f11ab934","displayName":"QA d4c0f11ab934","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b033fce5-c95a-43c9-b89a-56efe175755b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b033fce5-c95a-43c9-b89a-56efe175755b
Content-Type: application/json

--- request body ---
{"handle":"qa-d4c0f11ab934","password":"****"}

--- response: 200 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-b033fce5-c95a-43c9-b89a-56efe175755b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70ccb3f1-4df2-4e56-b15a-bafc653936d0"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a35519ef-c088-4dda-a753-6414e8611818

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a35519ef-c088-4dda-a753-6414e8611818
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a35519ef-c088-4dda-a753-6414e8611818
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
correlation: qa-83a19b2e-ea40-47a8-b59f-a9c6296fdf39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83a19b2e-ea40-47a8-b59f-a9c6296fdf39
Content-Type: application/json

--- request body ---
{"handle":"qa-d4c0f11ab934","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83a19b2e-ea40-47a8-b59f-a9c6296fdf39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-83a19b2e-ea40-47a8-b59f-a9c6296fdf39"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-341d9283-b182-4982-a1d4-09e1cf1a3f74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-341d9283-b182-4982-a1d4-09e1cf1a3f74
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-341d9283-b182-4982-a1d4-09e1cf1a3f74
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
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-6be8a7bc-b8e7-4ae8-ab77-c11977f2ea30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6be8a7bc-b8e7-4ae8-ab77-c11977f2ea30
Content-Type: application/json

--- request body ---
{"handle":"qa-1e4f792478d7","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6be8a7bc-b8e7-4ae8-ab77-c11977f2ea30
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6be8a7bc-b8e7-4ae8-ab77-c11977f2ea30"}
```
