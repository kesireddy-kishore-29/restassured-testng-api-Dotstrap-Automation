# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-2a2be63b-5a9e-4e3c-9073-acb1a2c3725d` |
| 2 | `POST /v1/accounts` | 201 | 9 | `qa-ecfcbdf2-126b-47eb-b8db-b9e0f9cf6717` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-34bd4025-b114-409b-acb5-e176309eb99e` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-da2be422-ec4b-40e7-a58c-4b416ae547f8` |
| 5 | `POST /v1/auth/token` | 200 | 17 | `qa-61b72f20-c28d-4c03-8e09-0c8f0d8c6dc2` |
| 6 | `GET /v1/admin/stats` | 200 | 13 | `qa-e6cb3730-1df1-4c8c-90a4-bb914b9d3c2a` |
| 7 | `POST /v1/auth/token` | 200 | 12 | `qa-acf9b916-92eb-4d87-ac40-454aee7280d8` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f9d218ce-d869-4f3b-b738-7cabd1a4feee` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-3b030ddb-4b63-4f57-b716-e120c6bca481` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-91c773b6-cdf4-431e-9027-de961d997b97` |
| 11 | `POST /v1/auth/token` | 401 | 3 | `qa-e5d88e8e-6387-4316-b220-2eef645be36b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2a2be63b-5a9e-4e3c-9073-acb1a2c3725d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a2be63b-5a9e-4e3c-9073-acb1a2c3725d
Content-Type: application/json

--- request body ---
{"handle":"qa-80e805bb76b2","displayName":"QA 80e805bb76b2","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a2be63b-5a9e-4e3c-9073-acb1a2c3725d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Location: /v1/accounts/qa-80e805bb76b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f92f7451-3c45-4dfc-8510-e008fed0b56f","handle":"qa-80e805bb76b2","displayName":"QA 80e805bb76b2","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.777660627Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ecfcbdf2-126b-47eb-b8db-b9e0f9cf6717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecfcbdf2-126b-47eb-b8db-b9e0f9cf6717
Content-Type: application/json

--- request body ---
{"handle":"qa-db09b50cca3f","displayName":"QA db09b50cca3f","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecfcbdf2-126b-47eb-b8db-b9e0f9cf6717
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 7
Location: /v1/accounts/qa-db09b50cca3f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ed0e1b5-728e-42bb-b5ec-f06442619d8c","handle":"qa-db09b50cca3f","displayName":"QA db09b50cca3f","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.798996902Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-34bd4025-b114-409b-acb5-e176309eb99e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34bd4025-b114-409b-acb5-e176309eb99e
Content-Type: application/json

--- request body ---
{"handle":"qa-80e805bb76b2","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-34bd4025-b114-409b-acb5-e176309eb99e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f92f7451-3c45-4dfc-8510-e008fed0b56f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-da2be422-ec4b-40e7-a58c-4b416ae547f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da2be422-ec4b-40e7-a58c-4b416ae547f8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-db09b50cca3f","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-da2be422-ec4b-40e7-a58c-4b416ae547f8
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
Location: /v1/conversations/cnv_62f18c41-e762-44a7-a2ca-0c352c5dd1ae
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_62f18c41-e762-44a7-a2ca-0c352c5dd1ae","subject":"Error contract","status":"open","region":"eu","participants":["qa-80e805bb76b2","qa-db09b50cca3f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.845082504Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-61b72f20-c28d-4c03-8e09-0c8f0d8c6dc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61b72f20-c28d-4c03-8e09-0c8f0d8c6dc2
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-61b72f20-c28d-4c03-8e09-0c8f0d8c6dc2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a0926da-5b0b-4483-a4cc-1ae6f373fa98"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-e6cb3730-1df1-4c8c-90a4-bb914b9d3c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6cb3730-1df1-4c8c-90a4-bb914b9d3c2a
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6cb3730-1df1-4c8c-90a4-bb914b9d3c2a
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
Content-Length: 46

{"accounts":9,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-acf9b916-92eb-4d87-ac40-454aee7280d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acf9b916-92eb-4d87-ac40-454aee7280d8
Content-Type: application/json

--- request body ---
{"handle":"qa-db09b50cca3f","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-acf9b916-92eb-4d87-ac40-454aee7280d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ed0e1b5-728e-42bb-b5ec-f06442619d8c"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9d218ce-d869-4f3b-b738-7cabd1a4feee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9d218ce-d869-4f3b-b738-7cabd1a4feee
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9d218ce-d869-4f3b-b738-7cabd1a4feee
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3b030ddb-4b63-4f57-b716-e120c6bca481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b030ddb-4b63-4f57-b716-e120c6bca481
Content-Type: application/json

--- request body ---
{"handle":"qa-db09b50cca3f","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b030ddb-4b63-4f57-b716-e120c6bca481
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b030ddb-4b63-4f57-b716-e120c6bca481"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-91c773b6-cdf4-431e-9027-de961d997b97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91c773b6-cdf4-431e-9027-de961d997b97
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: text/plain
X-Correlation-Id: qa-91c773b6-cdf4-431e-9027-de961d997b97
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-e5d88e8e-6387-4316-b220-2eef645be36b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5d88e8e-6387-4316-b220-2eef645be36b
Content-Type: application/json

--- request body ---
{"handle":"qa-80e805bb76b2","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 06 Dec 2026 10:33:04 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5d88e8e-6387-4316-b220-2eef645be36b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5d88e8e-6387-4316-b220-2eef645be36b"}
```
