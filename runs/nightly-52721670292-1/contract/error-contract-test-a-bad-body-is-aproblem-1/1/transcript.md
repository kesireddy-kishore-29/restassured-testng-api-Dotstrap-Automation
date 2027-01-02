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
| 1 | `POST /v1/accounts` | 201 | 406 | `qa-975f9ff9-b852-401d-9c03-a5558b2f0897` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-27b54eea-222a-4ccd-a94c-6b8f6c5b6f6c` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-1f2ca6a5-9367-4b43-9780-4604af4e7d01` |
| 4 | `POST /v1/conversations` | 201 | 42 | `qa-3a0c6ac8-9e0e-4157-a6e2-df26cd12c51b` |
| 5 | `POST /v1/auth/token` | 415 | 105 | `qa-e3532aa8-907c-4bb1-822d-154c670a5865` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-8ae6b994-33b7-4126-8b85-cff8b0d18d96` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-186e85c5-997c-46fb-be4b-8dcc68ddc383` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-06abb15b-57e4-40f7-b09e-74a2b77f1577` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-c5b2f768-04fc-4fde-98ab-9f68fe3edefd` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-06f63773-528d-4bf5-92b5-110b852dbeb2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-975f9ff9-b852-401d-9c03-a5558b2f0897

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-975f9ff9-b852-401d-9c03-a5558b2f0897
Content-Type: application/json

--- request body ---
{"handle":"qa-dd0ca81ae227","displayName":"QA dd0ca81ae227","password":"****","region":"eu"}

--- response: 201 in 406 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-975f9ff9-b852-401d-9c03-a5558b2f0897
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-dd0ca81ae227
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c290b1c1-9dc7-4000-a915-4b30dd473bf2","handle":"qa-dd0ca81ae227","displayName":"QA dd0ca81ae227","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.392529030Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-27b54eea-222a-4ccd-a94c-6b8f6c5b6f6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27b54eea-222a-4ccd-a94c-6b8f6c5b6f6c
Content-Type: application/json

--- request body ---
{"handle":"qa-5d873a59093f","displayName":"QA 5d873a59093f","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-27b54eea-222a-4ccd-a94c-6b8f6c5b6f6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-5d873a59093f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b70c55ae-e053-4934-9feb-640dbdb48f97","handle":"qa-5d873a59093f","displayName":"QA 5d873a59093f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.805154609Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1f2ca6a5-9367-4b43-9780-4604af4e7d01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f2ca6a5-9367-4b43-9780-4604af4e7d01
Content-Type: application/json

--- request body ---
{"handle":"qa-dd0ca81ae227","password":"****"}

--- response: 200 in 34 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f2ca6a5-9367-4b43-9780-4604af4e7d01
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c290b1c1-9dc7-4000-a915-4b30dd473bf2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3a0c6ac8-9e0e-4157-a6e2-df26cd12c51b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a0c6ac8-9e0e-4157-a6e2-df26cd12c51b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5d873a59093f","subject":"Error contract","message":"Hi"}

--- response: 201 in 42 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a0c6ac8-9e0e-4157-a6e2-df26cd12c51b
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
Location: /v1/conversations/cnv_50e3aa30-959d-4e7e-ac4d-ca34fd4bcadf
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_50e3aa30-959d-4e7e-ac4d-ca34fd4bcadf","subject":"Error contract","status":"open","region":"eu","participants":["qa-dd0ca81ae227","qa-5d873a59093f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.026363512Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e3532aa8-907c-4bb1-822d-154c670a5865

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3532aa8-907c-4bb1-822d-154c670a5865
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 105 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3532aa8-907c-4bb1-822d-154c670a5865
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-e3532aa8-907c-4bb1-822d-154c670a5865"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8ae6b994-33b7-4126-8b85-cff8b0d18d96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ae6b994-33b7-4126-8b85-cff8b0d18d96
Content-Type: application/json

--- request body ---
{"handle":"qa-5d873a59093f","password":"****"}

--- response: 200 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ae6b994-33b7-4126-8b85-cff8b0d18d96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b70c55ae-e053-4934-9feb-640dbdb48f97"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-186e85c5-997c-46fb-be4b-8dcc68ddc383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-186e85c5-997c-46fb-be4b-8dcc68ddc383
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-186e85c5-997c-46fb-be4b-8dcc68ddc383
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
correlation: qa-06abb15b-57e4-40f7-b09e-74a2b77f1577

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06abb15b-57e4-40f7-b09e-74a2b77f1577
Content-Type: application/json

--- request body ---
{"handle":"qa-5d873a59093f","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06abb15b-57e4-40f7-b09e-74a2b77f1577
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06abb15b-57e4-40f7-b09e-74a2b77f1577"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5b2f768-04fc-4fde-98ab-9f68fe3edefd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5b2f768-04fc-4fde-98ab-9f68fe3edefd
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c5b2f768-04fc-4fde-98ab-9f68fe3edefd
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
correlation: qa-06f63773-528d-4bf5-92b5-110b852dbeb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06f63773-528d-4bf5-92b5-110b852dbeb2
Content-Type: application/json

--- request body ---
{"handle":"qa-dd0ca81ae227","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06f63773-528d-4bf5-92b5-110b852dbeb2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-06f63773-528d-4bf5-92b5-110b852dbeb2"}
```
