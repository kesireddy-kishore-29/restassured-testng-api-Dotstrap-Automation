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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-48aed001-5119-4063-bb5f-5980c5d99f54` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-6fe8adf7-8372-45d3-a9f5-d52dc362bedb` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-24e9f5cc-0f8d-47f1-b39d-b6ecd8b5b52d` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 9 | `qa-165e7bae-33a5-4aa8-8ffe-57b5b8385084` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-f914b868-c9db-4232-8125-a626d63aebee` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 5 | `qa-4f0dd57f-871f-4f43-991d-bea3e974a9d7` |
| 7 | `POST /v1/auth/token` | 200 | 13 | `qa-b8c924de-d5d6-4510-8ee8-335b96580bb3` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c4b7bdb7-d353-416a-9349-5b672f07a010` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-7700918c-0e2b-4536-8e56-85225aa55247` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-1338d14a-fe84-49db-9c96-5c2de1da0c28` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-af376055-6b7a-4827-8694-aadc74b38fc9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-48aed001-5119-4063-bb5f-5980c5d99f54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48aed001-5119-4063-bb5f-5980c5d99f54
Content-Type: application/json

--- request body ---
{"handle":"qa-1942642cd078","displayName":"QA 1942642cd078","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-48aed001-5119-4063-bb5f-5980c5d99f54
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
Location: /v1/accounts/qa-1942642cd078
X-Served-Region: eu
Content-Length: 181

{"id":"acc_715f1041-ef49-499a-afca-051954c32724","handle":"qa-1942642cd078","displayName":"QA 1942642cd078","region":"eu","role":"user","createdAt":"2026-12-10T16:58:16.161640970Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6fe8adf7-8372-45d3-a9f5-d52dc362bedb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe8adf7-8372-45d3-a9f5-d52dc362bedb
Content-Type: application/json

--- request body ---
{"handle":"qa-f3517abb896a","displayName":"QA f3517abb896a","password":"****","region":"us"}

--- response: 201 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe8adf7-8372-45d3-a9f5-d52dc362bedb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-f3517abb896a
X-Served-Region: us
Content-Length: 181

{"id":"acc_463c7437-6836-48c2-ba0c-d81130cb2984","handle":"qa-f3517abb896a","displayName":"QA f3517abb896a","region":"us","role":"user","createdAt":"2026-12-10T16:58:16.185854029Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-24e9f5cc-0f8d-47f1-b39d-b6ecd8b5b52d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24e9f5cc-0f8d-47f1-b39d-b6ecd8b5b52d
Content-Type: application/json

--- request body ---
{"handle":"qa-1942642cd078","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-24e9f5cc-0f8d-47f1-b39d-b6ecd8b5b52d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_715f1041-ef49-499a-afca-051954c32724"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-f3517abb896a
correlation: qa-165e7bae-33a5-4aa8-8ffe-57b5b8385084

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-165e7bae-33a5-4aa8-8ffe-57b5b8385084
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-165e7bae-33a5-4aa8-8ffe-57b5b8385084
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

{"handle":"qa-f3517abb896a","displayName":"QA f3517abb896a","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-f3517abb896a
correlation: qa-f914b868-c9db-4232-8125-a626d63aebee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f914b868-c9db-4232-8125-a626d63aebee
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f914b868-c9db-4232-8125-a626d63aebee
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

{"handle":"qa-f3517abb896a","displayName":"QA f3517abb896a","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-f3517abb896a
correlation: qa-4f0dd57f-871f-4f43-991d-bea3e974a9d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f0dd57f-871f-4f43-991d-bea3e974a9d7
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f0dd57f-871f-4f43-991d-bea3e974a9d7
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

{"handle":"qa-f3517abb896a","displayName":"QA f3517abb896a","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b8c924de-d5d6-4510-8ee8-335b96580bb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8c924de-d5d6-4510-8ee8-335b96580bb3
Content-Type: application/json

--- request body ---
{"handle":"qa-f3517abb896a","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8c924de-d5d6-4510-8ee8-335b96580bb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_463c7437-6836-48c2-ba0c-d81130cb2984"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c4b7bdb7-d353-416a-9349-5b672f07a010

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4b7bdb7-d353-416a-9349-5b672f07a010
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c4b7bdb7-d353-416a-9349-5b672f07a010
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
correlation: qa-7700918c-0e2b-4536-8e56-85225aa55247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7700918c-0e2b-4536-8e56-85225aa55247
Content-Type: application/json

--- request body ---
{"handle":"qa-f3517abb896a","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7700918c-0e2b-4536-8e56-85225aa55247
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7700918c-0e2b-4536-8e56-85225aa55247"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1338d14a-fe84-49db-9c96-5c2de1da0c28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1338d14a-fe84-49db-9c96-5c2de1da0c28
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1338d14a-fe84-49db-9c96-5c2de1da0c28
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
correlation: qa-af376055-6b7a-4827-8694-aadc74b38fc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af376055-6b7a-4827-8694-aadc74b38fc9
Content-Type: application/json

--- request body ---
{"handle":"qa-1942642cd078","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af376055-6b7a-4827-8694-aadc74b38fc9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af376055-6b7a-4827-8694-aadc74b38fc9"}
```
