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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-cfa4521a-970c-48bc-bb96-6a76f86ea4de` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-36c8198c-f741-4ab7-979f-cd0f9fa0309c` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-0adf55d0-5247-4544-b7ad-f69639f3e6f1` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 27 | `qa-c6c58687-d67c-4bbe-b1f1-d0fe587e3664` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 10 | `qa-bd5b0dee-a71c-4db8-85f9-a76dd3ce80d7` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 13 | `qa-16440712-6791-4fac-9c64-51554011ed8d` |
| 7 | `POST /v1/auth/token` | 200 | 15 | `qa-b644abe5-b265-4ded-8891-37bbcaaac2e7` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-44072072-8b71-48a3-acb9-64a8a10768b8` |
| 9 | `POST /v1/auth/token` | 401 | 11 | `qa-9695f302-3e14-4eb1-aa5d-0db2c41cad90` |
| 10 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-580da42a-dc16-4514-9da3-ac636359d43a` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-e64ef6ab-b985-4891-a3b7-888a5f46a285` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cfa4521a-970c-48bc-bb96-6a76f86ea4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfa4521a-970c-48bc-bb96-6a76f86ea4de
Content-Type: application/json

--- request body ---
{"handle":"qa-f7456cd69551","displayName":"QA f7456cd69551","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfa4521a-970c-48bc-bb96-6a76f86ea4de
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
Location: /v1/accounts/qa-f7456cd69551
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffa04ee0-155c-468f-b6dd-97d05a9e8250","handle":"qa-f7456cd69551","displayName":"QA f7456cd69551","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.554803371Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-36c8198c-f741-4ab7-979f-cd0f9fa0309c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36c8198c-f741-4ab7-979f-cd0f9fa0309c
Content-Type: application/json

--- request body ---
{"handle":"qa-9a56737e8d94","displayName":"QA 9a56737e8d94","password":"****","region":"us"}

--- response: 201 in 52 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-36c8198c-f741-4ab7-979f-cd0f9fa0309c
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
Location: /v1/accounts/qa-9a56737e8d94
X-Served-Region: us
Content-Length: 181

{"id":"acc_04e44517-24ad-4fe1-a4e3-e2d9279104e3","handle":"qa-9a56737e8d94","displayName":"QA 9a56737e8d94","region":"us","role":"user","createdAt":"2026-12-18T08:28:08.621429785Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0adf55d0-5247-4544-b7ad-f69639f3e6f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0adf55d0-5247-4544-b7ad-f69639f3e6f1
Content-Type: application/json

--- request body ---
{"handle":"qa-f7456cd69551","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0adf55d0-5247-4544-b7ad-f69639f3e6f1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffa04ee0-155c-468f-b6dd-97d05a9e8250"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-9a56737e8d94
correlation: qa-c6c58687-d67c-4bbe-b1f1-d0fe587e3664

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6c58687-d67c-4bbe-b1f1-d0fe587e3664
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6c58687-d67c-4bbe-b1f1-d0fe587e3664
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

{"handle":"qa-9a56737e8d94","displayName":"QA 9a56737e8d94","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-9a56737e8d94
correlation: qa-bd5b0dee-a71c-4db8-85f9-a76dd3ce80d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd5b0dee-a71c-4db8-85f9-a76dd3ce80d7
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd5b0dee-a71c-4db8-85f9-a76dd3ce80d7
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

{"handle":"qa-9a56737e8d94","displayName":"QA 9a56737e8d94","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-9a56737e8d94
correlation: qa-16440712-6791-4fac-9c64-51554011ed8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16440712-6791-4fac-9c64-51554011ed8d
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-16440712-6791-4fac-9c64-51554011ed8d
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

{"handle":"qa-9a56737e8d94","displayName":"QA 9a56737e8d94","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-b644abe5-b265-4ded-8891-37bbcaaac2e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b644abe5-b265-4ded-8891-37bbcaaac2e7
Content-Type: application/json

--- request body ---
{"handle":"qa-9a56737e8d94","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b644abe5-b265-4ded-8891-37bbcaaac2e7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_04e44517-24ad-4fe1-a4e3-e2d9279104e3"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44072072-8b71-48a3-acb9-64a8a10768b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44072072-8b71-48a3-acb9-64a8a10768b8
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44072072-8b71-48a3-acb9-64a8a10768b8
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
correlation: qa-9695f302-3e14-4eb1-aa5d-0db2c41cad90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9695f302-3e14-4eb1-aa5d-0db2c41cad90
Content-Type: application/json

--- request body ---
{"handle":"qa-9a56737e8d94","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9695f302-3e14-4eb1-aa5d-0db2c41cad90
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9695f302-3e14-4eb1-aa5d-0db2c41cad90"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-580da42a-dc16-4514-9da3-ac636359d43a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-580da42a-dc16-4514-9da3-ac636359d43a
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-580da42a-dc16-4514-9da3-ac636359d43a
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
correlation: qa-e64ef6ab-b985-4891-a3b7-888a5f46a285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e64ef6ab-b985-4891-a3b7-888a5f46a285
Content-Type: application/json

--- request body ---
{"handle":"qa-f7456cd69551","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e64ef6ab-b985-4891-a3b7-888a5f46a285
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e64ef6ab-b985-4891-a3b7-888a5f46a285"}
```
