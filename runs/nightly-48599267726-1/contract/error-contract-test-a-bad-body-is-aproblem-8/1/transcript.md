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
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-0b608d48-ada8-4f5f-8605-17d5b69d23d5` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-a3db5d55-8fa8-4ea7-84c6-130a84a74fb9` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-232027e3-8c48-4103-b709-8f2b36a962fe` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-92b8a77d-a9d5-46ca-a54f-a731f083004b` |
| 5 | `PATCH /v1/accounts/me` | 422 | 17 | `qa-a86b2e43-b88a-45cb-bf06-2dd4e5c6a725` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-25b9b8c1-3051-4d39-9e80-568150cfb409` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-44e5b57e-b25e-432f-97d1-26cc1c57cd29` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-5311e98c-602a-4716-b5bf-f56df8c26103` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6656188e-df97-4f22-a711-d4861aec161d` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-80d7da20-b753-4384-aa59-8e30bae7a4e2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0b608d48-ada8-4f5f-8605-17d5b69d23d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b608d48-ada8-4f5f-8605-17d5b69d23d5
Content-Type: application/json

--- request body ---
{"handle":"qa-8a1089b6e047","displayName":"QA 8a1089b6e047","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b608d48-ada8-4f5f-8605-17d5b69d23d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Location: /v1/accounts/qa-8a1089b6e047
X-Served-Region: eu
Content-Length: 181

{"id":"acc_718f09fc-fc34-45e3-8b5b-928be733b3a4","handle":"qa-8a1089b6e047","displayName":"QA 8a1089b6e047","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.170660038Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a3db5d55-8fa8-4ea7-84c6-130a84a74fb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3db5d55-8fa8-4ea7-84c6-130a84a74fb9
Content-Type: application/json

--- request body ---
{"handle":"qa-83cc981561da","displayName":"QA 83cc981561da","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3db5d55-8fa8-4ea7-84c6-130a84a74fb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Location: /v1/accounts/qa-83cc981561da
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3d7a971-e1f5-41f4-b198-cbb5316de093","handle":"qa-83cc981561da","displayName":"QA 83cc981561da","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.233221437Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-232027e3-8c48-4103-b709-8f2b36a962fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-232027e3-8c48-4103-b709-8f2b36a962fe
Content-Type: application/json

--- request body ---
{"handle":"qa-8a1089b6e047","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-232027e3-8c48-4103-b709-8f2b36a962fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_718f09fc-fc34-45e3-8b5b-928be733b3a4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-92b8a77d-a9d5-46ca-a54f-a731f083004b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92b8a77d-a9d5-46ca-a54f-a731f083004b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-83cc981561da","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-92b8a77d-a9d5-46ca-a54f-a731f083004b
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
Location: /v1/conversations/cnv_8ca5a5bd-4090-4da2-a014-5babe913d830
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8ca5a5bd-4090-4da2-a014-5babe913d830","subject":"Error contract","status":"open","region":"eu","participants":["qa-8a1089b6e047","qa-83cc981561da"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.329332659Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-a86b2e43-b88a-45cb-bf06-2dd4e5c6a725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a86b2e43-b88a-45cb-bf06-2dd4e5c6a725
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a86b2e43-b88a-45cb-bf06-2dd4e5c6a725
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-a86b2e43-b88a-45cb-bf06-2dd4e5c6a725","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-25b9b8c1-3051-4d39-9e80-568150cfb409

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25b9b8c1-3051-4d39-9e80-568150cfb409
Content-Type: application/json

--- request body ---
{"handle":"qa-83cc981561da","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-25b9b8c1-3051-4d39-9e80-568150cfb409
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3d7a971-e1f5-41f4-b198-cbb5316de093"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44e5b57e-b25e-432f-97d1-26cc1c57cd29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44e5b57e-b25e-432f-97d1-26cc1c57cd29
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44e5b57e-b25e-432f-97d1-26cc1c57cd29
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
correlation: qa-5311e98c-602a-4716-b5bf-f56df8c26103

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5311e98c-602a-4716-b5bf-f56df8c26103
Content-Type: application/json

--- request body ---
{"handle":"qa-83cc981561da","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5311e98c-602a-4716-b5bf-f56df8c26103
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5311e98c-602a-4716-b5bf-f56df8c26103"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6656188e-df97-4f22-a711-d4861aec161d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6656188e-df97-4f22-a711-d4861aec161d
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6656188e-df97-4f22-a711-d4861aec161d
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
correlation: qa-80d7da20-b753-4384-aa59-8e30bae7a4e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80d7da20-b753-4384-aa59-8e30bae7a4e2
Content-Type: application/json

--- request body ---
{"handle":"qa-8a1089b6e047","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80d7da20-b753-4384-aa59-8e30bae7a4e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80d7da20-b753-4384-aa59-8e30bae7a4e2"}
```
