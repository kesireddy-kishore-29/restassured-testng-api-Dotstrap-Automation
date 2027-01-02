# Transcript: Account, token and public profile match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#accountResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01, FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 385 | `qa-7b51ba06-a623-4fac-9f99-4d12e74b102f` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-c17982ff-9dae-47b3-ba6e-01a875174032` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-9bb4c6c3-3c9c-4168-8f1a-3d2fda9a1bf0` |
| 4 | `POST /v1/auth/token` | 200 | 45 | `qa-a635b919-1af5-4874-b79e-23e838b54a17` |
| 5 | `GET /v1/accounts/me` | 200 | 20 | `qa-df4e3110-9dcd-49d5-b5ba-5362fcf2951c` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 60 | `qa-0044f879-3f9a-4449-b137-f2736b72a673` |
| 7 | `POST /v1/auth/token` | 200 | 26 | `qa-19a07a9c-d01e-4606-9145-3d30698c578a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-9efb9456-714b-4735-b324-5f7ca37e38b8` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-f888f945-5294-4126-9e86-3950dbedc8a9` |
| 10 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-0cb077a3-401e-4bbb-a898-4362b551791a` |
| 11 | `POST /v1/auth/token` | 401 | 25 | `qa-897fd492-b35c-40db-9939-f13f7bae7091` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7b51ba06-a623-4fac-9f99-4d12e74b102f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b51ba06-a623-4fac-9f99-4d12e74b102f
Content-Type: application/json

--- request body ---
{"handle":"qa-edda94cf4ce4","displayName":"QA edda94cf4ce4","password":"****","region":"eu"}

--- response: 201 in 385 ms ---
Date: Mon, 28 Dec 2026 09:57:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b51ba06-a623-4fac-9f99-4d12e74b102f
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
Location: /v1/accounts/qa-edda94cf4ce4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_61c4b438-8080-4d44-a0f0-14056e74ef02","handle":"qa-edda94cf4ce4","displayName":"QA edda94cf4ce4","region":"eu","role":"user","createdAt":"2026-12-28T09:57:21.769245458Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c17982ff-9dae-47b3-ba6e-01a875174032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c17982ff-9dae-47b3-ba6e-01a875174032
Content-Type: application/json

--- request body ---
{"handle":"qa-5de570ab6126","displayName":"QA 5de570ab6126","password":"****","region":"us"}

--- response: 201 in 64 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c17982ff-9dae-47b3-ba6e-01a875174032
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
Location: /v1/accounts/qa-5de570ab6126
X-Served-Region: us
Content-Length: 181

{"id":"acc_00d62cf1-2073-4c0c-8c33-e9807654a81e","handle":"qa-5de570ab6126","displayName":"QA 5de570ab6126","region":"us","role":"user","createdAt":"2026-12-28T09:57:22.206172741Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9bb4c6c3-3c9c-4168-8f1a-3d2fda9a1bf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bb4c6c3-3c9c-4168-8f1a-3d2fda9a1bf0
Content-Type: application/json

--- request body ---
{"handle":"qa-edda94cf4ce4","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bb4c6c3-3c9c-4168-8f1a-3d2fda9a1bf0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_61c4b438-8080-4d44-a0f0-14056e74ef02"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a635b919-1af5-4874-b79e-23e838b54a17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a635b919-1af5-4874-b79e-23e838b54a17
Content-Type: application/json

--- request body ---
{"handle":"qa-edda94cf4ce4","password":"****"}

--- response: 200 in 45 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a635b919-1af5-4874-b79e-23e838b54a17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_61c4b438-8080-4d44-a0f0-14056e74ef02"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-df4e3110-9dcd-49d5-b5ba-5362fcf2951c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df4e3110-9dcd-49d5-b5ba-5362fcf2951c
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-df4e3110-9dcd-49d5-b5ba-5362fcf2951c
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

{"id":"acc_61c4b438-8080-4d44-a0f0-14056e74ef02","handle":"qa-edda94cf4ce4","displayName":"QA edda94cf4ce4","region":"eu","role":"user","createdAt":"2026-12-28T09:57:21.769245458Z"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-5de570ab6126
correlation: qa-0044f879-3f9a-4449-b137-f2736b72a673

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0044f879-3f9a-4449-b137-f2736b72a673
Content-Type: application/json

--- response: 200 in 60 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0044f879-3f9a-4449-b137-f2736b72a673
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

{"handle":"qa-5de570ab6126","displayName":"QA 5de570ab6126","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-19a07a9c-d01e-4606-9145-3d30698c578a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19a07a9c-d01e-4606-9145-3d30698c578a
Content-Type: application/json

--- request body ---
{"handle":"qa-5de570ab6126","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-19a07a9c-d01e-4606-9145-3d30698c578a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00d62cf1-2073-4c0c-8c33-e9807654a81e"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9efb9456-714b-4735-b324-5f7ca37e38b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9efb9456-714b-4735-b324-5f7ca37e38b8
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9efb9456-714b-4735-b324-5f7ca37e38b8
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
correlation: qa-f888f945-5294-4126-9e86-3950dbedc8a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f888f945-5294-4126-9e86-3950dbedc8a9
Content-Type: application/json

--- request body ---
{"handle":"qa-5de570ab6126","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f888f945-5294-4126-9e86-3950dbedc8a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f888f945-5294-4126-9e86-3950dbedc8a9"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0cb077a3-401e-4bbb-a898-4362b551791a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cb077a3-401e-4bbb-a898-4362b551791a
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0cb077a3-401e-4bbb-a898-4362b551791a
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-897fd492-b35c-40db-9939-f13f7bae7091

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-897fd492-b35c-40db-9939-f13f7bae7091
Content-Type: application/json

--- request body ---
{"handle":"qa-edda94cf4ce4","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-897fd492-b35c-40db-9939-f13f7bae7091
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-897fd492-b35c-40db-9939-f13f7bae7091"}
```
