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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-501be5e0-4739-498f-98cc-3c3e710c4be4` |
| 2 | `POST /v1/auth/token` | 200 | 11 | `qa-04fa6425-677a-465c-acb5-fe6e7f3ac3c2` |
| 3 | `GET /v1/accounts/me` | 200 | 11 | `qa-d38d5255-8598-43b6-a28a-622f7fe6512a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-18b2db72-bab6-4646-878e-dee71278d282` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-f2eba99d-3e3d-43d9-aa15-03d74bfaaddd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-501be5e0-4739-498f-98cc-3c3e710c4be4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-501be5e0-4739-498f-98cc-3c3e710c4be4
Content-Type: application/json

--- request body ---
{"handle":"qa-fb09bed60830","displayName":"QA fb09bed60830","password":"****","region":"in"}

--- response: 201 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-501be5e0-4739-498f-98cc-3c3e710c4be4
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
Location: /v1/accounts/qa-fb09bed60830
X-Served-Region: in
Content-Length: 181

{"id":"acc_022cd3bb-72e3-4117-a2a8-58f43fe8e187","handle":"qa-fb09bed60830","displayName":"QA fb09bed60830","region":"in","role":"user","createdAt":"2026-12-13T16:11:35.205484854Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-04fa6425-677a-465c-acb5-fe6e7f3ac3c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04fa6425-677a-465c-acb5-fe6e7f3ac3c2
Content-Type: application/json

--- request body ---
{"handle":"qa-fb09bed60830","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-04fa6425-677a-465c-acb5-fe6e7f3ac3c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_022cd3bb-72e3-4117-a2a8-58f43fe8e187"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d38d5255-8598-43b6-a28a-622f7fe6512a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d38d5255-8598-43b6-a28a-622f7fe6512a
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-d38d5255-8598-43b6-a28a-622f7fe6512a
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

{"id":"acc_022cd3bb-72e3-4117-a2a8-58f43fe8e187","handle":"qa-fb09bed60830","displayName":"QA fb09bed60830","region":"in","role":"user","createdAt":"2026-12-13T16:11:35.205484854Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-18b2db72-bab6-4646-878e-dee71278d282

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18b2db72-bab6-4646-878e-dee71278d282
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-18b2db72-bab6-4646-878e-dee71278d282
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
correlation: qa-f2eba99d-3e3d-43d9-aa15-03d74bfaaddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2eba99d-3e3d-43d9-aa15-03d74bfaaddd
Content-Type: application/json

--- request body ---
{"handle":"qa-fb09bed60830","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2eba99d-3e3d-43d9-aa15-03d74bfaaddd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2eba99d-3e3d-43d9-aa15-03d74bfaaddd"}
```
