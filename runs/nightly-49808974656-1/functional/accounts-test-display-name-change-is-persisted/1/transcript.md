# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 337 | `qa-7ce3099a-3ff6-4e28-9929-641e1a16c9ca` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-5ec0746c-397b-46ed-804e-0a2cbb9c354a` |
| 3 | `PATCH /v1/accounts/me` | 200 | 35 | `qa-6386e8dc-2922-4407-85be-ac51d980d662` |
| 4 | `GET /v1/accounts/me` | 200 | 16 | `qa-34741cd2-07bd-460b-8ca7-d1c719d812de` |
| 5 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-2e687ad5-5ba3-4d8d-8cad-ac0018a116fb` |
| 6 | `POST /v1/auth/token` | 401 | 24 | `qa-158b0aae-8a33-4ec8-8313-ec53b68c85bc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7ce3099a-3ff6-4e28-9929-641e1a16c9ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ce3099a-3ff6-4e28-9929-641e1a16c9ca
Content-Type: application/json

--- request body ---
{"handle":"qa-f3457b827ae5","displayName":"QA f3457b827ae5","password":"****","region":"eu"}

--- response: 201 in 337 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ce3099a-3ff6-4e28-9929-641e1a16c9ca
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
Location: /v1/accounts/qa-f3457b827ae5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57e54543-a215-4537-8d9e-2680987e9714","handle":"qa-f3457b827ae5","displayName":"QA f3457b827ae5","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.361730284Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5ec0746c-397b-46ed-804e-0a2cbb9c354a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ec0746c-397b-46ed-804e-0a2cbb9c354a
Content-Type: application/json

--- request body ---
{"handle":"qa-f3457b827ae5","password":"****"}

--- response: 200 in 42 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ec0746c-397b-46ed-804e-0a2cbb9c354a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57e54543-a215-4537-8d9e-2680987e9714"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-6386e8dc-2922-4407-85be-ac51d980d662

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6386e8dc-2922-4407-85be-ac51d980d662
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 35 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6386e8dc-2922-4407-85be-ac51d980d662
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
Content-Length: 179

{"id":"acc_57e54543-a215-4537-8d9e-2680987e9714","handle":"qa-f3457b827ae5","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.361730284Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-34741cd2-07bd-460b-8ca7-d1c719d812de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34741cd2-07bd-460b-8ca7-d1c719d812de
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-34741cd2-07bd-460b-8ca7-d1c719d812de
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
Content-Length: 179

{"id":"acc_57e54543-a215-4537-8d9e-2680987e9714","handle":"qa-f3457b827ae5","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-16T13:34:42.361730284Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2e687ad5-5ba3-4d8d-8cad-ac0018a116fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e687ad5-5ba3-4d8d-8cad-ac0018a116fb
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2e687ad5-5ba3-4d8d-8cad-ac0018a116fb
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-158b0aae-8a33-4ec8-8313-ec53b68c85bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-158b0aae-8a33-4ec8-8313-ec53b68c85bc
Content-Type: application/json

--- request body ---
{"handle":"qa-f3457b827ae5","password":"****"}

--- response: 401 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-158b0aae-8a33-4ec8-8313-ec53b68c85bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-158b0aae-8a33-4ec8-8313-ec53b68c85bc"}
```
