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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-91e36a47-4051-47a8-b6c1-f857aa845ead` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-1d3354d8-5815-48fc-ad9e-2efd5c38740e` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-c9788b7e-5d03-4e57-ae99-456b5a980fc3` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-ff48a0b2-7cee-4075-8784-daa9e911bb46` |
| 5 | `GET /v1/accounts/me` | 200 | 9 | `qa-2e1535f0-4e09-475c-987a-cc61a9004c08` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-792e8c94-4606-44d9-bbd9-938db68d7687` |
| 7 | `POST /v1/auth/token` | 200 | 14 | `qa-c923e0ba-3116-4be9-8bb5-5a29a9248a79` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-ae9b9ed5-e467-4456-a6a8-bf84f7a29739` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-bc1e77d5-b6c1-4d4c-9e88-60cdc604f4f4` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0a336b8b-440e-496a-bc9c-4c61d0bddd28` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-1aa7614e-4365-4d35-8e7a-a9d955477bb6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-91e36a47-4051-47a8-b6c1-f857aa845ead

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91e36a47-4051-47a8-b6c1-f857aa845ead
Content-Type: application/json

--- request body ---
{"handle":"qa-26ece1283eca","displayName":"QA 26ece1283eca","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-91e36a47-4051-47a8-b6c1-f857aa845ead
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
Location: /v1/accounts/qa-26ece1283eca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68a7de64-b095-44f7-8af7-9e48df9e43df","handle":"qa-26ece1283eca","displayName":"QA 26ece1283eca","region":"eu","role":"user","createdAt":"2026-12-05T10:53:45.058418640Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1d3354d8-5815-48fc-ad9e-2efd5c38740e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d3354d8-5815-48fc-ad9e-2efd5c38740e
Content-Type: application/json

--- request body ---
{"handle":"qa-a09c33997c82","displayName":"QA a09c33997c82","password":"****","region":"us"}

--- response: 201 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d3354d8-5815-48fc-ad9e-2efd5c38740e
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
Location: /v1/accounts/qa-a09c33997c82
X-Served-Region: us
Content-Length: 181

{"id":"acc_cac1ccef-be48-46db-af89-56b61ffaa7d5","handle":"qa-a09c33997c82","displayName":"QA a09c33997c82","region":"us","role":"user","createdAt":"2026-12-05T10:53:45.089605413Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c9788b7e-5d03-4e57-ae99-456b5a980fc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9788b7e-5d03-4e57-ae99-456b5a980fc3
Content-Type: application/json

--- request body ---
{"handle":"qa-26ece1283eca","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9788b7e-5d03-4e57-ae99-456b5a980fc3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68a7de64-b095-44f7-8af7-9e48df9e43df"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ff48a0b2-7cee-4075-8784-daa9e911bb46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff48a0b2-7cee-4075-8784-daa9e911bb46
Content-Type: application/json

--- request body ---
{"handle":"qa-26ece1283eca","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff48a0b2-7cee-4075-8784-daa9e911bb46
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68a7de64-b095-44f7-8af7-9e48df9e43df"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-2e1535f0-4e09-475c-987a-cc61a9004c08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e1535f0-4e09-475c-987a-cc61a9004c08
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e1535f0-4e09-475c-987a-cc61a9004c08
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

{"id":"acc_68a7de64-b095-44f7-8af7-9e48df9e43df","handle":"qa-26ece1283eca","displayName":"QA 26ece1283eca","region":"eu","role":"user","createdAt":"2026-12-05T10:53:45.058418640Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-a09c33997c82
correlation: qa-792e8c94-4606-44d9-bbd9-938db68d7687

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-792e8c94-4606-44d9-bbd9-938db68d7687
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-792e8c94-4606-44d9-bbd9-938db68d7687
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

{"handle":"qa-a09c33997c82","displayName":"QA a09c33997c82","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-c923e0ba-3116-4be9-8bb5-5a29a9248a79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c923e0ba-3116-4be9-8bb5-5a29a9248a79
Content-Type: application/json

--- request body ---
{"handle":"qa-a09c33997c82","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-c923e0ba-3116-4be9-8bb5-5a29a9248a79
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cac1ccef-be48-46db-af89-56b61ffaa7d5"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae9b9ed5-e467-4456-a6a8-bf84f7a29739

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae9b9ed5-e467-4456-a6a8-bf84f7a29739
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae9b9ed5-e467-4456-a6a8-bf84f7a29739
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
correlation: qa-bc1e77d5-b6c1-4d4c-9e88-60cdc604f4f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc1e77d5-b6c1-4d4c-9e88-60cdc604f4f4
Content-Type: application/json

--- request body ---
{"handle":"qa-a09c33997c82","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc1e77d5-b6c1-4d4c-9e88-60cdc604f4f4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc1e77d5-b6c1-4d4c-9e88-60cdc604f4f4"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a336b8b-440e-496a-bc9c-4c61d0bddd28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a336b8b-440e-496a-bc9c-4c61d0bddd28
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a336b8b-440e-496a-bc9c-4c61d0bddd28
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
correlation: qa-1aa7614e-4365-4d35-8e7a-a9d955477bb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1aa7614e-4365-4d35-8e7a-a9d955477bb6
Content-Type: application/json

--- request body ---
{"handle":"qa-26ece1283eca","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1aa7614e-4365-4d35-8e7a-a9d955477bb6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1aa7614e-4365-4d35-8e7a-a9d955477bb6"}
```
