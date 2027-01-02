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
| 1 | `POST /v1/accounts` | 201 | 450 | `qa-0b7ddca8-ce7d-4868-82b5-c85110291757` |
| 2 | `POST /v1/auth/token` | 200 | 65 | `qa-66701768-8c16-4c44-9fae-ab8ab901dc42` |
| 3 | `PATCH /v1/accounts/me` | 200 | 43 | `qa-bd1ee4c0-7383-420b-86b4-21179ecb09ef` |
| 4 | `GET /v1/accounts/me` | 200 | 19 | `qa-6fb825c8-1a5a-43b4-bfa1-a95dcab9b35e` |
| 5 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-6d781f0d-d0ff-455b-bbc6-42e793bf5c71` |
| 6 | `POST /v1/auth/token` | 401 | 33 | `qa-766879dc-64bb-4ccd-82f2-968b60b3c777` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0b7ddca8-ce7d-4868-82b5-c85110291757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b7ddca8-ce7d-4868-82b5-c85110291757
Content-Type: application/json

--- request body ---
{"handle":"qa-f2d645ba32ea","displayName":"QA f2d645ba32ea","password":"****","region":"eu"}

--- response: 201 in 450 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b7ddca8-ce7d-4868-82b5-c85110291757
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
Location: /v1/accounts/qa-f2d645ba32ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddf77d03-64ed-4892-af23-ce7f985e763c","handle":"qa-f2d645ba32ea","displayName":"QA f2d645ba32ea","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.888435122Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-66701768-8c16-4c44-9fae-ab8ab901dc42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66701768-8c16-4c44-9fae-ab8ab901dc42
Content-Type: application/json

--- request body ---
{"handle":"qa-f2d645ba32ea","password":"****"}

--- response: 200 in 65 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-66701768-8c16-4c44-9fae-ab8ab901dc42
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddf77d03-64ed-4892-af23-ce7f985e763c"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-bd1ee4c0-7383-420b-86b4-21179ecb09ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd1ee4c0-7383-420b-86b4-21179ecb09ef
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 43 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd1ee4c0-7383-420b-86b4-21179ecb09ef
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

{"id":"acc_ddf77d03-64ed-4892-af23-ce7f985e763c","handle":"qa-f2d645ba32ea","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.888435122Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-6fb825c8-1a5a-43b4-bfa1-a95dcab9b35e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fb825c8-1a5a-43b4-bfa1-a95dcab9b35e
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fb825c8-1a5a-43b4-bfa1-a95dcab9b35e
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

{"id":"acc_ddf77d03-64ed-4892-af23-ce7f985e763c","handle":"qa-f2d645ba32ea","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.888435122Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d781f0d-d0ff-455b-bbc6-42e793bf5c71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d781f0d-d0ff-455b-bbc6-42e793bf5c71
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6d781f0d-d0ff-455b-bbc6-42e793bf5c71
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
correlation: qa-766879dc-64bb-4ccd-82f2-968b60b3c777

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-766879dc-64bb-4ccd-82f2-968b60b3c777
Content-Type: application/json

--- request body ---
{"handle":"qa-f2d645ba32ea","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-766879dc-64bb-4ccd-82f2-968b60b3c777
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-766879dc-64bb-4ccd-82f2-968b60b3c777"}
```
