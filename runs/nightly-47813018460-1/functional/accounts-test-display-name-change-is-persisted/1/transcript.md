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
| 1 | `POST /v1/accounts` | 201 | 341 | `qa-09082d3f-feee-4730-84ce-145dbfa9dc36` |
| 2 | `POST /v1/auth/token` | 200 | 45 | `qa-1c3c3a40-2b49-4d31-91e1-be719b00eea5` |
| 3 | `PATCH /v1/accounts/me` | 200 | 28 | `qa-5da9dca3-8397-453c-bb2b-4ba1c501d2ba` |
| 4 | `GET /v1/accounts/me` | 200 | 19 | `qa-79e41473-3ab6-4567-8407-e0e02c26955d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-79fae866-0d7f-4044-8983-c8de7d1afa2d` |
| 6 | `POST /v1/auth/token` | 401 | 25 | `qa-69feb5df-b003-4f88-9424-c7d28fb6b30b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-09082d3f-feee-4730-84ce-145dbfa9dc36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09082d3f-feee-4730-84ce-145dbfa9dc36
Content-Type: application/json

--- request body ---
{"handle":"qa-0bce1b075a06","displayName":"QA 0bce1b075a06","password":"****","region":"eu"}

--- response: 201 in 341 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-09082d3f-feee-4730-84ce-145dbfa9dc36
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
Location: /v1/accounts/qa-0bce1b075a06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_804c367f-1b63-4677-8391-685a26034037","handle":"qa-0bce1b075a06","displayName":"QA 0bce1b075a06","region":"eu","role":"user","createdAt":"2026-12-07T11:44:47.411368209Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1c3c3a40-2b49-4d31-91e1-be719b00eea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c3c3a40-2b49-4d31-91e1-be719b00eea5
Content-Type: application/json

--- request body ---
{"handle":"qa-0bce1b075a06","password":"****"}

--- response: 200 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c3c3a40-2b49-4d31-91e1-be719b00eea5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_804c367f-1b63-4677-8391-685a26034037"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-5da9dca3-8397-453c-bb2b-4ba1c501d2ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5da9dca3-8397-453c-bb2b-4ba1c501d2ba
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-5da9dca3-8397-453c-bb2b-4ba1c501d2ba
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

{"id":"acc_804c367f-1b63-4677-8391-685a26034037","handle":"qa-0bce1b075a06","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-07T11:44:47.411368209Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-79e41473-3ab6-4567-8407-e0e02c26955d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79e41473-3ab6-4567-8407-e0e02c26955d
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-79e41473-3ab6-4567-8407-e0e02c26955d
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

{"id":"acc_804c367f-1b63-4677-8391-685a26034037","handle":"qa-0bce1b075a06","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-07T11:44:47.411368209Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79fae866-0d7f-4044-8983-c8de7d1afa2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79fae866-0d7f-4044-8983-c8de7d1afa2d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79fae866-0d7f-4044-8983-c8de7d1afa2d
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
correlation: qa-69feb5df-b003-4f88-9424-c7d28fb6b30b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69feb5df-b003-4f88-9424-c7d28fb6b30b
Content-Type: application/json

--- request body ---
{"handle":"qa-0bce1b075a06","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69feb5df-b003-4f88-9424-c7d28fb6b30b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69feb5df-b003-4f88-9424-c7d28fb6b30b"}
```
