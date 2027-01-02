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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-c5e4263d-0ece-4992-9d28-5da7a6263ebd` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-6fdd2bf6-30b8-4108-a990-c859579a0c90` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-9e77f939-defd-46c6-9c3a-3553cc75a9bb` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-78ca1085-45dc-4068-b80d-e6e1e7ec3cc2` |
| 5 | `POST /v1/conversations` | 422 | 16 | `qa-e3cc5d10-3c73-4a83-8efc-5d8b029519df` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-655f1a5b-cc59-45fa-851b-fda1532cf9fd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-af6ad5f7-9d9c-43e8-900f-0f1bb5902081` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-3fae3a9c-762e-46a9-8a7a-4379eeadd935` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-c0d1ded2-e51e-4dd6-a475-0c024f2e3e2e` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-0c910568-5b04-4b53-ac61-33ecc82d0a72` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c5e4263d-0ece-4992-9d28-5da7a6263ebd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5e4263d-0ece-4992-9d28-5da7a6263ebd
Content-Type: application/json

--- request body ---
{"handle":"qa-173eca1d262c","displayName":"QA 173eca1d262c","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5e4263d-0ece-4992-9d28-5da7a6263ebd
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
Location: /v1/accounts/qa-173eca1d262c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fbde14b9-d3c8-4815-b888-bd3aa64f3917","handle":"qa-173eca1d262c","displayName":"QA 173eca1d262c","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.707206255Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6fdd2bf6-30b8-4108-a990-c859579a0c90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fdd2bf6-30b8-4108-a990-c859579a0c90
Content-Type: application/json

--- request body ---
{"handle":"qa-ec859485d57a","displayName":"QA ec859485d57a","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fdd2bf6-30b8-4108-a990-c859579a0c90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Location: /v1/accounts/qa-ec859485d57a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b573a9ec-386e-40a2-8f1d-13bc3f59ea3e","handle":"qa-ec859485d57a","displayName":"QA ec859485d57a","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.765293348Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9e77f939-defd-46c6-9c3a-3553cc75a9bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e77f939-defd-46c6-9c3a-3553cc75a9bb
Content-Type: application/json

--- request body ---
{"handle":"qa-173eca1d262c","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e77f939-defd-46c6-9c3a-3553cc75a9bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fbde14b9-d3c8-4815-b888-bd3aa64f3917"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-78ca1085-45dc-4068-b80d-e6e1e7ec3cc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78ca1085-45dc-4068-b80d-e6e1e7ec3cc2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ec859485d57a","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-78ca1085-45dc-4068-b80d-e6e1e7ec3cc2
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
Location: /v1/conversations/cnv_69c82596-18e4-4f52-8b52-ff1d5c759fe4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_69c82596-18e4-4f52-8b52-ff1d5c759fe4","subject":"Error contract","status":"open","region":"eu","participants":["qa-173eca1d262c","qa-ec859485d57a"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.869383326Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-e3cc5d10-3c73-4a83-8efc-5d8b029519df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3cc5d10-3c73-4a83-8efc-5d8b029519df
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ec859485d57a","subject":" ","message":"Hi"}

--- response: 422 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3cc5d10-3c73-4a83-8efc-5d8b029519df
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-e3cc5d10-3c73-4a83-8efc-5d8b029519df","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-655f1a5b-cc59-45fa-851b-fda1532cf9fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-655f1a5b-cc59-45fa-851b-fda1532cf9fd
Content-Type: application/json

--- request body ---
{"handle":"qa-ec859485d57a","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-655f1a5b-cc59-45fa-851b-fda1532cf9fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b573a9ec-386e-40a2-8f1d-13bc3f59ea3e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af6ad5f7-9d9c-43e8-900f-0f1bb5902081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af6ad5f7-9d9c-43e8-900f-0f1bb5902081
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af6ad5f7-9d9c-43e8-900f-0f1bb5902081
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
correlation: qa-3fae3a9c-762e-46a9-8a7a-4379eeadd935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fae3a9c-762e-46a9-8a7a-4379eeadd935
Content-Type: application/json

--- request body ---
{"handle":"qa-ec859485d57a","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3fae3a9c-762e-46a9-8a7a-4379eeadd935
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3fae3a9c-762e-46a9-8a7a-4379eeadd935"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c0d1ded2-e51e-4dd6-a475-0c024f2e3e2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0d1ded2-e51e-4dd6-a475-0c024f2e3e2e
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c0d1ded2-e51e-4dd6-a475-0c024f2e3e2e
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
correlation: qa-0c910568-5b04-4b53-ac61-33ecc82d0a72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c910568-5b04-4b53-ac61-33ecc82d0a72
Content-Type: application/json

--- request body ---
{"handle":"qa-173eca1d262c","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c910568-5b04-4b53-ac61-33ecc82d0a72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c910568-5b04-4b53-ac61-33ecc82d0a72"}
```
