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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-9984837b-bb8f-4851-aa03-f53e24185e14` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-fcd81acd-29a1-48cd-a79f-cfe38a0decd6` |
| 3 | `GET /v1/accounts/me` | 200 | 10 | `qa-f2456252-1cce-4ef1-a5c2-27e4a75d7294` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7f505d7b-0498-40b9-842d-bf2343b9b3a2` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-b4504673-e82c-4fef-bdda-88ce54650bf6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9984837b-bb8f-4851-aa03-f53e24185e14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9984837b-bb8f-4851-aa03-f53e24185e14
Content-Type: application/json

--- request body ---
{"handle":"qa-7641fef1a036","displayName":"QA 7641fef1a036","password":"****","region":"in"}

--- response: 201 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9984837b-bb8f-4851-aa03-f53e24185e14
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
Location: /v1/accounts/qa-7641fef1a036
X-Served-Region: in
Content-Length: 181

{"id":"acc_97e63286-c5b2-4e50-85c7-476ffa7360ff","handle":"qa-7641fef1a036","displayName":"QA 7641fef1a036","region":"in","role":"user","createdAt":"2026-12-05T10:53:44.637345174Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fcd81acd-29a1-48cd-a79f-cfe38a0decd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcd81acd-29a1-48cd-a79f-cfe38a0decd6
Content-Type: application/json

--- request body ---
{"handle":"qa-7641fef1a036","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcd81acd-29a1-48cd-a79f-cfe38a0decd6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97e63286-c5b2-4e50-85c7-476ffa7360ff"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f2456252-1cce-4ef1-a5c2-27e4a75d7294

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2456252-1cce-4ef1-a5c2-27e4a75d7294
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2456252-1cce-4ef1-a5c2-27e4a75d7294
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

{"id":"acc_97e63286-c5b2-4e50-85c7-476ffa7360ff","handle":"qa-7641fef1a036","displayName":"QA 7641fef1a036","region":"in","role":"user","createdAt":"2026-12-05T10:53:44.637345174Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7f505d7b-0498-40b9-842d-bf2343b9b3a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f505d7b-0498-40b9-842d-bf2343b9b3a2
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7f505d7b-0498-40b9-842d-bf2343b9b3a2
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
correlation: qa-b4504673-e82c-4fef-bdda-88ce54650bf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4504673-e82c-4fef-bdda-88ce54650bf6
Content-Type: application/json

--- request body ---
{"handle":"qa-7641fef1a036","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4504673-e82c-4fef-bdda-88ce54650bf6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4504673-e82c-4fef-bdda-88ce54650bf6"}
```
