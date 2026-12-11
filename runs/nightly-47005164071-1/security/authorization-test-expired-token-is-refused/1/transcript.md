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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-d6f5491f-2326-4d06-aed3-e494febd51a6` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-d801bc74-51ab-4b51-aeba-d6c7afbe2c37` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-2ce910ba-c48a-4362-8626-8ebc81d3ba64` |
| 4 | `GET /v1/accounts/me` | 200 | 16 | `qa-02ed14ab-bb21-4210-83ab-af134c9b9520` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-6f7b0cf2-9b17-4fba-a7fc-aaadb78c4ef6` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-329682c9-6b6f-4fba-af0e-b20f1f139ac3` |
| 7 | `GET /v1/accounts/me` | 401 | 6 | `qa-5d5c369d-d6c1-410c-9d7c-54594aebf101` |
| 8 | `POST /v1/auth/token` | 200 | 12 | `qa-78bed992-6b6e-4059-b6cd-d1bb4e3ed732` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-5a897e9f-c0a9-475f-85fe-6c6748e14732` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-891dc673-f431-44f5-8cad-16cbd27d277c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d6f5491f-2326-4d06-aed3-e494febd51a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6f5491f-2326-4d06-aed3-e494febd51a6
Content-Type: application/json

--- request body ---
{"handle":"qa-9b5e89790d8d","displayName":"QA 9b5e89790d8d","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6f5491f-2326-4d06-aed3-e494febd51a6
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
Location: /v1/accounts/qa-9b5e89790d8d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b777c20c-646d-40e2-9360-7ce4ddb2af7c","handle":"qa-9b5e89790d8d","displayName":"QA 9b5e89790d8d","region":"eu","role":"user","createdAt":"2026-12-03T00:40:48.833350067Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d801bc74-51ab-4b51-aeba-d6c7afbe2c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d801bc74-51ab-4b51-aeba-d6c7afbe2c37
Content-Type: application/json

--- request body ---
{"handle":"qa-9b5e89790d8d","password":"****","ttlSeconds":1}

--- response: 200 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d801bc74-51ab-4b51-aeba-d6c7afbe2c37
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_b777c20c-646d-40e2-9360-7ce4ddb2af7c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-2ce910ba-c48a-4362-8626-8ebc81d3ba64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ce910ba-c48a-4362-8626-8ebc81d3ba64
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ce910ba-c48a-4362-8626-8ebc81d3ba64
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

{"id":"acc_b777c20c-646d-40e2-9360-7ce4ddb2af7c","handle":"qa-9b5e89790d8d","displayName":"QA 9b5e89790d8d","region":"eu","role":"user","createdAt":"2026-12-03T00:40:48.833350067Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-02ed14ab-bb21-4210-83ab-af134c9b9520

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02ed14ab-bb21-4210-83ab-af134c9b9520
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-02ed14ab-bb21-4210-83ab-af134c9b9520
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

{"id":"acc_b777c20c-646d-40e2-9360-7ce4ddb2af7c","handle":"qa-9b5e89790d8d","displayName":"QA 9b5e89790d8d","region":"eu","role":"user","createdAt":"2026-12-03T00:40:48.833350067Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-6f7b0cf2-9b17-4fba-a7fc-aaadb78c4ef6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f7b0cf2-9b17-4fba-a7fc-aaadb78c4ef6
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f7b0cf2-9b17-4fba-a7fc-aaadb78c4ef6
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

{"id":"acc_b777c20c-646d-40e2-9360-7ce4ddb2af7c","handle":"qa-9b5e89790d8d","displayName":"QA 9b5e89790d8d","region":"eu","role":"user","createdAt":"2026-12-03T00:40:48.833350067Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-329682c9-6b6f-4fba-af0e-b20f1f139ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-329682c9-6b6f-4fba-af0e-b20f1f139ac3
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-329682c9-6b6f-4fba-af0e-b20f1f139ac3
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-329682c9-6b6f-4fba-af0e-b20f1f139ac3"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-5d5c369d-d6c1-410c-9d7c-54594aebf101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d5c369d-d6c1-410c-9d7c-54594aebf101
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d5c369d-d6c1-410c-9d7c-54594aebf101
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-5d5c369d-d6c1-410c-9d7c-54594aebf101"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-78bed992-6b6e-4059-b6cd-d1bb4e3ed732

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78bed992-6b6e-4059-b6cd-d1bb4e3ed732
Content-Type: application/json

--- request body ---
{"handle":"qa-9b5e89790d8d","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-78bed992-6b6e-4059-b6cd-d1bb4e3ed732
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b777c20c-646d-40e2-9360-7ce4ddb2af7c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a897e9f-c0a9-475f-85fe-6c6748e14732

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a897e9f-c0a9-475f-85fe-6c6748e14732
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a897e9f-c0a9-475f-85fe-6c6748e14732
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
correlation: qa-891dc673-f431-44f5-8cad-16cbd27d277c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-891dc673-f431-44f5-8cad-16cbd27d277c
Content-Type: application/json

--- request body ---
{"handle":"qa-9b5e89790d8d","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-891dc673-f431-44f5-8cad-16cbd27d277c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-891dc673-f431-44f5-8cad-16cbd27d277c"}
```
