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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-55f3b8e4-e679-4bc1-9d42-0f65dc8d5910` |
| 2 | `POST /v1/auth/token` | 200 | 26 | `qa-dbffe91b-41aa-4d4a-ba34-5f57a35dfefb` |
| 3 | `GET /v1/accounts/me` | 200 | 11 | `qa-e3512885-8980-4eee-9d62-fdcc084d06f1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-1765daf2-fe6a-459c-818c-1f4fab864491` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-b66b5315-c9f2-4573-b9d7-42fa5efbc593` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-55f3b8e4-e679-4bc1-9d42-0f65dc8d5910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55f3b8e4-e679-4bc1-9d42-0f65dc8d5910
Content-Type: application/json

--- request body ---
{"handle":"qa-beb80f49848b","displayName":"QA beb80f49848b","password":"****","region":"in"}

--- response: 201 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-55f3b8e4-e679-4bc1-9d42-0f65dc8d5910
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
Location: /v1/accounts/qa-beb80f49848b
X-Served-Region: in
Content-Length: 181

{"id":"acc_9916605d-9165-4729-a077-de27352e804f","handle":"qa-beb80f49848b","displayName":"QA beb80f49848b","region":"in","role":"user","createdAt":"2026-12-26T08:47:52.473531913Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dbffe91b-41aa-4d4a-ba34-5f57a35dfefb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbffe91b-41aa-4d4a-ba34-5f57a35dfefb
Content-Type: application/json

--- request body ---
{"handle":"qa-beb80f49848b","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbffe91b-41aa-4d4a-ba34-5f57a35dfefb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9916605d-9165-4729-a077-de27352e804f"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-e3512885-8980-4eee-9d62-fdcc084d06f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3512885-8980-4eee-9d62-fdcc084d06f1
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3512885-8980-4eee-9d62-fdcc084d06f1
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

{"id":"acc_9916605d-9165-4729-a077-de27352e804f","handle":"qa-beb80f49848b","displayName":"QA beb80f49848b","region":"in","role":"user","createdAt":"2026-12-26T08:47:52.473531913Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1765daf2-fe6a-459c-818c-1f4fab864491

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1765daf2-fe6a-459c-818c-1f4fab864491
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1765daf2-fe6a-459c-818c-1f4fab864491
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
correlation: qa-b66b5315-c9f2-4573-b9d7-42fa5efbc593

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b66b5315-c9f2-4573-b9d7-42fa5efbc593
Content-Type: application/json

--- request body ---
{"handle":"qa-beb80f49848b","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b66b5315-c9f2-4573-b9d7-42fa5efbc593
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b66b5315-c9f2-4573-b9d7-42fa5efbc593"}
```
