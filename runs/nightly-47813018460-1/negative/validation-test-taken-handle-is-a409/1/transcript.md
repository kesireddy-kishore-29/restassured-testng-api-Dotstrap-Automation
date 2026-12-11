# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-9a1d0ef7-8583-4e4b-bbdc-1f23a62ec3cc` |
| 2 | `POST /v1/accounts` | 409 | 17 | `qa-eb6f26d0-f2f6-4616-aa52-773c590cb810` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-76f10b2c-7c13-4913-ba25-8d5844475fb2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-fc763e3f-33ae-4ecf-845f-a8122f0504bd` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-b0577ffb-75b3-4e5d-811f-01677cc93efd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9a1d0ef7-8583-4e4b-bbdc-1f23a62ec3cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a1d0ef7-8583-4e4b-bbdc-1f23a62ec3cc
Content-Type: application/json

--- request body ---
{"handle":"qa-2ce6b924d649","displayName":"QA 2ce6b924d649","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a1d0ef7-8583-4e4b-bbdc-1f23a62ec3cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Location: /v1/accounts/qa-2ce6b924d649
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1f41606-de3d-419c-a983-00e09c5ebe6d","handle":"qa-2ce6b924d649","displayName":"QA 2ce6b924d649","region":"eu","role":"user","createdAt":"2026-12-07T11:44:43.607720989Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-eb6f26d0-f2f6-4616-aa52-773c590cb810

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb6f26d0-f2f6-4616-aa52-773c590cb810
Content-Type: application/json

--- request body ---
{"handle":"qa-2ce6b924d649","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb6f26d0-f2f6-4616-aa52-773c590cb810
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-2ce6b924d649' is in use.","instance":"/v1/accounts","correlationId":"qa-eb6f26d0-f2f6-4616-aa52-773c590cb810"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-76f10b2c-7c13-4913-ba25-8d5844475fb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76f10b2c-7c13-4913-ba25-8d5844475fb2
Content-Type: application/json

--- request body ---
{"handle":"qa-2ce6b924d649","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-76f10b2c-7c13-4913-ba25-8d5844475fb2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1f41606-de3d-419c-a983-00e09c5ebe6d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fc763e3f-33ae-4ecf-845f-a8122f0504bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc763e3f-33ae-4ecf-845f-a8122f0504bd
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fc763e3f-33ae-4ecf-845f-a8122f0504bd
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b0577ffb-75b3-4e5d-811f-01677cc93efd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0577ffb-75b3-4e5d-811f-01677cc93efd
Content-Type: application/json

--- request body ---
{"handle":"qa-2ce6b924d649","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0577ffb-75b3-4e5d-811f-01677cc93efd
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b0577ffb-75b3-4e5d-811f-01677cc93efd"}
```
