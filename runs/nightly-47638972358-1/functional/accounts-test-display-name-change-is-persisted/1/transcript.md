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
| 1 | `POST /v1/accounts` | 201 | 474 | `qa-afffbddd-9eea-4ed1-944b-7267f8c51e8a` |
| 2 | `POST /v1/auth/token` | 200 | 45 | `qa-522e1dcc-ed1f-40a5-ba2a-b64243aea244` |
| 3 | `PATCH /v1/accounts/me` | 200 | 42 | `qa-24c7068a-41df-46d0-8166-61e814b67cbe` |
| 4 | `GET /v1/accounts/me` | 200 | 9 | `qa-5df39e76-021e-4b8d-b5e8-0cab5700378a` |
| 5 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-0cf5ccfe-af70-4de5-b829-88ecf8f98a29` |
| 6 | `POST /v1/auth/token` | 401 | 24 | `qa-8a578f6e-c607-42b3-92b8-82f4009a2ecf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-afffbddd-9eea-4ed1-944b-7267f8c51e8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afffbddd-9eea-4ed1-944b-7267f8c51e8a
Content-Type: application/json

--- request body ---
{"handle":"qa-8b710f0d3892","displayName":"QA 8b710f0d3892","password":"****","region":"eu"}

--- response: 201 in 474 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-afffbddd-9eea-4ed1-944b-7267f8c51e8a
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
Location: /v1/accounts/qa-8b710f0d3892
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35985e73-5e81-4afc-a5ee-2fb09e8dc3c2","handle":"qa-8b710f0d3892","displayName":"QA 8b710f0d3892","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.580655880Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-522e1dcc-ed1f-40a5-ba2a-b64243aea244

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-522e1dcc-ed1f-40a5-ba2a-b64243aea244
Content-Type: application/json

--- request body ---
{"handle":"qa-8b710f0d3892","password":"****"}

--- response: 200 in 45 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-522e1dcc-ed1f-40a5-ba2a-b64243aea244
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35985e73-5e81-4afc-a5ee-2fb09e8dc3c2"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-24c7068a-41df-46d0-8166-61e814b67cbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24c7068a-41df-46d0-8166-61e814b67cbe
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 42 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-24c7068a-41df-46d0-8166-61e814b67cbe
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

{"id":"acc_35985e73-5e81-4afc-a5ee-2fb09e8dc3c2","handle":"qa-8b710f0d3892","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.580655880Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-5df39e76-021e-4b8d-b5e8-0cab5700378a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5df39e76-021e-4b8d-b5e8-0cab5700378a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-5df39e76-021e-4b8d-b5e8-0cab5700378a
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

{"id":"acc_35985e73-5e81-4afc-a5ee-2fb09e8dc3c2","handle":"qa-8b710f0d3892","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.580655880Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0cf5ccfe-af70-4de5-b829-88ecf8f98a29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cf5ccfe-af70-4de5-b829-88ecf8f98a29
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0cf5ccfe-af70-4de5-b829-88ecf8f98a29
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
correlation: qa-8a578f6e-c607-42b3-92b8-82f4009a2ecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a578f6e-c607-42b3-92b8-82f4009a2ecf
Content-Type: application/json

--- request body ---
{"handle":"qa-8b710f0d3892","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a578f6e-c607-42b3-92b8-82f4009a2ecf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a578f6e-c607-42b3-92b8-82f4009a2ecf"}
```
