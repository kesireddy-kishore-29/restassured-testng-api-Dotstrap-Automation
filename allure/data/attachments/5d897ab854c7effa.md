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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-13ff01b5-5db6-4feb-a5b5-67f25e99b62e` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-17c98717-4129-4c37-a489-34b8d2c53cda` |
| 3 | `GET /v1/accounts/me` | 200 | 12 | `qa-41d3823f-e8e3-4701-842b-b8c6997f781c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-c4925703-3e9d-41df-ac1a-7d604f23b33d` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-6d4b21c1-afbf-4365-9fbf-2afa2f4f45f3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-13ff01b5-5db6-4feb-a5b5-67f25e99b62e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13ff01b5-5db6-4feb-a5b5-67f25e99b62e
Content-Type: application/json

--- request body ---
{"handle":"qa-f77709f14edb","displayName":"QA f77709f14edb","password":"****","region":"in"}

--- response: 201 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-13ff01b5-5db6-4feb-a5b5-67f25e99b62e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-f77709f14edb
X-Served-Region: in
Content-Length: 181

{"id":"acc_c423a589-3776-4870-b545-025a0248a256","handle":"qa-f77709f14edb","displayName":"QA f77709f14edb","region":"in","role":"user","createdAt":"2027-01-02T09:19:31.689203426Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-17c98717-4129-4c37-a489-34b8d2c53cda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c98717-4129-4c37-a489-34b8d2c53cda
Content-Type: application/json

--- request body ---
{"handle":"qa-f77709f14edb","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-17c98717-4129-4c37-a489-34b8d2c53cda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c423a589-3776-4870-b545-025a0248a256"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-41d3823f-e8e3-4701-842b-b8c6997f781c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41d3823f-e8e3-4701-842b-b8c6997f781c
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-41d3823f-e8e3-4701-842b-b8c6997f781c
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

{"id":"acc_c423a589-3776-4870-b545-025a0248a256","handle":"qa-f77709f14edb","displayName":"QA f77709f14edb","region":"in","role":"user","createdAt":"2027-01-02T09:19:31.689203426Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c4925703-3e9d-41df-ac1a-7d604f23b33d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4925703-3e9d-41df-ac1a-7d604f23b33d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c4925703-3e9d-41df-ac1a-7d604f23b33d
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
correlation: qa-6d4b21c1-afbf-4365-9fbf-2afa2f4f45f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d4b21c1-afbf-4365-9fbf-2afa2f4f45f3
Content-Type: application/json

--- request body ---
{"handle":"qa-f77709f14edb","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d4b21c1-afbf-4365-9fbf-2afa2f4f45f3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d4b21c1-afbf-4365-9fbf-2afa2f4f45f3"}
```
