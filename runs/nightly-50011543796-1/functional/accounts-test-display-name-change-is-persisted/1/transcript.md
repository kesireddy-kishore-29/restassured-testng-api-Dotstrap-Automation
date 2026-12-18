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
| 1 | `POST /v1/accounts` | 201 | 350 | `qa-7817a875-9979-4e43-969e-462b782005e3` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-7ae7df0d-d32c-4904-88dc-a78abf175c76` |
| 3 | `PATCH /v1/accounts/me` | 200 | 34 | `qa-070dfdce-b495-43d9-aeed-11ed81abeae4` |
| 4 | `GET /v1/accounts/me` | 200 | 21 | `qa-de4e52d7-88b0-4519-b977-4ba4090914bc` |
| 5 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-d3d08d2b-6706-4733-89d1-f88b1b26ff1d` |
| 6 | `POST /v1/auth/token` | 401 | 23 | `qa-15369d74-1895-413e-afd9-9dae40489bbf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7817a875-9979-4e43-969e-462b782005e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7817a875-9979-4e43-969e-462b782005e3
Content-Type: application/json

--- request body ---
{"handle":"qa-c550fcd475f1","displayName":"QA c550fcd475f1","password":"****","region":"eu"}

--- response: 201 in 350 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-7817a875-9979-4e43-969e-462b782005e3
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
Location: /v1/accounts/qa-c550fcd475f1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f7ddd9a4-1c14-4495-892d-cadd335dfaa2","handle":"qa-c550fcd475f1","displayName":"QA c550fcd475f1","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.595851395Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7ae7df0d-d32c-4904-88dc-a78abf175c76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ae7df0d-d32c-4904-88dc-a78abf175c76
Content-Type: application/json

--- request body ---
{"handle":"qa-c550fcd475f1","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ae7df0d-d32c-4904-88dc-a78abf175c76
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f7ddd9a4-1c14-4495-892d-cadd335dfaa2"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-070dfdce-b495-43d9-aeed-11ed81abeae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-070dfdce-b495-43d9-aeed-11ed81abeae4
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-070dfdce-b495-43d9-aeed-11ed81abeae4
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

{"id":"acc_f7ddd9a4-1c14-4495-892d-cadd335dfaa2","handle":"qa-c550fcd475f1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.595851395Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-de4e52d7-88b0-4519-b977-4ba4090914bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de4e52d7-88b0-4519-b977-4ba4090914bc
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-de4e52d7-88b0-4519-b977-4ba4090914bc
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

{"id":"acc_f7ddd9a4-1c14-4495-892d-cadd335dfaa2","handle":"qa-c550fcd475f1","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.595851395Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3d08d2b-6706-4733-89d1-f88b1b26ff1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3d08d2b-6706-4733-89d1-f88b1b26ff1d
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3d08d2b-6706-4733-89d1-f88b1b26ff1d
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
correlation: qa-15369d74-1895-413e-afd9-9dae40489bbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15369d74-1895-413e-afd9-9dae40489bbf
Content-Type: application/json

--- request body ---
{"handle":"qa-c550fcd475f1","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15369d74-1895-413e-afd9-9dae40489bbf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15369d74-1895-413e-afd9-9dae40489bbf"}
```
