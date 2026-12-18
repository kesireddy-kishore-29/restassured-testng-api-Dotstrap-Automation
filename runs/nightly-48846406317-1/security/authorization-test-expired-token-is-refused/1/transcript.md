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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-cfc7fdb2-b639-4a24-91eb-1a892be0dba8` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-db83ceee-da8b-469c-8a85-e73cef57899b` |
| 3 | `GET /v1/accounts/me` | 200 | 14 | `qa-753d0116-035b-443d-b1eb-eeddb5028a15` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-ed3c1d01-62c9-4390-8569-e29ed5e4f964` |
| 5 | `GET /v1/accounts/me` | 200 | 6 | `qa-bc7d160a-34ed-4933-a681-9665c0730181` |
| 6 | `GET /v1/accounts/me` | 401 | 7 | `qa-f4a3448e-b029-491b-b2e0-6897e28b9644` |
| 7 | `GET /v1/accounts/me` | 401 | 8 | `qa-b2e91911-4a2e-4b35-aaa6-1881772f6aa2` |
| 8 | `POST /v1/auth/token` | 200 | 10 | `qa-df2db75c-621e-4634-a229-56025ca0d4e0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-b148c2eb-024d-4131-b8d3-2f4c34908c95` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-09c2541a-b6af-4f65-8e86-2ba8db7fb5c6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cfc7fdb2-b639-4a24-91eb-1a892be0dba8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfc7fdb2-b639-4a24-91eb-1a892be0dba8
Content-Type: application/json

--- request body ---
{"handle":"qa-8f4de6485160","displayName":"QA 8f4de6485160","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfc7fdb2-b639-4a24-91eb-1a892be0dba8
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
Location: /v1/accounts/qa-8f4de6485160
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b748bb7-97ef-453a-9612-f0c2de7e2670","handle":"qa-8f4de6485160","displayName":"QA 8f4de6485160","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.025774609Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-db83ceee-da8b-469c-8a85-e73cef57899b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db83ceee-da8b-469c-8a85-e73cef57899b
Content-Type: application/json

--- request body ---
{"handle":"qa-8f4de6485160","password":"****","ttlSeconds":1}

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-db83ceee-da8b-469c-8a85-e73cef57899b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_5b748bb7-97ef-453a-9612-f0c2de7e2670"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-753d0116-035b-443d-b1eb-eeddb5028a15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-753d0116-035b-443d-b1eb-eeddb5028a15
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-753d0116-035b-443d-b1eb-eeddb5028a15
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

{"id":"acc_5b748bb7-97ef-453a-9612-f0c2de7e2670","handle":"qa-8f4de6485160","displayName":"QA 8f4de6485160","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.025774609Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-ed3c1d01-62c9-4390-8569-e29ed5e4f964

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed3c1d01-62c9-4390-8569-e29ed5e4f964
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed3c1d01-62c9-4390-8569-e29ed5e4f964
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

{"id":"acc_5b748bb7-97ef-453a-9612-f0c2de7e2670","handle":"qa-8f4de6485160","displayName":"QA 8f4de6485160","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.025774609Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-bc7d160a-34ed-4933-a681-9665c0730181

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc7d160a-34ed-4933-a681-9665c0730181
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc7d160a-34ed-4933-a681-9665c0730181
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

{"id":"acc_5b748bb7-97ef-453a-9612-f0c2de7e2670","handle":"qa-8f4de6485160","displayName":"QA 8f4de6485160","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.025774609Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-f4a3448e-b029-491b-b2e0-6897e28b9644

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4a3448e-b029-491b-b2e0-6897e28b9644
Content-Type: application/json

--- response: 401 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4a3448e-b029-491b-b2e0-6897e28b9644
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-f4a3448e-b029-491b-b2e0-6897e28b9644"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-b2e91911-4a2e-4b35-aaa6-1881772f6aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2e91911-4a2e-4b35-aaa6-1881772f6aa2
Content-Type: application/json

--- response: 401 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2e91911-4a2e-4b35-aaa6-1881772f6aa2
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-b2e91911-4a2e-4b35-aaa6-1881772f6aa2"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-df2db75c-621e-4634-a229-56025ca0d4e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df2db75c-621e-4634-a229-56025ca0d4e0
Content-Type: application/json

--- request body ---
{"handle":"qa-8f4de6485160","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-df2db75c-621e-4634-a229-56025ca0d4e0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b748bb7-97ef-453a-9612-f0c2de7e2670"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b148c2eb-024d-4131-b8d3-2f4c34908c95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b148c2eb-024d-4131-b8d3-2f4c34908c95
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b148c2eb-024d-4131-b8d3-2f4c34908c95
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
correlation: qa-09c2541a-b6af-4f65-8e86-2ba8db7fb5c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09c2541a-b6af-4f65-8e86-2ba8db7fb5c6
Content-Type: application/json

--- request body ---
{"handle":"qa-8f4de6485160","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09c2541a-b6af-4f65-8e86-2ba8db7fb5c6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-09c2541a-b6af-4f65-8e86-2ba8db7fb5c6"}
```
