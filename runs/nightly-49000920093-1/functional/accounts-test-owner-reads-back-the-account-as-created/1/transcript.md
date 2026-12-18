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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-139718d0-c5cf-4697-8e3f-3eaef9c6fe63` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-8e81e1d6-0c24-482e-a365-307f8074ce6d` |
| 3 | `GET /v1/accounts/me` | 200 | 6 | `qa-7c14c2ff-b909-45ca-ab3b-1c4d65e88ea3` |
| 4 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-37de36cc-a391-4e5b-833c-a8bc2f5b6c0e` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-70a7fb8b-30d5-4a19-9f0c-cf0b39c4fed4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-139718d0-c5cf-4697-8e3f-3eaef9c6fe63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-139718d0-c5cf-4697-8e3f-3eaef9c6fe63
Content-Type: application/json

--- request body ---
{"handle":"qa-425c38856427","displayName":"QA 425c38856427","password":"****","region":"in"}

--- response: 201 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-139718d0-c5cf-4697-8e3f-3eaef9c6fe63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Location: /v1/accounts/qa-425c38856427
X-Served-Region: in
Content-Length: 181

{"id":"acc_996ffcc2-c308-4be2-b14c-c00522456b9b","handle":"qa-425c38856427","displayName":"QA 425c38856427","region":"in","role":"user","createdAt":"2026-12-12T17:00:15.379298221Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8e81e1d6-0c24-482e-a365-307f8074ce6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e81e1d6-0c24-482e-a365-307f8074ce6d
Content-Type: application/json

--- request body ---
{"handle":"qa-425c38856427","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e81e1d6-0c24-482e-a365-307f8074ce6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_996ffcc2-c308-4be2-b14c-c00522456b9b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-7c14c2ff-b909-45ca-ab3b-1c4d65e88ea3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c14c2ff-b909-45ca-ab3b-1c4d65e88ea3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c14c2ff-b909-45ca-ab3b-1c4d65e88ea3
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

{"id":"acc_996ffcc2-c308-4be2-b14c-c00522456b9b","handle":"qa-425c38856427","displayName":"QA 425c38856427","region":"in","role":"user","createdAt":"2026-12-12T17:00:15.379298221Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-37de36cc-a391-4e5b-833c-a8bc2f5b6c0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37de36cc-a391-4e5b-833c-a8bc2f5b6c0e
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-37de36cc-a391-4e5b-833c-a8bc2f5b6c0e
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
correlation: qa-70a7fb8b-30d5-4a19-9f0c-cf0b39c4fed4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70a7fb8b-30d5-4a19-9f0c-cf0b39c4fed4
Content-Type: application/json

--- request body ---
{"handle":"qa-425c38856427","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-70a7fb8b-30d5-4a19-9f0c-cf0b39c4fed4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-70a7fb8b-30d5-4a19-9f0c-cf0b39c4fed4"}
```
