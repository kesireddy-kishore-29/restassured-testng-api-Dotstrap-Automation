# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-2fa88660-9177-4d19-b78b-d8e9cd87788a` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-3d895023-7096-4d03-9f7b-b34a30d17c59` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-fffe28f0-7c7b-4cac-aabc-a41444ca98a3` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-f93cf595-b17a-40e6-ba79-002197334cde` |
| 5 | `POST /v1/credits/purchases` | 422 | 29 | `qa-8bb0a667-3fb6-4e42-8758-dcebadd50778` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-31c7c4fe-a4b7-44d7-b7cd-aaf511c5a2cf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-bf82e7e0-8c38-4250-9663-0983dd04a5d0` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-160b91f7-4d39-4122-8d2f-4fcbb402e330` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c76ebc20-be69-46e2-b7b4-a59dc3d41706` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-a25e4335-6017-468f-877d-1bd12e451aca` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2fa88660-9177-4d19-b78b-d8e9cd87788a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fa88660-9177-4d19-b78b-d8e9cd87788a
Content-Type: application/json

--- request body ---
{"handle":"qa-71cfadf565eb","displayName":"QA 71cfadf565eb","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fa88660-9177-4d19-b78b-d8e9cd87788a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 7
Location: /v1/accounts/qa-71cfadf565eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9738adcc-ef70-43ed-ad01-51ed8bae1aaf","handle":"qa-71cfadf565eb","displayName":"QA 71cfadf565eb","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.440345936Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3d895023-7096-4d03-9f7b-b34a30d17c59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d895023-7096-4d03-9f7b-b34a30d17c59
Content-Type: application/json

--- request body ---
{"handle":"qa-d05b506599f2","displayName":"QA d05b506599f2","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d895023-7096-4d03-9f7b-b34a30d17c59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 7
Location: /v1/accounts/qa-d05b506599f2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a2c1090-625d-42b9-846e-0168d402dbb4","handle":"qa-d05b506599f2","displayName":"QA d05b506599f2","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.469064423Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fffe28f0-7c7b-4cac-aabc-a41444ca98a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fffe28f0-7c7b-4cac-aabc-a41444ca98a3
Content-Type: application/json

--- request body ---
{"handle":"qa-71cfadf565eb","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-fffe28f0-7c7b-4cac-aabc-a41444ca98a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9738adcc-ef70-43ed-ad01-51ed8bae1aaf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f93cf595-b17a-40e6-ba79-002197334cde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93cf595-b17a-40e6-ba79-002197334cde
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d05b506599f2","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f93cf595-b17a-40e6-ba79-002197334cde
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
Location: /v1/conversations/cnv_f4c382e3-c013-4d8b-9e88-8dc91f137928
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f4c382e3-c013-4d8b-9e88-8dc91f137928","subject":"Error contract","status":"open","region":"eu","participants":["qa-71cfadf565eb","qa-d05b506599f2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.527050963Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8bb0a667-3fb6-4e42-8758-dcebadd50778

--- request headers ---
Accept: application/json
Idempotency-Key: qa-98531c3cd89948d5b2e2707df316466d
X-Correlation-Id: qa-8bb0a667-3fb6-4e42-8758-dcebadd50778
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8bb0a667-3fb6-4e42-8758-dcebadd50778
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-8bb0a667-3fb6-4e42-8758-dcebadd50778","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-31c7c4fe-a4b7-44d7-b7cd-aaf511c5a2cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31c7c4fe-a4b7-44d7-b7cd-aaf511c5a2cf
Content-Type: application/json

--- request body ---
{"handle":"qa-d05b506599f2","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-31c7c4fe-a4b7-44d7-b7cd-aaf511c5a2cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a2c1090-625d-42b9-846e-0168d402dbb4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf82e7e0-8c38-4250-9663-0983dd04a5d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf82e7e0-8c38-4250-9663-0983dd04a5d0
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf82e7e0-8c38-4250-9663-0983dd04a5d0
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
correlation: qa-160b91f7-4d39-4122-8d2f-4fcbb402e330

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-160b91f7-4d39-4122-8d2f-4fcbb402e330
Content-Type: application/json

--- request body ---
{"handle":"qa-d05b506599f2","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-160b91f7-4d39-4122-8d2f-4fcbb402e330
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-160b91f7-4d39-4122-8d2f-4fcbb402e330"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c76ebc20-be69-46e2-b7b4-a59dc3d41706

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c76ebc20-be69-46e2-b7b4-a59dc3d41706
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c76ebc20-be69-46e2-b7b4-a59dc3d41706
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
correlation: qa-a25e4335-6017-468f-877d-1bd12e451aca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a25e4335-6017-468f-877d-1bd12e451aca
Content-Type: application/json

--- request body ---
{"handle":"qa-71cfadf565eb","password":"****"}

--- response: 401 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a25e4335-6017-468f-877d-1bd12e451aca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a25e4335-6017-468f-877d-1bd12e451aca"}
```
