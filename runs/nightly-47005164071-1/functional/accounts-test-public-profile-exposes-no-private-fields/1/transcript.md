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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-9b3dffe1-1731-4a31-8f84-a5ed52926bad` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-040aa79b-dc7a-43a2-ad53-10f1e4cbcc28` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-5fd09ec1-d033-4ebf-8ac7-4b74dd67f89b` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 26 | `qa-86057dc4-a4d7-4421-a75d-7b2f08396d90` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-9c935ee9-b900-4b78-b78f-5d482a0622ca` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 7 | `qa-253d7ca4-e1b8-45c7-bb06-06401d31d4cc` |
| 7 | `POST /v1/auth/token` | 200 | 13 | `qa-ff6c4e7e-dd7d-4f9d-81fe-8f6885b5a50b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-a59b65cd-7dc0-4d46-befc-4e496b1184e8` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-4091543f-408f-49e5-80b4-173f4b4213dd` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d367fd9c-5c79-42b0-bac0-ec5d98b8e056` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-95b36a07-0fd3-4ae2-8796-8140c637c36d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9b3dffe1-1731-4a31-8f84-a5ed52926bad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b3dffe1-1731-4a31-8f84-a5ed52926bad
Content-Type: application/json

--- request body ---
{"handle":"qa-d91478ce9c67","displayName":"QA d91478ce9c67","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b3dffe1-1731-4a31-8f84-a5ed52926bad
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
Location: /v1/accounts/qa-d91478ce9c67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3fe136b-4382-468c-a6a8-3999110b77cb","handle":"qa-d91478ce9c67","displayName":"QA d91478ce9c67","region":"eu","role":"user","createdAt":"2026-12-03T00:40:35.614251924Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-040aa79b-dc7a-43a2-ad53-10f1e4cbcc28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-040aa79b-dc7a-43a2-ad53-10f1e4cbcc28
Content-Type: application/json

--- request body ---
{"handle":"qa-31d3a3de4b99","displayName":"QA 31d3a3de4b99","password":"****","region":"us"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-040aa79b-dc7a-43a2-ad53-10f1e4cbcc28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-31d3a3de4b99
X-Served-Region: us
Content-Length: 181

{"id":"acc_a7fb0e28-1e07-4949-b054-2aae94ddcc3b","handle":"qa-31d3a3de4b99","displayName":"QA 31d3a3de4b99","region":"us","role":"user","createdAt":"2026-12-03T00:40:35.641524902Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5fd09ec1-d033-4ebf-8ac7-4b74dd67f89b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fd09ec1-d033-4ebf-8ac7-4b74dd67f89b
Content-Type: application/json

--- request body ---
{"handle":"qa-d91478ce9c67","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-5fd09ec1-d033-4ebf-8ac7-4b74dd67f89b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3fe136b-4382-468c-a6a8-3999110b77cb"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-31d3a3de4b99
correlation: qa-86057dc4-a4d7-4421-a75d-7b2f08396d90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86057dc4-a4d7-4421-a75d-7b2f08396d90
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-86057dc4-a4d7-4421-a75d-7b2f08396d90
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

{"handle":"qa-31d3a3de4b99","displayName":"QA 31d3a3de4b99","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-31d3a3de4b99
correlation: qa-9c935ee9-b900-4b78-b78f-5d482a0622ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c935ee9-b900-4b78-b78f-5d482a0622ca
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c935ee9-b900-4b78-b78f-5d482a0622ca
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

{"handle":"qa-31d3a3de4b99","displayName":"QA 31d3a3de4b99","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-31d3a3de4b99
correlation: qa-253d7ca4-e1b8-45c7-bb06-06401d31d4cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-253d7ca4-e1b8-45c7-bb06-06401d31d4cc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-253d7ca4-e1b8-45c7-bb06-06401d31d4cc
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

{"handle":"qa-31d3a3de4b99","displayName":"QA 31d3a3de4b99","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-ff6c4e7e-dd7d-4f9d-81fe-8f6885b5a50b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff6c4e7e-dd7d-4f9d-81fe-8f6885b5a50b
Content-Type: application/json

--- request body ---
{"handle":"qa-31d3a3de4b99","password":"****"}

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff6c4e7e-dd7d-4f9d-81fe-8f6885b5a50b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a7fb0e28-1e07-4949-b054-2aae94ddcc3b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a59b65cd-7dc0-4d46-befc-4e496b1184e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a59b65cd-7dc0-4d46-befc-4e496b1184e8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a59b65cd-7dc0-4d46-befc-4e496b1184e8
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
correlation: qa-4091543f-408f-49e5-80b4-173f4b4213dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4091543f-408f-49e5-80b4-173f4b4213dd
Content-Type: application/json

--- request body ---
{"handle":"qa-31d3a3de4b99","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4091543f-408f-49e5-80b4-173f4b4213dd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4091543f-408f-49e5-80b4-173f4b4213dd"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d367fd9c-5c79-42b0-bac0-ec5d98b8e056

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d367fd9c-5c79-42b0-bac0-ec5d98b8e056
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d367fd9c-5c79-42b0-bac0-ec5d98b8e056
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
correlation: qa-95b36a07-0fd3-4ae2-8796-8140c637c36d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95b36a07-0fd3-4ae2-8796-8140c637c36d
Content-Type: application/json

--- request body ---
{"handle":"qa-d91478ce9c67","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95b36a07-0fd3-4ae2-8796-8140c637c36d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-95b36a07-0fd3-4ae2-8796-8140c637c36d"}
```
