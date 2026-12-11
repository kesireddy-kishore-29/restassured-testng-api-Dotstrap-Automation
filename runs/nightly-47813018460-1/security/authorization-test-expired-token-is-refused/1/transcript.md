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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-69b93311-8b89-40e5-b808-8fceb4031683` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-78e87420-1bf1-4fed-8e67-5add2b26d254` |
| 3 | `GET /v1/accounts/me` | 200 | 18 | `qa-8bf993f6-0949-473f-bd47-a2a0785c8025` |
| 4 | `GET /v1/accounts/me` | 200 | 14 | `qa-b53b363f-d4b0-44dd-88bc-7d70f7372ecd` |
| 5 | `GET /v1/accounts/me` | 200 | 16 | `qa-d3550516-f139-4e9b-b754-f9b23bef9d08` |
| 6 | `GET /v1/accounts/me` | 401 | 9 | `qa-35efe4f4-8849-4895-bdb2-e8fb75c569bb` |
| 7 | `GET /v1/accounts/me` | 401 | 6 | `qa-002992b5-2135-4f14-a8af-de7837ff019d` |
| 8 | `POST /v1/auth/token` | 200 | 10 | `qa-e26dfcc1-5671-4877-8fb8-0d9d4cc3322c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-a88c0090-0266-4688-bfe4-0e022b6c2998` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-f7e7342c-e751-4e6f-8db7-ba7d38aa1af5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-69b93311-8b89-40e5-b808-8fceb4031683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69b93311-8b89-40e5-b808-8fceb4031683
Content-Type: application/json

--- request body ---
{"handle":"qa-3012a4b774c5","displayName":"QA 3012a4b774c5","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-69b93311-8b89-40e5-b808-8fceb4031683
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
Location: /v1/accounts/qa-3012a4b774c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4dacbe5f-9650-45f5-a5de-2c246cc8f6c3","handle":"qa-3012a4b774c5","displayName":"QA 3012a4b774c5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.104515997Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-78e87420-1bf1-4fed-8e67-5add2b26d254

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78e87420-1bf1-4fed-8e67-5add2b26d254
Content-Type: application/json

--- request body ---
{"handle":"qa-3012a4b774c5","password":"****","ttlSeconds":1}

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-78e87420-1bf1-4fed-8e67-5add2b26d254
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
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_4dacbe5f-9650-45f5-a5de-2c246cc8f6c3"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-8bf993f6-0949-473f-bd47-a2a0785c8025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf993f6-0949-473f-bd47-a2a0785c8025
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bf993f6-0949-473f-bd47-a2a0785c8025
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

{"id":"acc_4dacbe5f-9650-45f5-a5de-2c246cc8f6c3","handle":"qa-3012a4b774c5","displayName":"QA 3012a4b774c5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.104515997Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-b53b363f-d4b0-44dd-88bc-7d70f7372ecd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b53b363f-d4b0-44dd-88bc-7d70f7372ecd
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b53b363f-d4b0-44dd-88bc-7d70f7372ecd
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

{"id":"acc_4dacbe5f-9650-45f5-a5de-2c246cc8f6c3","handle":"qa-3012a4b774c5","displayName":"QA 3012a4b774c5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.104515997Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-d3550516-f139-4e9b-b754-f9b23bef9d08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3550516-f139-4e9b-b754-f9b23bef9d08
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3550516-f139-4e9b-b754-f9b23bef9d08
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

{"id":"acc_4dacbe5f-9650-45f5-a5de-2c246cc8f6c3","handle":"qa-3012a4b774c5","displayName":"QA 3012a4b774c5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.104515997Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-35efe4f4-8849-4895-bdb2-e8fb75c569bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35efe4f4-8849-4895-bdb2-e8fb75c569bb
Content-Type: application/json

--- response: 401 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-35efe4f4-8849-4895-bdb2-e8fb75c569bb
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-35efe4f4-8849-4895-bdb2-e8fb75c569bb"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-002992b5-2135-4f14-a8af-de7837ff019d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-002992b5-2135-4f14-a8af-de7837ff019d
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-002992b5-2135-4f14-a8af-de7837ff019d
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-002992b5-2135-4f14-a8af-de7837ff019d"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-e26dfcc1-5671-4877-8fb8-0d9d4cc3322c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e26dfcc1-5671-4877-8fb8-0d9d4cc3322c
Content-Type: application/json

--- request body ---
{"handle":"qa-3012a4b774c5","password":"****"}

--- response: 200 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e26dfcc1-5671-4877-8fb8-0d9d4cc3322c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4dacbe5f-9650-45f5-a5de-2c246cc8f6c3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a88c0090-0266-4688-bfe4-0e022b6c2998

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a88c0090-0266-4688-bfe4-0e022b6c2998
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a88c0090-0266-4688-bfe4-0e022b6c2998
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
correlation: qa-f7e7342c-e751-4e6f-8db7-ba7d38aa1af5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7e7342c-e751-4e6f-8db7-ba7d38aa1af5
Content-Type: application/json

--- request body ---
{"handle":"qa-3012a4b774c5","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f7e7342c-e751-4e6f-8db7-ba7d38aa1af5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f7e7342c-e751-4e6f-8db7-ba7d38aa1af5"}
```
