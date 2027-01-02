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
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-c24f6a10-3531-46a2-b50f-6dc60ff928bd` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-542e2c63-5a09-451f-a3f3-8d95d9429a82` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-e9da4c46-420b-4bfa-ba57-6c5456919a00` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-18f7f991-b4be-475a-a707-37749f94698b` |
| 5 | `POST /v1/auth/token` | 200 | 31 | `qa-6fe6d66e-d497-408d-9e64-031f9977af24` |
| 6 | `GET /v1/admin/stats` | 200 | 37 | `qa-0c91c091-7346-450d-ac86-216c1068cb63` |
| 7 | `POST /v1/auth/token` | 200 | 32 | `qa-ede9c85e-6fe4-4d89-b1f9-2093ee022b1e` |
| 8 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-9e4767d7-d792-4cd6-9fb4-f8469b39a772` |
| 9 | `POST /v1/auth/token` | 401 | 34 | `qa-9f112bee-df91-413c-9019-2c737b4d9e3e` |
| 10 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-dfade378-b27d-49d8-bbb6-b1c5b340f345` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-49ede58e-5dce-4851-bc08-5d60ca5a0c09` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c24f6a10-3531-46a2-b50f-6dc60ff928bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c24f6a10-3531-46a2-b50f-6dc60ff928bd
Content-Type: application/json

--- request body ---
{"handle":"qa-458999cfb906","displayName":"QA 458999cfb906","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c24f6a10-3531-46a2-b50f-6dc60ff928bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Location: /v1/accounts/qa-458999cfb906
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f2dec043-0237-4b34-ad6a-d47ef0a6e20b","handle":"qa-458999cfb906","displayName":"QA 458999cfb906","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.979408649Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-542e2c63-5a09-451f-a3f3-8d95d9429a82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-542e2c63-5a09-451f-a3f3-8d95d9429a82
Content-Type: application/json

--- request body ---
{"handle":"qa-cdc449acbcb0","displayName":"QA cdc449acbcb0","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-542e2c63-5a09-451f-a3f3-8d95d9429a82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Location: /v1/accounts/qa-cdc449acbcb0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b27d0a66-c507-441d-ba3c-f6105d313df9","handle":"qa-cdc449acbcb0","displayName":"QA cdc449acbcb0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.054974466Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e9da4c46-420b-4bfa-ba57-6c5456919a00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9da4c46-420b-4bfa-ba57-6c5456919a00
Content-Type: application/json

--- request body ---
{"handle":"qa-458999cfb906","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9da4c46-420b-4bfa-ba57-6c5456919a00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f2dec043-0237-4b34-ad6a-d47ef0a6e20b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-18f7f991-b4be-475a-a707-37749f94698b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18f7f991-b4be-475a-a707-37749f94698b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cdc449acbcb0","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-18f7f991-b4be-475a-a707-37749f94698b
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
Location: /v1/conversations/cnv_0bea00b7-7813-46ab-a149-a6dcf5e5b8f3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0bea00b7-7813-46ab-a149-a6dcf5e5b8f3","subject":"Error contract","status":"open","region":"eu","participants":["qa-458999cfb906","qa-cdc449acbcb0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:28.123969272Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6fe6d66e-d497-408d-9e64-031f9977af24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe6d66e-d497-408d-9e64-031f9977af24
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe6d66e-d497-408d-9e64-031f9977af24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ff44a03-51e0-443d-b0a8-43b71e632d35"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-0c91c091-7346-450d-ac86-216c1068cb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c91c091-7346-450d-ac86-216c1068cb63
Content-Type: application/json

--- response: 200 in 37 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c91c091-7346-450d-ac86-216c1068cb63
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
correlation: qa-ede9c85e-6fe4-4d89-b1f9-2093ee022b1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ede9c85e-6fe4-4d89-b1f9-2093ee022b1e
Content-Type: application/json

--- request body ---
{"handle":"qa-cdc449acbcb0","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ede9c85e-6fe4-4d89-b1f9-2093ee022b1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b27d0a66-c507-441d-ba3c-f6105d313df9"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e4767d7-d792-4cd6-9fb4-f8469b39a772

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e4767d7-d792-4cd6-9fb4-f8469b39a772
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e4767d7-d792-4cd6-9fb4-f8469b39a772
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
correlation: qa-9f112bee-df91-413c-9019-2c737b4d9e3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f112bee-df91-413c-9019-2c737b4d9e3e
Content-Type: application/json

--- request body ---
{"handle":"qa-cdc449acbcb0","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f112bee-df91-413c-9019-2c737b4d9e3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f112bee-df91-413c-9019-2c737b4d9e3e"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dfade378-b27d-49d8-bbb6-b1c5b340f345

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfade378-b27d-49d8-bbb6-b1c5b340f345
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dfade378-b27d-49d8-bbb6-b1c5b340f345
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
correlation: qa-49ede58e-5dce-4851-bc08-5d60ca5a0c09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49ede58e-5dce-4851-bc08-5d60ca5a0c09
Content-Type: application/json

--- request body ---
{"handle":"qa-458999cfb906","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-49ede58e-5dce-4851-bc08-5d60ca5a0c09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-49ede58e-5dce-4851-bc08-5d60ca5a0c09"}
```
