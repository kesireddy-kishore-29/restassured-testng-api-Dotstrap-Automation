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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-557f52a7-7c4c-4532-b380-8c8bf6bf4c40` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-03d4373b-820c-45ff-b807-0ccb3137aaff` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-1f5beb78-b0b4-4742-9943-afe2a79b9d49` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-75693463-e9c4-4840-aaab-acd40d06d9a4` |
| 5 | `GET /v1/accounts/me` | 200 | 5 | `qa-2c71f3cc-1d03-425f-9eb9-b4040dccd894` |
| 6 | `GET /v1/accounts/me` | 401 | 5 | `qa-e24bc5d3-0549-4403-8b5e-80c44cf50154` |
| 7 | `GET /v1/accounts/me` | 401 | 4 | `qa-665cd285-6629-4332-90bc-60b89b61290d` |
| 8 | `POST /v1/auth/token` | 200 | 7 | `qa-eb61eb7c-cce0-4c82-aa2d-f0c9b5e28511` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-073ced74-89bc-428a-8e9f-a577496ca288` |
| 10 | `POST /v1/auth/token` | 401 | 4 | `qa-6da940a4-3e8c-4572-81af-f86cf6c7b9f2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-557f52a7-7c4c-4532-b380-8c8bf6bf4c40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-557f52a7-7c4c-4532-b380-8c8bf6bf4c40
Content-Type: application/json

--- request body ---
{"handle":"qa-0bfbdc3005f3","displayName":"QA 0bfbdc3005f3","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-557f52a7-7c4c-4532-b380-8c8bf6bf4c40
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
Location: /v1/accounts/qa-0bfbdc3005f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29ed42f4-5957-496d-ada8-a51b31599ae3","handle":"qa-0bfbdc3005f3","displayName":"QA 0bfbdc3005f3","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.561732678Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-03d4373b-820c-45ff-b807-0ccb3137aaff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03d4373b-820c-45ff-b807-0ccb3137aaff
Content-Type: application/json

--- request body ---
{"handle":"qa-0bfbdc3005f3","password":"****","ttlSeconds":1}

--- response: 200 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-03d4373b-820c-45ff-b807-0ccb3137aaff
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_29ed42f4-5957-496d-ada8-a51b31599ae3"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-1f5beb78-b0b4-4742-9943-afe2a79b9d49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f5beb78-b0b4-4742-9943-afe2a79b9d49
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f5beb78-b0b4-4742-9943-afe2a79b9d49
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

{"id":"acc_29ed42f4-5957-496d-ada8-a51b31599ae3","handle":"qa-0bfbdc3005f3","displayName":"QA 0bfbdc3005f3","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.561732678Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-75693463-e9c4-4840-aaab-acd40d06d9a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75693463-e9c4-4840-aaab-acd40d06d9a4
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-75693463-e9c4-4840-aaab-acd40d06d9a4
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

{"id":"acc_29ed42f4-5957-496d-ada8-a51b31599ae3","handle":"qa-0bfbdc3005f3","displayName":"QA 0bfbdc3005f3","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.561732678Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-2c71f3cc-1d03-425f-9eb9-b4040dccd894

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c71f3cc-1d03-425f-9eb9-b4040dccd894
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c71f3cc-1d03-425f-9eb9-b4040dccd894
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

{"id":"acc_29ed42f4-5957-496d-ada8-a51b31599ae3","handle":"qa-0bfbdc3005f3","displayName":"QA 0bfbdc3005f3","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.561732678Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-e24bc5d3-0549-4403-8b5e-80c44cf50154

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e24bc5d3-0549-4403-8b5e-80c44cf50154
Content-Type: application/json

--- response: 401 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e24bc5d3-0549-4403-8b5e-80c44cf50154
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-e24bc5d3-0549-4403-8b5e-80c44cf50154"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-665cd285-6629-4332-90bc-60b89b61290d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-665cd285-6629-4332-90bc-60b89b61290d
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-665cd285-6629-4332-90bc-60b89b61290d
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-665cd285-6629-4332-90bc-60b89b61290d"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-eb61eb7c-cce0-4c82-aa2d-f0c9b5e28511

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb61eb7c-cce0-4c82-aa2d-f0c9b5e28511
Content-Type: application/json

--- request body ---
{"handle":"qa-0bfbdc3005f3","password":"****"}

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb61eb7c-cce0-4c82-aa2d-f0c9b5e28511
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29ed42f4-5957-496d-ada8-a51b31599ae3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-073ced74-89bc-428a-8e9f-a577496ca288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-073ced74-89bc-428a-8e9f-a577496ca288
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-073ced74-89bc-428a-8e9f-a577496ca288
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
correlation: qa-6da940a4-3e8c-4572-81af-f86cf6c7b9f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6da940a4-3e8c-4572-81af-f86cf6c7b9f2
Content-Type: application/json

--- request body ---
{"handle":"qa-0bfbdc3005f3","password":"****"}

--- response: 401 in 4 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6da940a4-3e8c-4572-81af-f86cf6c7b9f2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6da940a4-3e8c-4572-81af-f86cf6c7b9f2"}
```
