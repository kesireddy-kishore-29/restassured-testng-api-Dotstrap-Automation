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
| 1 | `POST /v1/accounts` | 201 | 446 | `qa-1d058bb5-7763-4cc1-a86c-b1b6686fa0b4` |
| 2 | `POST /v1/auth/token` | 200 | 50 | `qa-ad30c35e-a3c6-4800-905d-9a0c5349539c` |
| 3 | `PATCH /v1/accounts/me` | 200 | 38 | `qa-ef399186-ae2f-4cc7-beb7-8de5013e6f46` |
| 4 | `GET /v1/accounts/me` | 200 | 22 | `qa-2a2880ce-0c51-4646-bbfa-2ce5fdadba5e` |
| 5 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-612631b3-86cb-4c62-9a20-e1ff3bf581b4` |
| 6 | `POST /v1/auth/token` | 401 | 36 | `qa-e6cc66b3-ed1b-46d8-b3e3-caa3707d1deb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d058bb5-7763-4cc1-a86c-b1b6686fa0b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d058bb5-7763-4cc1-a86c-b1b6686fa0b4
Content-Type: application/json

--- request body ---
{"handle":"qa-e860694eafe4","displayName":"QA e860694eafe4","password":"****","region":"eu"}

--- response: 201 in 446 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d058bb5-7763-4cc1-a86c-b1b6686fa0b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-e860694eafe4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_77079939-9019-43e4-8e67-eced8216ada6","handle":"qa-e860694eafe4","displayName":"QA e860694eafe4","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.930282043Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ad30c35e-a3c6-4800-905d-9a0c5349539c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad30c35e-a3c6-4800-905d-9a0c5349539c
Content-Type: application/json

--- request body ---
{"handle":"qa-e860694eafe4","password":"****"}

--- response: 200 in 50 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad30c35e-a3c6-4800-905d-9a0c5349539c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77079939-9019-43e4-8e67-eced8216ada6"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ef399186-ae2f-4cc7-beb7-8de5013e6f46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef399186-ae2f-4cc7-beb7-8de5013e6f46
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 38 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef399186-ae2f-4cc7-beb7-8de5013e6f46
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

{"id":"acc_77079939-9019-43e4-8e67-eced8216ada6","handle":"qa-e860694eafe4","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.930282043Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-2a2880ce-0c51-4646-bbfa-2ce5fdadba5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a2880ce-0c51-4646-bbfa-2ce5fdadba5e
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a2880ce-0c51-4646-bbfa-2ce5fdadba5e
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

{"id":"acc_77079939-9019-43e4-8e67-eced8216ada6","handle":"qa-e860694eafe4","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.930282043Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-612631b3-86cb-4c62-9a20-e1ff3bf581b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-612631b3-86cb-4c62-9a20-e1ff3bf581b4
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-612631b3-86cb-4c62-9a20-e1ff3bf581b4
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
correlation: qa-e6cc66b3-ed1b-46d8-b3e3-caa3707d1deb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6cc66b3-ed1b-46d8-b3e3-caa3707d1deb
Content-Type: application/json

--- request body ---
{"handle":"qa-e860694eafe4","password":"****"}

--- response: 401 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e6cc66b3-ed1b-46d8-b3e3-caa3707d1deb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e6cc66b3-ed1b-46d8-b3e3-caa3707d1deb"}
```
