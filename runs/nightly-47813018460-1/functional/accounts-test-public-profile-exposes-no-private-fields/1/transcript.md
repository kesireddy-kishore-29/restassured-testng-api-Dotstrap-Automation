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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-bc4e9caa-7bb2-4368-9a3c-eab3a2a8aad0` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-67a097fa-dbf5-4449-a79d-866d437a589b` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-db10e9a2-19f9-4039-a035-68015b7dd6ef` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 8 | `qa-615b3ed3-5a7f-4543-9953-f6d6ce3b95e6` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 7 | `qa-fe385123-f144-44b9-9379-c9d2724a9467` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 6 | `qa-8325aefe-ee91-4606-a706-8c0eaf40cece` |
| 7 | `POST /v1/auth/token` | 200 | 33 | `qa-7a5bac2e-6bb9-43c4-ab74-cb254b0a99db` |
| 8 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-8a1ad548-1057-430c-8c14-f1eff0264ca9` |
| 9 | `POST /v1/auth/token` | 401 | 17 | `qa-c588edc2-3bdd-4da1-b8da-039c491b8261` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-a4bb7a24-bcc7-4e5b-8705-b8700b7f0101` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-ba1dca1d-49e0-4ff0-aa8d-49b96e181381` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bc4e9caa-7bb2-4368-9a3c-eab3a2a8aad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc4e9caa-7bb2-4368-9a3c-eab3a2a8aad0
Content-Type: application/json

--- request body ---
{"handle":"qa-21d87e6c6c74","displayName":"QA 21d87e6c6c74","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc4e9caa-7bb2-4368-9a3c-eab3a2a8aad0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-21d87e6c6c74
X-Served-Region: eu
Content-Length: 181

{"id":"acc_41e41217-2ab3-4a2d-9e6a-76f6f36d51b7","handle":"qa-21d87e6c6c74","displayName":"QA 21d87e6c6c74","region":"eu","role":"user","createdAt":"2026-12-07T11:44:48.191104417Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-67a097fa-dbf5-4449-a79d-866d437a589b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67a097fa-dbf5-4449-a79d-866d437a589b
Content-Type: application/json

--- request body ---
{"handle":"qa-3ad62ecc6c26","displayName":"QA 3ad62ecc6c26","password":"****","region":"us"}

--- response: 201 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-67a097fa-dbf5-4449-a79d-866d437a589b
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
Location: /v1/accounts/qa-3ad62ecc6c26
X-Served-Region: us
Content-Length: 181

{"id":"acc_11583de7-8121-456b-8938-e0bc1e7f7b3a","handle":"qa-3ad62ecc6c26","displayName":"QA 3ad62ecc6c26","region":"us","role":"user","createdAt":"2026-12-07T11:44:48.215637672Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-db10e9a2-19f9-4039-a035-68015b7dd6ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db10e9a2-19f9-4039-a035-68015b7dd6ef
Content-Type: application/json

--- request body ---
{"handle":"qa-21d87e6c6c74","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-db10e9a2-19f9-4039-a035-68015b7dd6ef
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_41e41217-2ab3-4a2d-9e6a-76f6f36d51b7"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-3ad62ecc6c26
correlation: qa-615b3ed3-5a7f-4543-9953-f6d6ce3b95e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-615b3ed3-5a7f-4543-9953-f6d6ce3b95e6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-615b3ed3-5a7f-4543-9953-f6d6ce3b95e6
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

{"handle":"qa-3ad62ecc6c26","displayName":"QA 3ad62ecc6c26","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-3ad62ecc6c26
correlation: qa-fe385123-f144-44b9-9379-c9d2724a9467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe385123-f144-44b9-9379-c9d2724a9467
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe385123-f144-44b9-9379-c9d2724a9467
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

{"handle":"qa-3ad62ecc6c26","displayName":"QA 3ad62ecc6c26","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-3ad62ecc6c26
correlation: qa-8325aefe-ee91-4606-a706-8c0eaf40cece

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8325aefe-ee91-4606-a706-8c0eaf40cece
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-8325aefe-ee91-4606-a706-8c0eaf40cece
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

{"handle":"qa-3ad62ecc6c26","displayName":"QA 3ad62ecc6c26","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-7a5bac2e-6bb9-43c4-ab74-cb254b0a99db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a5bac2e-6bb9-43c4-ab74-cb254b0a99db
Content-Type: application/json

--- request body ---
{"handle":"qa-3ad62ecc6c26","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a5bac2e-6bb9-43c4-ab74-cb254b0a99db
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11583de7-8121-456b-8938-e0bc1e7f7b3a"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a1ad548-1057-430c-8c14-f1eff0264ca9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a1ad548-1057-430c-8c14-f1eff0264ca9
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a1ad548-1057-430c-8c14-f1eff0264ca9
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
correlation: qa-c588edc2-3bdd-4da1-b8da-039c491b8261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c588edc2-3bdd-4da1-b8da-039c491b8261
Content-Type: application/json

--- request body ---
{"handle":"qa-3ad62ecc6c26","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c588edc2-3bdd-4da1-b8da-039c491b8261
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c588edc2-3bdd-4da1-b8da-039c491b8261"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4bb7a24-bcc7-4e5b-8705-b8700b7f0101

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4bb7a24-bcc7-4e5b-8705-b8700b7f0101
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4bb7a24-bcc7-4e5b-8705-b8700b7f0101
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
correlation: qa-ba1dca1d-49e0-4ff0-aa8d-49b96e181381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba1dca1d-49e0-4ff0-aa8d-49b96e181381
Content-Type: application/json

--- request body ---
{"handle":"qa-21d87e6c6c74","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba1dca1d-49e0-4ff0-aa8d-49b96e181381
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba1dca1d-49e0-4ff0-aa8d-49b96e181381"}
```
