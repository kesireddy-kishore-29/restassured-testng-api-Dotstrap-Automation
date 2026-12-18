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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-6f9c5266-a966-4143-aa5d-87f81d8f1b97` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-14de300f-56ee-451b-b87b-9652b7d5c83b` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-772f503c-8f99-49c9-b721-808bfc42c390` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-9330616b-97b5-4688-bb1d-f9147efd2397` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 18 | `qa-864c6d0c-a30d-4dc5-b04e-de21b2b4eacb` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-f799f7ad-5765-4a7c-86df-07bfae39c6a5` |
| 7 | `POST /v1/auth/token` | 200 | 16 | `qa-f81e1dce-bfb4-4322-8355-b853d2dae71a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0d0b592a-e64d-4291-8497-11ddcfccc668` |
| 9 | `POST /v1/auth/token` | 401 | 12 | `qa-592e26d2-8f40-4c0f-b3f6-2d342b669715` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-21546886-8a9c-462b-892b-6f6a8877194b` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-6c87eb63-4332-4a49-883b-f2c2b199a79e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6f9c5266-a966-4143-aa5d-87f81d8f1b97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f9c5266-a966-4143-aa5d-87f81d8f1b97
Content-Type: application/json

--- request body ---
{"handle":"qa-5ae2a600ab48","displayName":"QA 5ae2a600ab48","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f9c5266-a966-4143-aa5d-87f81d8f1b97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-5ae2a600ab48
X-Served-Region: eu
Content-Length: 181

{"id":"acc_04ceaa8a-18d5-461d-84a6-61470fd2d6bb","handle":"qa-5ae2a600ab48","displayName":"QA 5ae2a600ab48","region":"eu","role":"user","createdAt":"2026-12-13T16:11:35.214061102Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-14de300f-56ee-451b-b87b-9652b7d5c83b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14de300f-56ee-451b-b87b-9652b7d5c83b
Content-Type: application/json

--- request body ---
{"handle":"qa-df0a1f2432a8","displayName":"QA df0a1f2432a8","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-14de300f-56ee-451b-b87b-9652b7d5c83b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-df0a1f2432a8
X-Served-Region: us
Content-Length: 181

{"id":"acc_a52f1921-960c-48c1-a5b2-01dd5047cbf7","handle":"qa-df0a1f2432a8","displayName":"QA df0a1f2432a8","region":"us","role":"user","createdAt":"2026-12-13T16:11:35.241235813Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-772f503c-8f99-49c9-b721-808bfc42c390

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-772f503c-8f99-49c9-b721-808bfc42c390
Content-Type: application/json

--- request body ---
{"handle":"qa-5ae2a600ab48","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-772f503c-8f99-49c9-b721-808bfc42c390
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04ceaa8a-18d5-461d-84a6-61470fd2d6bb"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-df0a1f2432a8
correlation: qa-9330616b-97b5-4688-bb1d-f9147efd2397

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9330616b-97b5-4688-bb1d-f9147efd2397
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-9330616b-97b5-4688-bb1d-f9147efd2397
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

{"handle":"qa-df0a1f2432a8","displayName":"QA df0a1f2432a8","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-df0a1f2432a8
correlation: qa-864c6d0c-a30d-4dc5-b04e-de21b2b4eacb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-864c6d0c-a30d-4dc5-b04e-de21b2b4eacb
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-864c6d0c-a30d-4dc5-b04e-de21b2b4eacb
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

{"handle":"qa-df0a1f2432a8","displayName":"QA df0a1f2432a8","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-df0a1f2432a8
correlation: qa-f799f7ad-5765-4a7c-86df-07bfae39c6a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f799f7ad-5765-4a7c-86df-07bfae39c6a5
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-f799f7ad-5765-4a7c-86df-07bfae39c6a5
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

{"handle":"qa-df0a1f2432a8","displayName":"QA df0a1f2432a8","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f81e1dce-bfb4-4322-8355-b853d2dae71a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f81e1dce-bfb4-4322-8355-b853d2dae71a
Content-Type: application/json

--- request body ---
{"handle":"qa-df0a1f2432a8","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-f81e1dce-bfb4-4322-8355-b853d2dae71a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a52f1921-960c-48c1-a5b2-01dd5047cbf7"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d0b592a-e64d-4291-8497-11ddcfccc668

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d0b592a-e64d-4291-8497-11ddcfccc668
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d0b592a-e64d-4291-8497-11ddcfccc668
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
correlation: qa-592e26d2-8f40-4c0f-b3f6-2d342b669715

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-592e26d2-8f40-4c0f-b3f6-2d342b669715
Content-Type: application/json

--- request body ---
{"handle":"qa-df0a1f2432a8","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-592e26d2-8f40-4c0f-b3f6-2d342b669715
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-592e26d2-8f40-4c0f-b3f6-2d342b669715"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21546886-8a9c-462b-892b-6f6a8877194b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21546886-8a9c-462b-892b-6f6a8877194b
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21546886-8a9c-462b-892b-6f6a8877194b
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
correlation: qa-6c87eb63-4332-4a49-883b-f2c2b199a79e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c87eb63-4332-4a49-883b-f2c2b199a79e
Content-Type: application/json

--- request body ---
{"handle":"qa-5ae2a600ab48","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6c87eb63-4332-4a49-883b-f2c2b199a79e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6c87eb63-4332-4a49-883b-f2c2b199a79e"}
```
