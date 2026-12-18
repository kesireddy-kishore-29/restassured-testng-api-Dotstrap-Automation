# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-ad61064b-1029-4931-a0cd-a8114f93b0ab` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-ea88f7d5-593b-4414-87fe-bec9713de9e8` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-7f12624b-6294-4388-811b-20eb0a201244` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-7ecbe665-067e-421f-9942-90ddee0665eb` |
| 5 | `POST /v1/accounts` | 415 | 20 | `qa-7eb5fcf6-0773-4443-bb54-75b5ea489dbc` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-094a8ccc-c69d-4709-9f56-c9dc3f00c909` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-ce708302-0b88-4435-bedb-dbde5cd7b141` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-82c4a29c-83b7-4027-9fb3-27daaa25562d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-55a5b41a-b85f-4a88-a491-dfda954008c2` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-6ce35554-b85c-4fda-ad56-4cd0b9c5a47e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ad61064b-1029-4931-a0cd-a8114f93b0ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad61064b-1029-4931-a0cd-a8114f93b0ab
Content-Type: application/json

--- request body ---
{"handle":"qa-acca1c859fe2","displayName":"QA acca1c859fe2","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad61064b-1029-4931-a0cd-a8114f93b0ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Location: /v1/accounts/qa-acca1c859fe2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0d9cb93a-a3c4-44d3-aa81-0e9c17267f9b","handle":"qa-acca1c859fe2","displayName":"QA acca1c859fe2","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.408042766Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ea88f7d5-593b-4414-87fe-bec9713de9e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea88f7d5-593b-4414-87fe-bec9713de9e8
Content-Type: application/json

--- request body ---
{"handle":"qa-1bb028540e0f","displayName":"QA 1bb028540e0f","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea88f7d5-593b-4414-87fe-bec9713de9e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Location: /v1/accounts/qa-1bb028540e0f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5b9c6b1-a4a4-42f1-86d3-0131b19e44e2","handle":"qa-1bb028540e0f","displayName":"QA 1bb028540e0f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.469439809Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7f12624b-6294-4388-811b-20eb0a201244

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f12624b-6294-4388-811b-20eb0a201244
Content-Type: application/json

--- request body ---
{"handle":"qa-acca1c859fe2","password":"****"}

--- response: 200 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f12624b-6294-4388-811b-20eb0a201244
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0d9cb93a-a3c4-44d3-aa81-0e9c17267f9b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7ecbe665-067e-421f-9942-90ddee0665eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ecbe665-067e-421f-9942-90ddee0665eb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1bb028540e0f","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ecbe665-067e-421f-9942-90ddee0665eb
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
Location: /v1/conversations/cnv_d6af564a-5f5d-4a80-a6c6-380e758a94de
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d6af564a-5f5d-4a80-a6c6-380e758a94de","subject":"Error contract","status":"open","region":"eu","participants":["qa-acca1c859fe2","qa-1bb028540e0f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.579468474Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-7eb5fcf6-0773-4443-bb54-75b5ea489dbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eb5fcf6-0773-4443-bb54-75b5ea489dbc
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7eb5fcf6-0773-4443-bb54-75b5ea489dbc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-7eb5fcf6-0773-4443-bb54-75b5ea489dbc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-094a8ccc-c69d-4709-9f56-c9dc3f00c909

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-094a8ccc-c69d-4709-9f56-c9dc3f00c909
Content-Type: application/json

--- request body ---
{"handle":"qa-1bb028540e0f","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-094a8ccc-c69d-4709-9f56-c9dc3f00c909
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5b9c6b1-a4a4-42f1-86d3-0131b19e44e2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce708302-0b88-4435-bedb-dbde5cd7b141

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce708302-0b88-4435-bedb-dbde5cd7b141
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce708302-0b88-4435-bedb-dbde5cd7b141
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
correlation: qa-82c4a29c-83b7-4027-9fb3-27daaa25562d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82c4a29c-83b7-4027-9fb3-27daaa25562d
Content-Type: application/json

--- request body ---
{"handle":"qa-1bb028540e0f","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-82c4a29c-83b7-4027-9fb3-27daaa25562d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-82c4a29c-83b7-4027-9fb3-27daaa25562d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55a5b41a-b85f-4a88-a491-dfda954008c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55a5b41a-b85f-4a88-a491-dfda954008c2
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-55a5b41a-b85f-4a88-a491-dfda954008c2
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6ce35554-b85c-4fda-ad56-4cd0b9c5a47e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ce35554-b85c-4fda-ad56-4cd0b9c5a47e
Content-Type: application/json

--- request body ---
{"handle":"qa-acca1c859fe2","password":"****"}

--- response: 401 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ce35554-b85c-4fda-ad56-4cd0b9c5a47e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6ce35554-b85c-4fda-ad56-4cd0b9c5a47e"}
```
