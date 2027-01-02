# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 587 | `qa-11d5e9ec-42f3-442f-86cf-e8857ddd6d02` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-9ecdd316-288d-4e42-9aff-2238e43b2668` |
| 3 | `POST /v1/auth/token` | 200 | 79 | `qa-310c4900-7770-41f5-ae86-37c409b60e11` |
| 4 | `POST /v1/conversations` | 201 | 77 | `qa-b23a11dd-5396-447b-a0dd-88af5347e737` |
| 5 | `POST /v1/auth/token` | 415 | 38 | `qa-c204137c-7f31-4272-aeb2-272dbfe08edf` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-423d3a24-8123-430a-8131-21ad7bd52653` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-85103656-85f9-483d-85b1-e9228e97fb30` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-9c792a01-96eb-4e2f-9c68-cdf18f2fa96b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-86793e68-77dc-4618-a863-e83bcafd5778` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-b44b81a7-ab82-4ddf-bdad-8c13c64dc37f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-11d5e9ec-42f3-442f-86cf-e8857ddd6d02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11d5e9ec-42f3-442f-86cf-e8857ddd6d02
Content-Type: application/json

--- request body ---
{"handle":"qa-f5a196fd3b7b","displayName":"QA f5a196fd3b7b","password":"****","region":"eu"}

--- response: 201 in 587 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-11d5e9ec-42f3-442f-86cf-e8857ddd6d02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-f5a196fd3b7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5c63a33c-0571-4454-8d2c-d32e8410c3fd","handle":"qa-f5a196fd3b7b","displayName":"QA f5a196fd3b7b","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.107261072Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9ecdd316-288d-4e42-9aff-2238e43b2668

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ecdd316-288d-4e42-9aff-2238e43b2668
Content-Type: application/json

--- request body ---
{"handle":"qa-26566ebb4838","displayName":"QA 26566ebb4838","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ecdd316-288d-4e42-9aff-2238e43b2668
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-26566ebb4838
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b7649b64-5946-4bc6-974f-a5d41096ab7a","handle":"qa-26566ebb4838","displayName":"QA 26566ebb4838","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.674762509Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-310c4900-7770-41f5-ae86-37c409b60e11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-310c4900-7770-41f5-ae86-37c409b60e11
Content-Type: application/json

--- request body ---
{"handle":"qa-f5a196fd3b7b","password":"****"}

--- response: 200 in 79 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-310c4900-7770-41f5-ae86-37c409b60e11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5c63a33c-0571-4454-8d2c-d32e8410c3fd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b23a11dd-5396-447b-a0dd-88af5347e737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b23a11dd-5396-447b-a0dd-88af5347e737
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-26566ebb4838","subject":"Error contract","message":"Hi"}

--- response: 201 in 77 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b23a11dd-5396-447b-a0dd-88af5347e737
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
Location: /v1/conversations/cnv_51838a5b-c33c-4d48-aee5-4024b964f3e5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_51838a5b-c33c-4d48-aee5-4024b964f3e5","subject":"Error contract","status":"open","region":"eu","participants":["qa-f5a196fd3b7b","qa-26566ebb4838"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.880459077Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c204137c-7f31-4272-aeb2-272dbfe08edf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c204137c-7f31-4272-aeb2-272dbfe08edf
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 38 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c204137c-7f31-4272-aeb2-272dbfe08edf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-c204137c-7f31-4272-aeb2-272dbfe08edf"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-423d3a24-8123-430a-8131-21ad7bd52653

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-423d3a24-8123-430a-8131-21ad7bd52653
Content-Type: application/json

--- request body ---
{"handle":"qa-26566ebb4838","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-423d3a24-8123-430a-8131-21ad7bd52653
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b7649b64-5946-4bc6-974f-a5d41096ab7a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-85103656-85f9-483d-85b1-e9228e97fb30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85103656-85f9-483d-85b1-e9228e97fb30
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-85103656-85f9-483d-85b1-e9228e97fb30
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
correlation: qa-9c792a01-96eb-4e2f-9c68-cdf18f2fa96b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c792a01-96eb-4e2f-9c68-cdf18f2fa96b
Content-Type: application/json

--- request body ---
{"handle":"qa-26566ebb4838","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c792a01-96eb-4e2f-9c68-cdf18f2fa96b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c792a01-96eb-4e2f-9c68-cdf18f2fa96b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-86793e68-77dc-4618-a863-e83bcafd5778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86793e68-77dc-4618-a863-e83bcafd5778
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-86793e68-77dc-4618-a863-e83bcafd5778
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-b44b81a7-ab82-4ddf-bdad-8c13c64dc37f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b44b81a7-ab82-4ddf-bdad-8c13c64dc37f
Content-Type: application/json

--- request body ---
{"handle":"qa-f5a196fd3b7b","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b44b81a7-ab82-4ddf-bdad-8c13c64dc37f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b44b81a7-ab82-4ddf-bdad-8c13c64dc37f"}
```
