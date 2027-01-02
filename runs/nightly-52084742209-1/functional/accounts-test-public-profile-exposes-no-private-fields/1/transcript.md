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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-b6c91d0f-e566-4fa3-a777-4a80eacdd7ce` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-b6853e7e-25b1-4551-bc51-ee0334783fb6` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-3d2130af-c46c-4070-b150-dc99e4b810d9` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 19 | `qa-a19e7f3a-db00-4462-a0de-08c0773bc4f7` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-39d0d554-208f-4e5f-99ef-1afa6ddd2c22` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 17 | `qa-45f3aabf-23b4-4eda-b947-66a787f97310` |
| 7 | `POST /v1/auth/token` | 200 | 14 | `qa-d9a1b94c-8f79-4eb5-bbf3-c53fb5e14d20` |
| 8 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-ed9a1c11-9d02-4212-a90a-1bd2c313aadc` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-0fa8e0e6-0c01-4d2d-b209-4c288c01f1a8` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-4cd09d55-940d-446e-9529-a8227c81d5f3` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-03b5ce25-7736-466a-9843-af3adc059ed9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6c91d0f-e566-4fa3-a777-4a80eacdd7ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6c91d0f-e566-4fa3-a777-4a80eacdd7ce
Content-Type: application/json

--- request body ---
{"handle":"qa-aabceb3a3cc4","displayName":"QA aabceb3a3cc4","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6c91d0f-e566-4fa3-a777-4a80eacdd7ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-aabceb3a3cc4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07062dbd-1a15-4d87-b459-f149337f19a8","handle":"qa-aabceb3a3cc4","displayName":"QA aabceb3a3cc4","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.574982706Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b6853e7e-25b1-4551-bc51-ee0334783fb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6853e7e-25b1-4551-bc51-ee0334783fb6
Content-Type: application/json

--- request body ---
{"handle":"qa-6517a580bb8d","displayName":"QA 6517a580bb8d","password":"****","region":"us"}

--- response: 201 in 22 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6853e7e-25b1-4551-bc51-ee0334783fb6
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
Location: /v1/accounts/qa-6517a580bb8d
X-Served-Region: us
Content-Length: 181

{"id":"acc_7ac0d0df-d471-404d-9e2c-c550bd6f887b","handle":"qa-6517a580bb8d","displayName":"QA 6517a580bb8d","region":"us","role":"user","createdAt":"2026-12-27T08:59:10.606217022Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3d2130af-c46c-4070-b150-dc99e4b810d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d2130af-c46c-4070-b150-dc99e4b810d9
Content-Type: application/json

--- request body ---
{"handle":"qa-aabceb3a3cc4","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d2130af-c46c-4070-b150-dc99e4b810d9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07062dbd-1a15-4d87-b459-f149337f19a8"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-6517a580bb8d
correlation: qa-a19e7f3a-db00-4462-a0de-08c0773bc4f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a19e7f3a-db00-4462-a0de-08c0773bc4f7
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a19e7f3a-db00-4462-a0de-08c0773bc4f7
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

{"handle":"qa-6517a580bb8d","displayName":"QA 6517a580bb8d","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-6517a580bb8d
correlation: qa-39d0d554-208f-4e5f-99ef-1afa6ddd2c22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39d0d554-208f-4e5f-99ef-1afa6ddd2c22
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-39d0d554-208f-4e5f-99ef-1afa6ddd2c22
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

{"handle":"qa-6517a580bb8d","displayName":"QA 6517a580bb8d","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-6517a580bb8d
correlation: qa-45f3aabf-23b4-4eda-b947-66a787f97310

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45f3aabf-23b4-4eda-b947-66a787f97310
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-45f3aabf-23b4-4eda-b947-66a787f97310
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

{"handle":"qa-6517a580bb8d","displayName":"QA 6517a580bb8d","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-d9a1b94c-8f79-4eb5-bbf3-c53fb5e14d20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9a1b94c-8f79-4eb5-bbf3-c53fb5e14d20
Content-Type: application/json

--- request body ---
{"handle":"qa-6517a580bb8d","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9a1b94c-8f79-4eb5-bbf3-c53fb5e14d20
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7ac0d0df-d471-404d-9e2c-c550bd6f887b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed9a1c11-9d02-4212-a90a-1bd2c313aadc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed9a1c11-9d02-4212-a90a-1bd2c313aadc
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed9a1c11-9d02-4212-a90a-1bd2c313aadc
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
correlation: qa-0fa8e0e6-0c01-4d2d-b209-4c288c01f1a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fa8e0e6-0c01-4d2d-b209-4c288c01f1a8
Content-Type: application/json

--- request body ---
{"handle":"qa-6517a580bb8d","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fa8e0e6-0c01-4d2d-b209-4c288c01f1a8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fa8e0e6-0c01-4d2d-b209-4c288c01f1a8"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4cd09d55-940d-446e-9529-a8227c81d5f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4cd09d55-940d-446e-9529-a8227c81d5f3
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4cd09d55-940d-446e-9529-a8227c81d5f3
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
correlation: qa-03b5ce25-7736-466a-9843-af3adc059ed9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03b5ce25-7736-466a-9843-af3adc059ed9
Content-Type: application/json

--- request body ---
{"handle":"qa-aabceb3a3cc4","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03b5ce25-7736-466a-9843-af3adc059ed9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03b5ce25-7736-466a-9843-af3adc059ed9"}
```
