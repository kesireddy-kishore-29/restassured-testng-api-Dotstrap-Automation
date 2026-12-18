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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-80e00075-014f-4653-82ce-e2f7a0b07bbd` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-b4bf27c5-1dc2-4751-96da-0b3678d78746` |
| 3 | `GET /v1/accounts/me` | 200 | 13 | `qa-6e2e43ec-8a24-44be-8372-b89d5e5b7221` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-6e9c57b3-d028-4279-9200-c90dd2de78f0` |
| 5 | `GET /v1/accounts/me` | 200 | 12 | `qa-c38c349d-302a-4995-bf33-57fa70476824` |
| 6 | `GET /v1/accounts/me` | 401 | 6 | `qa-e48e92e1-0524-45c1-8261-0a797c87049a` |
| 7 | `GET /v1/accounts/me` | 401 | 6 | `qa-609f115b-2561-4afe-8b56-7442503b018f` |
| 8 | `POST /v1/auth/token` | 200 | 12 | `qa-8c1fdf78-b14f-4864-b2c2-418412725fd5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ce8b6162-b712-40fe-95ce-cd64d89ed242` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-f8326d51-f5d0-4bb0-a303-cba00ea83146` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-80e00075-014f-4653-82ce-e2f7a0b07bbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80e00075-014f-4653-82ce-e2f7a0b07bbd
Content-Type: application/json

--- request body ---
{"handle":"qa-6fa7b1b04d4e","displayName":"QA 6fa7b1b04d4e","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-80e00075-014f-4653-82ce-e2f7a0b07bbd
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
Location: /v1/accounts/qa-6fa7b1b04d4e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8cab1aeb-8850-493b-be08-ed7a657b9b0b","handle":"qa-6fa7b1b04d4e","displayName":"QA 6fa7b1b04d4e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.782915643Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b4bf27c5-1dc2-4751-96da-0b3678d78746

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4bf27c5-1dc2-4751-96da-0b3678d78746
Content-Type: application/json

--- request body ---
{"handle":"qa-6fa7b1b04d4e","password":"****","ttlSeconds":1}

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4bf27c5-1dc2-4751-96da-0b3678d78746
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_8cab1aeb-8850-493b-be08-ed7a657b9b0b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e2e43ec-8a24-44be-8372-b89d5e5b7221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e2e43ec-8a24-44be-8372-b89d5e5b7221
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e2e43ec-8a24-44be-8372-b89d5e5b7221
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

{"id":"acc_8cab1aeb-8850-493b-be08-ed7a657b9b0b","handle":"qa-6fa7b1b04d4e","displayName":"QA 6fa7b1b04d4e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.782915643Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6e9c57b3-d028-4279-9200-c90dd2de78f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e9c57b3-d028-4279-9200-c90dd2de78f0
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e9c57b3-d028-4279-9200-c90dd2de78f0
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

{"id":"acc_8cab1aeb-8850-493b-be08-ed7a657b9b0b","handle":"qa-6fa7b1b04d4e","displayName":"QA 6fa7b1b04d4e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.782915643Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-c38c349d-302a-4995-bf33-57fa70476824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38c349d-302a-4995-bf33-57fa70476824
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-c38c349d-302a-4995-bf33-57fa70476824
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

{"id":"acc_8cab1aeb-8850-493b-be08-ed7a657b9b0b","handle":"qa-6fa7b1b04d4e","displayName":"QA 6fa7b1b04d4e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.782915643Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-e48e92e1-0524-45c1-8261-0a797c87049a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e48e92e1-0524-45c1-8261-0a797c87049a
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e48e92e1-0524-45c1-8261-0a797c87049a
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-e48e92e1-0524-45c1-8261-0a797c87049a"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-609f115b-2561-4afe-8b56-7442503b018f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-609f115b-2561-4afe-8b56-7442503b018f
Content-Type: application/json

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-609f115b-2561-4afe-8b56-7442503b018f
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-609f115b-2561-4afe-8b56-7442503b018f"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-8c1fdf78-b14f-4864-b2c2-418412725fd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c1fdf78-b14f-4864-b2c2-418412725fd5
Content-Type: application/json

--- request body ---
{"handle":"qa-6fa7b1b04d4e","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c1fdf78-b14f-4864-b2c2-418412725fd5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8cab1aeb-8850-493b-be08-ed7a657b9b0b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce8b6162-b712-40fe-95ce-cd64d89ed242

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce8b6162-b712-40fe-95ce-cd64d89ed242
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce8b6162-b712-40fe-95ce-cd64d89ed242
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
correlation: qa-f8326d51-f5d0-4bb0-a303-cba00ea83146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8326d51-f5d0-4bb0-a303-cba00ea83146
Content-Type: application/json

--- request body ---
{"handle":"qa-6fa7b1b04d4e","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8326d51-f5d0-4bb0-a303-cba00ea83146
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f8326d51-f5d0-4bb0-a303-cba00ea83146"}
```
