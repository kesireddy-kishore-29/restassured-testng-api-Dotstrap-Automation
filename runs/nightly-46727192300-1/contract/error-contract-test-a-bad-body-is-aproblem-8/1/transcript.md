# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-9c71fe9f-6d60-4cb5-b7ed-757c92c3f98f` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-9bbbbf4b-f0f7-4b20-9834-4fbf830a585e` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-d179f8ca-847e-4e9e-9185-9d1e515b1b51` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-f9563f27-5dfc-4e3b-8282-39410a079bfb` |
| 5 | `PATCH /v1/accounts/me` | 422 | 17 | `qa-9e0946eb-9f5d-4f9a-8fd3-cbda930bba12` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-a846b7a8-c596-4bef-ae7a-5dadba4ac319` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-2fa059cf-c584-4c85-947c-cfdfbc41ead1` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-56c890a3-3dce-44cd-a200-a350f52a8bf1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-50b8a17b-66d1-4845-9db4-a028f953cf84` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-9d038c15-2135-4aec-9f0a-99ea58b4bef9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9c71fe9f-6d60-4cb5-b7ed-757c92c3f98f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c71fe9f-6d60-4cb5-b7ed-757c92c3f98f
Content-Type: application/json

--- request body ---
{"handle":"qa-d34256dd2c51","displayName":"QA d34256dd2c51","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c71fe9f-6d60-4cb5-b7ed-757c92c3f98f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Location: /v1/accounts/qa-d34256dd2c51
X-Served-Region: eu
Content-Length: 181

{"id":"acc_356dabbd-dd13-464c-b8e3-ee22bbd4be4f","handle":"qa-d34256dd2c51","displayName":"QA d34256dd2c51","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.500941276Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9bbbbf4b-f0f7-4b20-9834-4fbf830a585e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bbbbf4b-f0f7-4b20-9834-4fbf830a585e
Content-Type: application/json

--- request body ---
{"handle":"qa-6e5bd75e0da2","displayName":"QA 6e5bd75e0da2","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bbbbf4b-f0f7-4b20-9834-4fbf830a585e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Location: /v1/accounts/qa-6e5bd75e0da2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a62c4a82-e721-4d5f-8a57-103bb3005178","handle":"qa-6e5bd75e0da2","displayName":"QA 6e5bd75e0da2","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.538282112Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d179f8ca-847e-4e9e-9185-9d1e515b1b51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d179f8ca-847e-4e9e-9185-9d1e515b1b51
Content-Type: application/json

--- request body ---
{"handle":"qa-d34256dd2c51","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d179f8ca-847e-4e9e-9185-9d1e515b1b51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_356dabbd-dd13-464c-b8e3-ee22bbd4be4f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f9563f27-5dfc-4e3b-8282-39410a079bfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9563f27-5dfc-4e3b-8282-39410a079bfb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6e5bd75e0da2","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9563f27-5dfc-4e3b-8282-39410a079bfb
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
Location: /v1/conversations/cnv_ff91fec5-b1d0-41e7-8bfc-a35de962bbb4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ff91fec5-b1d0-41e7-8bfc-a35de962bbb4","subject":"Error contract","status":"open","region":"eu","participants":["qa-d34256dd2c51","qa-6e5bd75e0da2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.594606014Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-9e0946eb-9f5d-4f9a-8fd3-cbda930bba12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e0946eb-9f5d-4f9a-8fd3-cbda930bba12
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e0946eb-9f5d-4f9a-8fd3-cbda930bba12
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-9e0946eb-9f5d-4f9a-8fd3-cbda930bba12","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a846b7a8-c596-4bef-ae7a-5dadba4ac319

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a846b7a8-c596-4bef-ae7a-5dadba4ac319
Content-Type: application/json

--- request body ---
{"handle":"qa-6e5bd75e0da2","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a846b7a8-c596-4bef-ae7a-5dadba4ac319
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a62c4a82-e721-4d5f-8a57-103bb3005178"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fa059cf-c584-4c85-947c-cfdfbc41ead1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fa059cf-c584-4c85-947c-cfdfbc41ead1
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fa059cf-c584-4c85-947c-cfdfbc41ead1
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

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-56c890a3-3dce-44cd-a200-a350f52a8bf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56c890a3-3dce-44cd-a200-a350f52a8bf1
Content-Type: application/json

--- request body ---
{"handle":"qa-6e5bd75e0da2","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56c890a3-3dce-44cd-a200-a350f52a8bf1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56c890a3-3dce-44cd-a200-a350f52a8bf1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50b8a17b-66d1-4845-9db4-a028f953cf84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b8a17b-66d1-4845-9db4-a028f953cf84
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50b8a17b-66d1-4845-9db4-a028f953cf84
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9d038c15-2135-4aec-9f0a-99ea58b4bef9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d038c15-2135-4aec-9f0a-99ea58b4bef9
Content-Type: application/json

--- request body ---
{"handle":"qa-d34256dd2c51","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d038c15-2135-4aec-9f0a-99ea58b4bef9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d038c15-2135-4aec-9f0a-99ea58b4bef9"}
```
