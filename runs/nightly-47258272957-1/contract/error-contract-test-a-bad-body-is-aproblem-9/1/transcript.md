# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 83 | `qa-ff388984-f0e1-41be-ab31-3fc5e5d26cb2` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-ffa08c35-e52e-4222-b8c1-53290423f066` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-1beb6c0d-6fe1-4529-9084-d03b93383260` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-31e1e92b-200d-4213-bea6-41c8a0f8ff23` |
| 5 | `POST /v1/conversations` | 400 | 12 | `qa-43b756b4-8db9-4e56-8da7-45fc6317baa7` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-a73683f7-3194-4140-af26-3b2aef5c3a21` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-212dc05a-d8a3-44fa-b13d-2c5a7523f33c` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-d58f4d9f-ee53-481b-8f38-8f6f87451564` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-7de11208-f2e3-43dd-b069-3b5d62e81998` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-2d667494-0cfe-48c3-9fe3-2da873e18778` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ff388984-f0e1-41be-ab31-3fc5e5d26cb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff388984-f0e1-41be-ab31-3fc5e5d26cb2
Content-Type: application/json

--- request body ---
{"handle":"qa-d37e847089d2","displayName":"QA d37e847089d2","password":"****","region":"eu"}

--- response: 201 in 83 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff388984-f0e1-41be-ab31-3fc5e5d26cb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Location: /v1/accounts/qa-d37e847089d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_42bb50d3-6a8c-46d9-a7b5-26e58d4852c4","handle":"qa-d37e847089d2","displayName":"QA d37e847089d2","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.399420049Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ffa08c35-e52e-4222-b8c1-53290423f066

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffa08c35-e52e-4222-b8c1-53290423f066
Content-Type: application/json

--- request body ---
{"handle":"qa-359cdb9bec7b","displayName":"QA 359cdb9bec7b","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffa08c35-e52e-4222-b8c1-53290423f066
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 6
Location: /v1/accounts/qa-359cdb9bec7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a38ee41-021f-41fa-9d1d-93e3f9d9b1fc","handle":"qa-359cdb9bec7b","displayName":"QA 359cdb9bec7b","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.454745516Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1beb6c0d-6fe1-4529-9084-d03b93383260

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1beb6c0d-6fe1-4529-9084-d03b93383260
Content-Type: application/json

--- request body ---
{"handle":"qa-d37e847089d2","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1beb6c0d-6fe1-4529-9084-d03b93383260
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_42bb50d3-6a8c-46d9-a7b5-26e58d4852c4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-31e1e92b-200d-4213-bea6-41c8a0f8ff23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31e1e92b-200d-4213-bea6-41c8a0f8ff23
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-359cdb9bec7b","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-31e1e92b-200d-4213-bea6-41c8a0f8ff23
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
Location: /v1/conversations/cnv_fdd19698-82c9-4dc0-a683-2f0b2e6bad6e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fdd19698-82c9-4dc0-a683-2f0b2e6bad6e","subject":"Error contract","status":"open","region":"eu","participants":["qa-d37e847089d2","qa-359cdb9bec7b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.531702476Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-43b756b4-8db9-4e56-8da7-45fc6317baa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43b756b4-8db9-4e56-8da7-45fc6317baa7
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43b756b4-8db9-4e56-8da7-45fc6317baa7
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-43b756b4-8db9-4e56-8da7-45fc6317baa7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a73683f7-3194-4140-af26-3b2aef5c3a21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a73683f7-3194-4140-af26-3b2aef5c3a21
Content-Type: application/json

--- request body ---
{"handle":"qa-359cdb9bec7b","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a73683f7-3194-4140-af26-3b2aef5c3a21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a38ee41-021f-41fa-9d1d-93e3f9d9b1fc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-212dc05a-d8a3-44fa-b13d-2c5a7523f33c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-212dc05a-d8a3-44fa-b13d-2c5a7523f33c
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-212dc05a-d8a3-44fa-b13d-2c5a7523f33c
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
correlation: qa-d58f4d9f-ee53-481b-8f38-8f6f87451564

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d58f4d9f-ee53-481b-8f38-8f6f87451564
Content-Type: application/json

--- request body ---
{"handle":"qa-359cdb9bec7b","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d58f4d9f-ee53-481b-8f38-8f6f87451564
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d58f4d9f-ee53-481b-8f38-8f6f87451564"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7de11208-f2e3-43dd-b069-3b5d62e81998

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7de11208-f2e3-43dd-b069-3b5d62e81998
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7de11208-f2e3-43dd-b069-3b5d62e81998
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
correlation: qa-2d667494-0cfe-48c3-9fe3-2da873e18778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d667494-0cfe-48c3-9fe3-2da873e18778
Content-Type: application/json

--- request body ---
{"handle":"qa-d37e847089d2","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d667494-0cfe-48c3-9fe3-2da873e18778
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d667494-0cfe-48c3-9fe3-2da873e18778"}
```
