# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-8291ae2d-4d8a-4ff5-be7a-3c198a65e1a8` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-32c21920-c265-4498-b3a4-0bf953c03504` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-b581d016-0851-4ca1-834d-6513bd1caa2c` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-c5a12f56-dc47-443c-b795-781c4cbcac37` |
| 5 | `POST /v1/credits/purchases` | 400 | 25 | `qa-ba77520c-7e5e-41ec-9e98-c95fefdd16ca` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-06addebe-8d1e-493b-a3ae-b1ffb3f8e82c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-75f9cb6d-d771-465f-a797-7fbb72ff7710` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-ab8e5f8e-08c6-4ee9-bc82-2f18e2becc7a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f47d4cf6-2514-4884-bfbd-e6effce3a4aa` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-3e1ed765-3251-4c16-bb29-5384745cb61e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8291ae2d-4d8a-4ff5-be7a-3c198a65e1a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8291ae2d-4d8a-4ff5-be7a-3c198a65e1a8
Content-Type: application/json

--- request body ---
{"handle":"qa-376d97b1d75a","displayName":"QA 376d97b1d75a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-8291ae2d-4d8a-4ff5-be7a-3c198a65e1a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Location: /v1/accounts/qa-376d97b1d75a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2816bf9c-f301-4eeb-acff-f3cc31b46cc4","handle":"qa-376d97b1d75a","displayName":"QA 376d97b1d75a","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.735050379Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-32c21920-c265-4498-b3a4-0bf953c03504

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32c21920-c265-4498-b3a4-0bf953c03504
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b7f158127e","displayName":"QA d7b7f158127e","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-32c21920-c265-4498-b3a4-0bf953c03504
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Location: /v1/accounts/qa-d7b7f158127e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_47a3478c-1ea8-455a-8324-7169daf847ce","handle":"qa-d7b7f158127e","displayName":"QA d7b7f158127e","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.765647020Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b581d016-0851-4ca1-834d-6513bd1caa2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b581d016-0851-4ca1-834d-6513bd1caa2c
Content-Type: application/json

--- request body ---
{"handle":"qa-376d97b1d75a","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b581d016-0851-4ca1-834d-6513bd1caa2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2816bf9c-f301-4eeb-acff-f3cc31b46cc4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c5a12f56-dc47-443c-b795-781c4cbcac37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5a12f56-dc47-443c-b795-781c4cbcac37
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d7b7f158127e","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5a12f56-dc47-443c-b795-781c4cbcac37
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
Location: /v1/conversations/cnv_0a851524-a59f-4ab4-8cc3-6204738986ab
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0a851524-a59f-4ab4-8cc3-6204738986ab","subject":"Error contract","status":"open","region":"eu","participants":["qa-376d97b1d75a","qa-d7b7f158127e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.839094011Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ba77520c-7e5e-41ec-9e98-c95fefdd16ca

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1faec1e623b246039256395011b181d7
X-Correlation-Id: qa-ba77520c-7e5e-41ec-9e98-c95fefdd16ca
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba77520c-7e5e-41ec-9e98-c95fefdd16ca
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-ba77520c-7e5e-41ec-9e98-c95fefdd16ca"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-06addebe-8d1e-493b-a3ae-b1ffb3f8e82c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06addebe-8d1e-493b-a3ae-b1ffb3f8e82c
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b7f158127e","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-06addebe-8d1e-493b-a3ae-b1ffb3f8e82c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_47a3478c-1ea8-455a-8324-7169daf847ce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75f9cb6d-d771-465f-a797-7fbb72ff7710

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75f9cb6d-d771-465f-a797-7fbb72ff7710
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75f9cb6d-d771-465f-a797-7fbb72ff7710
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
correlation: qa-ab8e5f8e-08c6-4ee9-bc82-2f18e2becc7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab8e5f8e-08c6-4ee9-bc82-2f18e2becc7a
Content-Type: application/json

--- request body ---
{"handle":"qa-d7b7f158127e","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ab8e5f8e-08c6-4ee9-bc82-2f18e2becc7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ab8e5f8e-08c6-4ee9-bc82-2f18e2becc7a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f47d4cf6-2514-4884-bfbd-e6effce3a4aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f47d4cf6-2514-4884-bfbd-e6effce3a4aa
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f47d4cf6-2514-4884-bfbd-e6effce3a4aa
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
correlation: qa-3e1ed765-3251-4c16-bb29-5384745cb61e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e1ed765-3251-4c16-bb29-5384745cb61e
Content-Type: application/json

--- request body ---
{"handle":"qa-376d97b1d75a","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e1ed765-3251-4c16-bb29-5384745cb61e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3e1ed765-3251-4c16-bb29-5384745cb61e"}
```
