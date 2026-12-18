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
| 1 | `POST /v1/accounts` | 201 | 357 | `qa-27bbf11b-a49d-41d5-aaf8-fef4f0be3ba1` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-51c66c7d-d76b-4240-abb1-bba4fff07f0d` |
| 3 | `GET /v1/accounts/me` | 200 | 41 | `qa-d1331961-99d9-4aac-b770-a6a1c0ce6fb8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-dcfc7d6a-e81f-4d39-b0a3-af858aed78c7` |
| 5 | `POST /v1/auth/token` | 401 | 26 | `qa-d6890c65-eb03-4502-adcd-e96ccece8a30` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-27bbf11b-a49d-41d5-aaf8-fef4f0be3ba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27bbf11b-a49d-41d5-aaf8-fef4f0be3ba1
Content-Type: application/json

--- request body ---
{"handle":"qa-d3244f348f88","displayName":"QA d3244f348f88","password":"****","region":"in"}

--- response: 201 in 357 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-27bbf11b-a49d-41d5-aaf8-fef4f0be3ba1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-d3244f348f88
X-Served-Region: in
Content-Length: 181

{"id":"acc_a50ab3d8-5bff-47d4-9a05-6e8eb99f0693","handle":"qa-d3244f348f88","displayName":"QA d3244f348f88","region":"in","role":"user","createdAt":"2026-12-15T21:50:32.503709947Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-51c66c7d-d76b-4240-abb1-bba4fff07f0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51c66c7d-d76b-4240-abb1-bba4fff07f0d
Content-Type: application/json

--- request body ---
{"handle":"qa-d3244f348f88","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-51c66c7d-d76b-4240-abb1-bba4fff07f0d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a50ab3d8-5bff-47d4-9a05-6e8eb99f0693"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-d1331961-99d9-4aac-b770-a6a1c0ce6fb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1331961-99d9-4aac-b770-a6a1c0ce6fb8
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1331961-99d9-4aac-b770-a6a1c0ce6fb8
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

{"id":"acc_a50ab3d8-5bff-47d4-9a05-6e8eb99f0693","handle":"qa-d3244f348f88","displayName":"QA d3244f348f88","region":"in","role":"user","createdAt":"2026-12-15T21:50:32.503709947Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dcfc7d6a-e81f-4d39-b0a3-af858aed78c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcfc7d6a-e81f-4d39-b0a3-af858aed78c7
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dcfc7d6a-e81f-4d39-b0a3-af858aed78c7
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
correlation: qa-d6890c65-eb03-4502-adcd-e96ccece8a30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6890c65-eb03-4502-adcd-e96ccece8a30
Content-Type: application/json

--- request body ---
{"handle":"qa-d3244f348f88","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6890c65-eb03-4502-adcd-e96ccece8a30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6890c65-eb03-4502-adcd-e96ccece8a30"}
```
