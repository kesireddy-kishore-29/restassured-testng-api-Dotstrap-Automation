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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-cd5804d8-aa71-4f4b-bca2-7b06df625550` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-c23566a9-a50a-4e3e-bc5a-956daf8279b7` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-75c5b43f-a2ae-4cb5-91a0-95270015e66a` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-b2d6dc0b-9c20-4133-8851-2888a7ba4fe2` |
| 5 | `POST /v1/accounts` | 415 | 30 | `qa-eb37cea6-b8ce-4c2c-84f6-f1315cccdb08` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-ad584140-255b-4c70-b980-2332cec6d098` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-505af8bd-3e9d-416c-938a-37c58a9b34a7` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-99208e59-1c28-4bf1-888e-47d73c14c3a5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-490699e2-d381-4dd8-9fc0-f35fe3b4e2ca` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-af8ff5f5-39c1-466f-a4dc-7b552bd96cae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd5804d8-aa71-4f4b-bca2-7b06df625550

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd5804d8-aa71-4f4b-bca2-7b06df625550
Content-Type: application/json

--- request body ---
{"handle":"qa-03c6a7f0de44","displayName":"QA 03c6a7f0de44","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd5804d8-aa71-4f4b-bca2-7b06df625550
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Location: /v1/accounts/qa-03c6a7f0de44
X-Served-Region: eu
Content-Length: 181

{"id":"acc_071921c1-035c-4934-990e-1214fdaeb767","handle":"qa-03c6a7f0de44","displayName":"QA 03c6a7f0de44","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.174496655Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c23566a9-a50a-4e3e-bc5a-956daf8279b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c23566a9-a50a-4e3e-bc5a-956daf8279b7
Content-Type: application/json

--- request body ---
{"handle":"qa-54fd6c523a66","displayName":"QA 54fd6c523a66","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c23566a9-a50a-4e3e-bc5a-956daf8279b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Location: /v1/accounts/qa-54fd6c523a66
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5f87eb05-7eed-48a3-b283-57f3f6e7d38d","handle":"qa-54fd6c523a66","displayName":"QA 54fd6c523a66","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.241695778Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-75c5b43f-a2ae-4cb5-91a0-95270015e66a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75c5b43f-a2ae-4cb5-91a0-95270015e66a
Content-Type: application/json

--- request body ---
{"handle":"qa-03c6a7f0de44","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-75c5b43f-a2ae-4cb5-91a0-95270015e66a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_071921c1-035c-4934-990e-1214fdaeb767"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b2d6dc0b-9c20-4133-8851-2888a7ba4fe2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d6dc0b-9c20-4133-8851-2888a7ba4fe2
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-54fd6c523a66","subject":"Error contract","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d6dc0b-9c20-4133-8851-2888a7ba4fe2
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
Location: /v1/conversations/cnv_623227f0-958b-4972-b799-c52268bfd932
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_623227f0-958b-4972-b799-c52268bfd932","subject":"Error contract","status":"open","region":"eu","participants":["qa-03c6a7f0de44","qa-54fd6c523a66"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.386759098Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-eb37cea6-b8ce-4c2c-84f6-f1315cccdb08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb37cea6-b8ce-4c2c-84f6-f1315cccdb08
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb37cea6-b8ce-4c2c-84f6-f1315cccdb08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-eb37cea6-b8ce-4c2c-84f6-f1315cccdb08"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ad584140-255b-4c70-b980-2332cec6d098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad584140-255b-4c70-b980-2332cec6d098
Content-Type: application/json

--- request body ---
{"handle":"qa-54fd6c523a66","password":"****"}

--- response: 200 in 39 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad584140-255b-4c70-b980-2332cec6d098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f87eb05-7eed-48a3-b283-57f3f6e7d38d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-505af8bd-3e9d-416c-938a-37c58a9b34a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-505af8bd-3e9d-416c-938a-37c58a9b34a7
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-505af8bd-3e9d-416c-938a-37c58a9b34a7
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
correlation: qa-99208e59-1c28-4bf1-888e-47d73c14c3a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99208e59-1c28-4bf1-888e-47d73c14c3a5
Content-Type: application/json

--- request body ---
{"handle":"qa-54fd6c523a66","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99208e59-1c28-4bf1-888e-47d73c14c3a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99208e59-1c28-4bf1-888e-47d73c14c3a5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-490699e2-d381-4dd8-9fc0-f35fe3b4e2ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-490699e2-d381-4dd8-9fc0-f35fe3b4e2ca
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-490699e2-d381-4dd8-9fc0-f35fe3b4e2ca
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
correlation: qa-af8ff5f5-39c1-466f-a4dc-7b552bd96cae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af8ff5f5-39c1-466f-a4dc-7b552bd96cae
Content-Type: application/json

--- request body ---
{"handle":"qa-03c6a7f0de44","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af8ff5f5-39c1-466f-a4dc-7b552bd96cae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af8ff5f5-39c1-466f-a4dc-7b552bd96cae"}
```
