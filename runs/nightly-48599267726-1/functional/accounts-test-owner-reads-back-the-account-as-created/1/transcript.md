# Transcript: The owner reads back exactly what was created

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#ownerReadsBackTheAccountAsCreated` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-1ffdaf88-4788-4874-af77-d6be26dd5cc6` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-9384de83-367f-4f23-a0d2-4319c3e6d0a4` |
| 3 | `GET /v1/accounts/me` | 200 | 6 | `qa-52352a09-088c-4967-8de5-74a2fff43f72` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-5f4fbac6-c255-4da4-bc19-dcdd6476be51` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-dfbd6d7c-3e26-4ef5-8305-6b389dd0ea3f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ffdaf88-4788-4874-af77-d6be26dd5cc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ffdaf88-4788-4874-af77-d6be26dd5cc6
Content-Type: application/json

--- request body ---
{"handle":"qa-4d45f1c83e7a","displayName":"QA 4d45f1c83e7a","password":"****","region":"in"}

--- response: 201 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ffdaf88-4788-4874-af77-d6be26dd5cc6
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
Location: /v1/accounts/qa-4d45f1c83e7a
X-Served-Region: in
Content-Length: 181

{"id":"acc_6279506f-65fd-4822-9be5-3eead8077c0d","handle":"qa-4d45f1c83e7a","displayName":"QA 4d45f1c83e7a","region":"in","role":"user","createdAt":"2026-12-10T16:58:16.162688680Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9384de83-367f-4f23-a0d2-4319c3e6d0a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9384de83-367f-4f23-a0d2-4319c3e6d0a4
Content-Type: application/json

--- request body ---
{"handle":"qa-4d45f1c83e7a","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9384de83-367f-4f23-a0d2-4319c3e6d0a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6279506f-65fd-4822-9be5-3eead8077c0d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-52352a09-088c-4967-8de5-74a2fff43f72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52352a09-088c-4967-8de5-74a2fff43f72
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-52352a09-088c-4967-8de5-74a2fff43f72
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
X-Served-Region: in
Content-Length: 181

{"id":"acc_6279506f-65fd-4822-9be5-3eead8077c0d","handle":"qa-4d45f1c83e7a","displayName":"QA 4d45f1c83e7a","region":"in","role":"user","createdAt":"2026-12-10T16:58:16.162688680Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f4fbac6-c255-4da4-bc19-dcdd6476be51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f4fbac6-c255-4da4-bc19-dcdd6476be51
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f4fbac6-c255-4da4-bc19-dcdd6476be51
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
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-dfbd6d7c-3e26-4ef5-8305-6b389dd0ea3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfbd6d7c-3e26-4ef5-8305-6b389dd0ea3f
Content-Type: application/json

--- request body ---
{"handle":"qa-4d45f1c83e7a","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfbd6d7c-3e26-4ef5-8305-6b389dd0ea3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfbd6d7c-3e26-4ef5-8305-6b389dd0ea3f"}
```
