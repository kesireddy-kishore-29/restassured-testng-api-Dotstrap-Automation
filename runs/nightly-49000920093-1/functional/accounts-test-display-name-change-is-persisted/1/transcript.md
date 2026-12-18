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
| 1 | `POST /v1/accounts` | 201 | 481 | `qa-361f7e97-1912-4cf9-a95d-783ecc3a2292` |
| 2 | `POST /v1/auth/token` | 200 | 60 | `qa-bfc6e5a0-19cf-4834-93d7-1812c17f17bd` |
| 3 | `PATCH /v1/accounts/me` | 200 | 47 | `qa-1e49ceb9-0178-4bf1-a0f5-ee32e68b797d` |
| 4 | `GET /v1/accounts/me` | 200 | 12 | `qa-b8d8ed2a-507d-4b34-beaf-fc64bda96ace` |
| 5 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-fc7b797e-9042-4691-b179-69457bdb28a6` |
| 6 | `POST /v1/auth/token` | 401 | 25 | `qa-3102ce93-b012-4448-a7e2-e44762da61a1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-361f7e97-1912-4cf9-a95d-783ecc3a2292

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-361f7e97-1912-4cf9-a95d-783ecc3a2292
Content-Type: application/json

--- request body ---
{"handle":"qa-917160a509b7","displayName":"QA 917160a509b7","password":"****","region":"eu"}

--- response: 201 in 481 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-361f7e97-1912-4cf9-a95d-783ecc3a2292
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-917160a509b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9ec535de-f5cb-4c0b-9967-c3032f8db880","handle":"qa-917160a509b7","displayName":"QA 917160a509b7","region":"eu","role":"user","createdAt":"2026-12-12T17:00:14.290959322Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bfc6e5a0-19cf-4834-93d7-1812c17f17bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfc6e5a0-19cf-4834-93d7-1812c17f17bd
Content-Type: application/json

--- request body ---
{"handle":"qa-917160a509b7","password":"****"}

--- response: 200 in 60 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-bfc6e5a0-19cf-4834-93d7-1812c17f17bd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9ec535de-f5cb-4c0b-9967-c3032f8db880"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-1e49ceb9-0178-4bf1-a0f5-ee32e68b797d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e49ceb9-0178-4bf1-a0f5-ee32e68b797d
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 47 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e49ceb9-0178-4bf1-a0f5-ee32e68b797d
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

{"id":"acc_9ec535de-f5cb-4c0b-9967-c3032f8db880","handle":"qa-917160a509b7","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-12T17:00:14.290959322Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-b8d8ed2a-507d-4b34-beaf-fc64bda96ace

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8d8ed2a-507d-4b34-beaf-fc64bda96ace
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8d8ed2a-507d-4b34-beaf-fc64bda96ace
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

{"id":"acc_9ec535de-f5cb-4c0b-9967-c3032f8db880","handle":"qa-917160a509b7","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-12T17:00:14.290959322Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fc7b797e-9042-4691-b179-69457bdb28a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc7b797e-9042-4691-b179-69457bdb28a6
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fc7b797e-9042-4691-b179-69457bdb28a6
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
correlation: qa-3102ce93-b012-4448-a7e2-e44762da61a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3102ce93-b012-4448-a7e2-e44762da61a1
Content-Type: application/json

--- request body ---
{"handle":"qa-917160a509b7","password":"****"}

--- response: 401 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3102ce93-b012-4448-a7e2-e44762da61a1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3102ce93-b012-4448-a7e2-e44762da61a1"}
```
