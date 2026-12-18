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
| 1 | `POST /v1/accounts` | 201 | 311 | `qa-ef43397c-322e-4e45-9f7e-14b56c97a44a` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-14ec6b57-1262-4de2-b885-2d9d77924d13` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-84660644-1dce-4f3e-bfd5-e1afef8ecd2c` |
| 4 | `POST /v1/auth/token` | 200 | 10 | `qa-9e2f82c5-3ed1-44d3-a7d2-5153dcd6f738` |
| 5 | `GET /v1/accounts/me` | 200 | 27 | `qa-67469203-35ac-4fe3-bb49-14b1db42b017` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 16 | `qa-a7b384d5-ad6f-4b6f-8af0-285f9c6b86d1` |
| 7 | `POST /v1/auth/token` | 200 | 16 | `qa-b80065f4-d3dc-4a22-8f37-3d5f201ae8c8` |
| 8 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-2c3d098c-da95-4098-a385-bbf2e0caca70` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-e9dba596-bc03-4288-9f64-e318ad981256` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-3db5a302-14a0-44b3-996a-76dbc56c9583` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-760e0c8e-79c5-4e5d-86aa-8c138b9267c2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef43397c-322e-4e45-9f7e-14b56c97a44a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef43397c-322e-4e45-9f7e-14b56c97a44a
Content-Type: application/json

--- request body ---
{"handle":"qa-6b181a12e52f","displayName":"QA 6b181a12e52f","password":"****","region":"eu"}

--- response: 201 in 311 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef43397c-322e-4e45-9f7e-14b56c97a44a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-6b181a12e52f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cc7317bd-a310-4c6d-8162-bc834f63774a","handle":"qa-6b181a12e52f","displayName":"QA 6b181a12e52f","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.488158336Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-14ec6b57-1262-4de2-b885-2d9d77924d13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14ec6b57-1262-4de2-b885-2d9d77924d13
Content-Type: application/json

--- request body ---
{"handle":"qa-07944ed6c6e7","displayName":"QA 07944ed6c6e7","password":"****","region":"us"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-14ec6b57-1262-4de2-b885-2d9d77924d13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-07944ed6c6e7
X-Served-Region: us
Content-Length: 181

{"id":"acc_02c5c1d5-b38e-4fb1-a561-7c5baa7234fc","handle":"qa-07944ed6c6e7","displayName":"QA 07944ed6c6e7","region":"us","role":"user","createdAt":"2026-12-14T17:40:32.765539667Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-84660644-1dce-4f3e-bfd5-e1afef8ecd2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84660644-1dce-4f3e-bfd5-e1afef8ecd2c
Content-Type: application/json

--- request body ---
{"handle":"qa-6b181a12e52f","password":"****"}

--- response: 200 in 45 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-84660644-1dce-4f3e-bfd5-e1afef8ecd2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc7317bd-a310-4c6d-8162-bc834f63774a"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-9e2f82c5-3ed1-44d3-a7d2-5153dcd6f738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2f82c5-3ed1-44d3-a7d2-5153dcd6f738
Content-Type: application/json

--- request body ---
{"handle":"qa-6b181a12e52f","password":"****"}

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e2f82c5-3ed1-44d3-a7d2-5153dcd6f738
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cc7317bd-a310-4c6d-8162-bc834f63774a"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-67469203-35ac-4fe3-bb49-14b1db42b017

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67469203-35ac-4fe3-bb49-14b1db42b017
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-67469203-35ac-4fe3-bb49-14b1db42b017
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

{"id":"acc_cc7317bd-a310-4c6d-8162-bc834f63774a","handle":"qa-6b181a12e52f","displayName":"QA 6b181a12e52f","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.488158336Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-07944ed6c6e7
correlation: qa-a7b384d5-ad6f-4b6f-8af0-285f9c6b86d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7b384d5-ad6f-4b6f-8af0-285f9c6b86d1
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7b384d5-ad6f-4b6f-8af0-285f9c6b86d1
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

{"handle":"qa-07944ed6c6e7","displayName":"QA 07944ed6c6e7","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b80065f4-d3dc-4a22-8f37-3d5f201ae8c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b80065f4-d3dc-4a22-8f37-3d5f201ae8c8
Content-Type: application/json

--- request body ---
{"handle":"qa-07944ed6c6e7","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b80065f4-d3dc-4a22-8f37-3d5f201ae8c8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_02c5c1d5-b38e-4fb1-a561-7c5baa7234fc"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2c3d098c-da95-4098-a385-bbf2e0caca70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c3d098c-da95-4098-a385-bbf2e0caca70
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2c3d098c-da95-4098-a385-bbf2e0caca70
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
correlation: qa-e9dba596-bc03-4288-9f64-e318ad981256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9dba596-bc03-4288-9f64-e318ad981256
Content-Type: application/json

--- request body ---
{"handle":"qa-07944ed6c6e7","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e9dba596-bc03-4288-9f64-e318ad981256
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e9dba596-bc03-4288-9f64-e318ad981256"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3db5a302-14a0-44b3-996a-76dbc56c9583

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3db5a302-14a0-44b3-996a-76dbc56c9583
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3db5a302-14a0-44b3-996a-76dbc56c9583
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
correlation: qa-760e0c8e-79c5-4e5d-86aa-8c138b9267c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-760e0c8e-79c5-4e5d-86aa-8c138b9267c2
Content-Type: application/json

--- request body ---
{"handle":"qa-6b181a12e52f","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-760e0c8e-79c5-4e5d-86aa-8c138b9267c2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-760e0c8e-79c5-4e5d-86aa-8c138b9267c2"}
```
