# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-2e32d488-eb60-4fc9-874c-a4fbadbb4c67` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-bc938e3b-79f2-49c3-82fb-2b78b8b5dddd` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-b94e382e-0698-414e-a476-cc87d6abeafe` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-b2afa765-21d4-471c-bfb9-afbd47b09e85` |
| 5 | `POST /v1/conversations` | 422 | 22 | `qa-9a03cda0-c0b7-47ac-9827-a6ecf2e969b3` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-d688c30b-1c9c-40e4-aa72-c6b54b870af0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a2e7aeb6-510a-47bc-9fde-5d19a53d5ecb` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-91d7cb8f-4e3e-428e-a5d0-838f0e800961` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-17c2a5f6-2289-44d9-92b5-afbb48265382` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-4c47938a-6282-4991-9ed5-a19fd505f06e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2e32d488-eb60-4fc9-874c-a4fbadbb4c67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e32d488-eb60-4fc9-874c-a4fbadbb4c67
Content-Type: application/json

--- request body ---
{"handle":"qa-dbbfc0a3cd76","displayName":"QA dbbfc0a3cd76","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e32d488-eb60-4fc9-874c-a4fbadbb4c67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Location: /v1/accounts/qa-dbbfc0a3cd76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_577081ac-4550-4b81-9d8b-81290e2199f9","handle":"qa-dbbfc0a3cd76","displayName":"QA dbbfc0a3cd76","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.872411366Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bc938e3b-79f2-49c3-82fb-2b78b8b5dddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc938e3b-79f2-49c3-82fb-2b78b8b5dddd
Content-Type: application/json

--- request body ---
{"handle":"qa-2107824e6fcc","displayName":"QA 2107824e6fcc","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc938e3b-79f2-49c3-82fb-2b78b8b5dddd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Location: /v1/accounts/qa-2107824e6fcc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ddcb2e3b-062f-47a7-9ed8-0ef53fa1e5bb","handle":"qa-2107824e6fcc","displayName":"QA 2107824e6fcc","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.891597411Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b94e382e-0698-414e-a476-cc87d6abeafe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b94e382e-0698-414e-a476-cc87d6abeafe
Content-Type: application/json

--- request body ---
{"handle":"qa-dbbfc0a3cd76","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b94e382e-0698-414e-a476-cc87d6abeafe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_577081ac-4550-4b81-9d8b-81290e2199f9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b2afa765-21d4-471c-bfb9-afbd47b09e85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2afa765-21d4-471c-bfb9-afbd47b09e85
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2107824e6fcc","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2afa765-21d4-471c-bfb9-afbd47b09e85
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
Location: /v1/conversations/cnv_aac90c3e-bb7b-4cb8-9f0e-edfb586b6478
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_aac90c3e-bb7b-4cb8-9f0e-edfb586b6478","subject":"Error contract","status":"open","region":"eu","participants":["qa-dbbfc0a3cd76","qa-2107824e6fcc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.958684531Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-9a03cda0-c0b7-47ac-9827-a6ecf2e969b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a03cda0-c0b7-47ac-9827-a6ecf2e969b3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2107824e6fcc","subject":" ","message":"Hi"}

--- response: 422 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a03cda0-c0b7-47ac-9827-a6ecf2e969b3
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-9a03cda0-c0b7-47ac-9827-a6ecf2e969b3","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d688c30b-1c9c-40e4-aa72-c6b54b870af0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d688c30b-1c9c-40e4-aa72-c6b54b870af0
Content-Type: application/json

--- request body ---
{"handle":"qa-2107824e6fcc","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d688c30b-1c9c-40e4-aa72-c6b54b870af0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ddcb2e3b-062f-47a7-9ed8-0ef53fa1e5bb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2e7aeb6-510a-47bc-9fde-5d19a53d5ecb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2e7aeb6-510a-47bc-9fde-5d19a53d5ecb
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2e7aeb6-510a-47bc-9fde-5d19a53d5ecb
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
correlation: qa-91d7cb8f-4e3e-428e-a5d0-838f0e800961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91d7cb8f-4e3e-428e-a5d0-838f0e800961
Content-Type: application/json

--- request body ---
{"handle":"qa-2107824e6fcc","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91d7cb8f-4e3e-428e-a5d0-838f0e800961
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91d7cb8f-4e3e-428e-a5d0-838f0e800961"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-17c2a5f6-2289-44d9-92b5-afbb48265382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c2a5f6-2289-44d9-92b5-afbb48265382
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-17c2a5f6-2289-44d9-92b5-afbb48265382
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
correlation: qa-4c47938a-6282-4991-9ed5-a19fd505f06e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c47938a-6282-4991-9ed5-a19fd505f06e
Content-Type: application/json

--- request body ---
{"handle":"qa-dbbfc0a3cd76","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c47938a-6282-4991-9ed5-a19fd505f06e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c47938a-6282-4991-9ed5-a19fd505f06e"}
```
