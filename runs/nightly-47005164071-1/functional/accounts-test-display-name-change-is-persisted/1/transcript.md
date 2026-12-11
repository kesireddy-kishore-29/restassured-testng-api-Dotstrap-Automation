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
| 1 | `POST /v1/accounts` | 201 | 305 | `qa-b6df1c66-0251-4671-9c56-a531db8679b0` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-764bd236-41de-42ac-97d4-0256f44d9619` |
| 3 | `PATCH /v1/accounts/me` | 200 | 33 | `qa-da3af82e-3575-486c-95b9-a6166d3fa72c` |
| 4 | `GET /v1/accounts/me` | 200 | 19 | `qa-64b83c08-0f04-4222-8656-81e98a02ccfe` |
| 5 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-61fc1c36-260f-4f8c-b808-3ac5c6c9a441` |
| 6 | `POST /v1/auth/token` | 401 | 38 | `qa-f10852e0-61b1-4bfe-94a6-43866599b628` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6df1c66-0251-4671-9c56-a531db8679b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6df1c66-0251-4671-9c56-a531db8679b0
Content-Type: application/json

--- request body ---
{"handle":"qa-50955d8a04b1","displayName":"QA 50955d8a04b1","password":"****","region":"eu"}

--- response: 201 in 305 ms ---
Date: Thu, 03 Dec 2026 00:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6df1c66-0251-4671-9c56-a531db8679b0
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
Location: /v1/accounts/qa-50955d8a04b1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4607100f-2528-42c4-a68d-dc9d42cac6fa","handle":"qa-50955d8a04b1","displayName":"QA 50955d8a04b1","region":"eu","role":"user","createdAt":"2026-12-03T00:40:34.842397733Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-764bd236-41de-42ac-97d4-0256f44d9619

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-764bd236-41de-42ac-97d4-0256f44d9619
Content-Type: application/json

--- request body ---
{"handle":"qa-50955d8a04b1","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-764bd236-41de-42ac-97d4-0256f44d9619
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4607100f-2528-42c4-a68d-dc9d42cac6fa"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-da3af82e-3575-486c-95b9-a6166d3fa72c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da3af82e-3575-486c-95b9-a6166d3fa72c
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-da3af82e-3575-486c-95b9-a6166d3fa72c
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

{"id":"acc_4607100f-2528-42c4-a68d-dc9d42cac6fa","handle":"qa-50955d8a04b1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-03T00:40:34.842397733Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-64b83c08-0f04-4222-8656-81e98a02ccfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64b83c08-0f04-4222-8656-81e98a02ccfe
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-64b83c08-0f04-4222-8656-81e98a02ccfe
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

{"id":"acc_4607100f-2528-42c4-a68d-dc9d42cac6fa","handle":"qa-50955d8a04b1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-03T00:40:34.842397733Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61fc1c36-260f-4f8c-b808-3ac5c6c9a441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61fc1c36-260f-4f8c-b808-3ac5c6c9a441
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61fc1c36-260f-4f8c-b808-3ac5c6c9a441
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
correlation: qa-f10852e0-61b1-4bfe-94a6-43866599b628

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f10852e0-61b1-4bfe-94a6-43866599b628
Content-Type: application/json

--- request body ---
{"handle":"qa-50955d8a04b1","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f10852e0-61b1-4bfe-94a6-43866599b628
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f10852e0-61b1-4bfe-94a6-43866599b628"}
```
