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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-44e79bb9-9c36-4638-b842-9cae90dc3d16` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-abd5526e-fb1c-4d8e-8757-153fcc62586b` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-3b8e0168-954b-420b-a83d-f961637bf0a5` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 16 | `qa-584ac366-c220-4c6a-a7b3-03108f508403` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 12 | `qa-47b4fe78-a0b8-40fa-a39b-9c026be0982d` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 16 | `qa-8d67c342-b02b-415c-9171-fda050a46331` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-5f0762bd-2f37-423a-ab9b-1b95fde2923b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6fb80517-2c6a-4c80-a107-3764f2486dbc` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-6ad6be53-7222-4a16-a46f-52ff25e99934` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-1c9278c1-6342-41ad-91b9-c91a079c7fe7` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-ae1595af-62fc-41c3-8030-2fa58f6bab46` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-44e79bb9-9c36-4638-b842-9cae90dc3d16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44e79bb9-9c36-4638-b842-9cae90dc3d16
Content-Type: application/json

--- request body ---
{"handle":"qa-f89a5d32f92e","displayName":"QA f89a5d32f92e","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-44e79bb9-9c36-4638-b842-9cae90dc3d16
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
Location: /v1/accounts/qa-f89a5d32f92e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb3b39e4-8a47-43ce-a36c-595aea693658","handle":"qa-f89a5d32f92e","displayName":"QA f89a5d32f92e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:16.898745020Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-abd5526e-fb1c-4d8e-8757-153fcc62586b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abd5526e-fb1c-4d8e-8757-153fcc62586b
Content-Type: application/json

--- request body ---
{"handle":"qa-c78707aa6afb","displayName":"QA c78707aa6afb","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-abd5526e-fb1c-4d8e-8757-153fcc62586b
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
Location: /v1/accounts/qa-c78707aa6afb
X-Served-Region: us
Content-Length: 181

{"id":"acc_70d9158a-d712-4544-a47a-c08cf6df2757","handle":"qa-c78707aa6afb","displayName":"QA c78707aa6afb","region":"us","role":"user","createdAt":"2026-12-28T09:57:16.922275109Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3b8e0168-954b-420b-a83d-f961637bf0a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b8e0168-954b-420b-a83d-f961637bf0a5
Content-Type: application/json

--- request body ---
{"handle":"qa-f89a5d32f92e","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b8e0168-954b-420b-a83d-f961637bf0a5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb3b39e4-8a47-43ce-a36c-595aea693658"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-c78707aa6afb
correlation: qa-584ac366-c220-4c6a-a7b3-03108f508403

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584ac366-c220-4c6a-a7b3-03108f508403
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-584ac366-c220-4c6a-a7b3-03108f508403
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

{"handle":"qa-c78707aa6afb","displayName":"QA c78707aa6afb","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-c78707aa6afb
correlation: qa-47b4fe78-a0b8-40fa-a39b-9c026be0982d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47b4fe78-a0b8-40fa-a39b-9c026be0982d
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-47b4fe78-a0b8-40fa-a39b-9c026be0982d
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

{"handle":"qa-c78707aa6afb","displayName":"QA c78707aa6afb","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-c78707aa6afb
correlation: qa-8d67c342-b02b-415c-9171-fda050a46331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d67c342-b02b-415c-9171-fda050a46331
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d67c342-b02b-415c-9171-fda050a46331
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

{"handle":"qa-c78707aa6afb","displayName":"QA c78707aa6afb","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-5f0762bd-2f37-423a-ab9b-1b95fde2923b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f0762bd-2f37-423a-ab9b-1b95fde2923b
Content-Type: application/json

--- request body ---
{"handle":"qa-c78707aa6afb","password":"****"}

--- response: 200 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f0762bd-2f37-423a-ab9b-1b95fde2923b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70d9158a-d712-4544-a47a-c08cf6df2757"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fb80517-2c6a-4c80-a107-3764f2486dbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fb80517-2c6a-4c80-a107-3764f2486dbc
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fb80517-2c6a-4c80-a107-3764f2486dbc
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
correlation: qa-6ad6be53-7222-4a16-a46f-52ff25e99934

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ad6be53-7222-4a16-a46f-52ff25e99934
Content-Type: application/json

--- request body ---
{"handle":"qa-c78707aa6afb","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ad6be53-7222-4a16-a46f-52ff25e99934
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6ad6be53-7222-4a16-a46f-52ff25e99934"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c9278c1-6342-41ad-91b9-c91a079c7fe7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c9278c1-6342-41ad-91b9-c91a079c7fe7
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c9278c1-6342-41ad-91b9-c91a079c7fe7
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
correlation: qa-ae1595af-62fc-41c3-8030-2fa58f6bab46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae1595af-62fc-41c3-8030-2fa58f6bab46
Content-Type: application/json

--- request body ---
{"handle":"qa-f89a5d32f92e","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae1595af-62fc-41c3-8030-2fa58f6bab46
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ae1595af-62fc-41c3-8030-2fa58f6bab46"}
```
