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
| 1 | `POST /v1/accounts` | 201 | 444 | `qa-0ba2b3bc-6cbd-4006-848b-6fd06a24e25e` |
| 2 | `POST /v1/auth/token` | 200 | 46 | `qa-8cd02833-82e4-475c-af17-c3e2785b51f8` |
| 3 | `GET /v1/accounts/me` | 200 | 19 | `qa-78e0285f-509e-4967-be82-0737a09932b7` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-482e27e4-0b14-466a-a5b1-7f67744ad0ee` |
| 5 | `GET /v1/accounts/me` | 200 | 11 | `qa-b7fbc91e-bf5b-42e4-a285-76232b43b6e2` |
| 6 | `GET /v1/accounts/me` | 401 | 4 | `qa-51f28c2e-ee31-4755-bb96-0ba6d1175e5c` |
| 7 | `GET /v1/accounts/me` | 401 | 4 | `qa-0f421fce-056f-424d-9691-41e45f84a605` |
| 8 | `POST /v1/auth/token` | 200 | 10 | `qa-63e577a8-8fcd-48d5-a3d3-06bfb5646c2c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ef50b24a-e784-4b9a-b2cf-c505e36b82af` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-d427817d-a416-4950-b8a1-c645557625c9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0ba2b3bc-6cbd-4006-848b-6fd06a24e25e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ba2b3bc-6cbd-4006-848b-6fd06a24e25e
Content-Type: application/json

--- request body ---
{"handle":"qa-9cf971d6e524","displayName":"QA 9cf971d6e524","password":"****","region":"eu"}

--- response: 201 in 444 ms ---
Date: Fri, 25 Dec 2026 09:11:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ba2b3bc-6cbd-4006-848b-6fd06a24e25e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-9cf971d6e524
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9f7b066f-d20f-4788-a530-9b19722c61e8","handle":"qa-9cf971d6e524","displayName":"QA 9cf971d6e524","region":"eu","role":"user","createdAt":"2026-12-25T09:11:18.479838380Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8cd02833-82e4-475c-af17-c3e2785b51f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cd02833-82e4-475c-af17-c3e2785b51f8
Content-Type: application/json

--- request body ---
{"handle":"qa-9cf971d6e524","password":"****","ttlSeconds":1}

--- response: 200 in 46 ms ---
Date: Fri, 25 Dec 2026 09:11:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cd02833-82e4-475c-af17-c3e2785b51f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Content-Length: 151

{"accessToken":"****","tokenType":"Bearer","expiresIn":1,"accountId":"acc_9f7b066f-d20f-4788-a530-9b19722c61e8"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-78e0285f-509e-4967-be82-0737a09932b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78e0285f-509e-4967-be82-0737a09932b7
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-78e0285f-509e-4967-be82-0737a09932b7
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

{"id":"acc_9f7b066f-d20f-4788-a530-9b19722c61e8","handle":"qa-9cf971d6e524","displayName":"QA 9cf971d6e524","region":"eu","role":"user","createdAt":"2026-12-25T09:11:18.479838380Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-482e27e4-0b14-466a-a5b1-7f67744ad0ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-482e27e4-0b14-466a-a5b1-7f67744ad0ee
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-482e27e4-0b14-466a-a5b1-7f67744ad0ee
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

{"id":"acc_9f7b066f-d20f-4788-a530-9b19722c61e8","handle":"qa-9cf971d6e524","displayName":"QA 9cf971d6e524","region":"eu","role":"user","createdAt":"2026-12-25T09:11:18.479838380Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7fbc91e-bf5b-42e4-a285-76232b43b6e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7fbc91e-bf5b-42e4-a285-76232b43b6e2
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7fbc91e-bf5b-42e4-a285-76232b43b6e2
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

{"id":"acc_9f7b066f-d20f-4788-a530-9b19722c61e8","handle":"qa-9cf971d6e524","displayName":"QA 9cf971d6e524","region":"eu","role":"user","createdAt":"2026-12-25T09:11:18.479838380Z"}
```

## 6. GET /v1/accounts/me

```text
#6 GET http://localhost:7070/v1/accounts/me
correlation: qa-51f28c2e-ee31-4755-bb96-0ba6d1175e5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51f28c2e-ee31-4755-bb96-0ba6d1175e5c
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51f28c2e-ee31-4755-bb96-0ba6d1175e5c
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-51f28c2e-ee31-4755-bb96-0ba6d1175e5c"}
```

## 7. GET /v1/accounts/me

```text
#7 GET http://localhost:7070/v1/accounts/me
correlation: qa-0f421fce-056f-424d-9691-41e45f84a605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f421fce-056f-424d-9691-41e45f84a605
Content-Type: application/json

--- response: 401 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f421fce-056f-424d-9691-41e45f84a605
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

{"type":"https://reference-service.example/problems/token-expired","title":"Token expired","status":401,"detail":"Request a new token.","instance":"/v1/accounts/me","correlationId":"qa-0f421fce-056f-424d-9691-41e45f84a605"}
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-63e577a8-8fcd-48d5-a3d3-06bfb5646c2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63e577a8-8fcd-48d5-a3d3-06bfb5646c2c
Content-Type: application/json

--- request body ---
{"handle":"qa-9cf971d6e524","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-63e577a8-8fcd-48d5-a3d3-06bfb5646c2c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9f7b066f-d20f-4788-a530-9b19722c61e8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ef50b24a-e784-4b9a-b2cf-c505e36b82af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef50b24a-e784-4b9a-b2cf-c505e36b82af
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ef50b24a-e784-4b9a-b2cf-c505e36b82af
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
correlation: qa-d427817d-a416-4950-b8a1-c645557625c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d427817d-a416-4950-b8a1-c645557625c9
Content-Type: application/json

--- request body ---
{"handle":"qa-9cf971d6e524","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d427817d-a416-4950-b8a1-c645557625c9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d427817d-a416-4950-b8a1-c645557625c9"}
```
