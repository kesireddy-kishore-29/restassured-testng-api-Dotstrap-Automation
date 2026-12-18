# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-54649e68-b71b-4d69-a46a-a9f797a92846` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-90ff59d0-9d81-4807-a952-075a191fde9a` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-3bacdbb2-65eb-4bfe-9418-95f65d3e4f95` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-f0ab5343-90ae-45be-916f-c20e1c8f2e77` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 27 | `qa-31782c55-e202-4d78-a686-017960a0cddc` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-9ed8c3dc-e991-4e2e-bad7-50c68420cc13` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-71e3c6ad-edcb-49a8-acdb-a3929735b2ea` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-788b62fa-0c71-48e9-9d97-a2c2bbdcdc32` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-a0cd16ec-f891-434a-a6ce-923c5ecfeaf4` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-19a39bb0-1b64-418f-8052-c8902b8d2b3c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-54649e68-b71b-4d69-a46a-a9f797a92846

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54649e68-b71b-4d69-a46a-a9f797a92846
Content-Type: application/json

--- request body ---
{"handle":"qa-3be547acc7fd","displayName":"QA 3be547acc7fd","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-54649e68-b71b-4d69-a46a-a9f797a92846
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Location: /v1/accounts/qa-3be547acc7fd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a9ed4bb-5c32-4ca2-b044-cf1362393015","handle":"qa-3be547acc7fd","displayName":"QA 3be547acc7fd","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.948967308Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-90ff59d0-9d81-4807-a952-075a191fde9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90ff59d0-9d81-4807-a952-075a191fde9a
Content-Type: application/json

--- request body ---
{"handle":"qa-7e5ab8680663","displayName":"QA 7e5ab8680663","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-90ff59d0-9d81-4807-a952-075a191fde9a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 6
Location: /v1/accounts/qa-7e5ab8680663
X-Served-Region: eu
Content-Length: 181

{"id":"acc_120e66b1-449b-407d-8b92-1bd19fb429fe","handle":"qa-7e5ab8680663","displayName":"QA 7e5ab8680663","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.999810251Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3bacdbb2-65eb-4bfe-9418-95f65d3e4f95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bacdbb2-65eb-4bfe-9418-95f65d3e4f95
Content-Type: application/json

--- request body ---
{"handle":"qa-3be547acc7fd","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bacdbb2-65eb-4bfe-9418-95f65d3e4f95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a9ed4bb-5c32-4ca2-b044-cf1362393015"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f0ab5343-90ae-45be-916f-c20e1c8f2e77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0ab5343-90ae-45be-916f-c20e1c8f2e77
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7e5ab8680663","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0ab5343-90ae-45be-916f-c20e1c8f2e77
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
Location: /v1/conversations/cnv_fc304197-3e75-4a9f-898d-217156453f3a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fc304197-3e75-4a9f-898d-217156453f3a","subject":"Error contract","status":"open","region":"eu","participants":["qa-3be547acc7fd","qa-7e5ab8680663"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.094303174Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_fc304197-3e75-4a9f-898d-217156453f3a/messages
correlation: qa-31782c55-e202-4d78-a686-017960a0cddc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31782c55-e202-4d78-a686-017960a0cddc
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 27 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31782c55-e202-4d78-a686-017960a0cddc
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_fc304197-3e75-4a9f-898d-217156453f3a/messages","correlationId":"qa-31782c55-e202-4d78-a686-017960a0cddc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9ed8c3dc-e991-4e2e-bad7-50c68420cc13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ed8c3dc-e991-4e2e-bad7-50c68420cc13
Content-Type: application/json

--- request body ---
{"handle":"qa-7e5ab8680663","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ed8c3dc-e991-4e2e-bad7-50c68420cc13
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_120e66b1-449b-407d-8b92-1bd19fb429fe"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-71e3c6ad-edcb-49a8-acdb-a3929735b2ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71e3c6ad-edcb-49a8-acdb-a3929735b2ea
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-71e3c6ad-edcb-49a8-acdb-a3929735b2ea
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
correlation: qa-788b62fa-0c71-48e9-9d97-a2c2bbdcdc32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-788b62fa-0c71-48e9-9d97-a2c2bbdcdc32
Content-Type: application/json

--- request body ---
{"handle":"qa-7e5ab8680663","password":"****"}

--- response: 401 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-788b62fa-0c71-48e9-9d97-a2c2bbdcdc32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-788b62fa-0c71-48e9-9d97-a2c2bbdcdc32"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0cd16ec-f891-434a-a6ce-923c5ecfeaf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0cd16ec-f891-434a-a6ce-923c5ecfeaf4
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0cd16ec-f891-434a-a6ce-923c5ecfeaf4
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
correlation: qa-19a39bb0-1b64-418f-8052-c8902b8d2b3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19a39bb0-1b64-418f-8052-c8902b8d2b3c
Content-Type: application/json

--- request body ---
{"handle":"qa-3be547acc7fd","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19a39bb0-1b64-418f-8052-c8902b8d2b3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19a39bb0-1b64-418f-8052-c8902b8d2b3c"}
```
