# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-0d2aca06-0693-4e8e-b3c2-d6d243ccc91b` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-73289f30-656c-4e5c-91dd-d96512d384c3` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-c11a43a0-4f2a-4cc7-a5b2-5abdeb3d2659` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-164f9c87-8a2f-4ab5-99c2-98561d506f11` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 25 | `qa-75552a33-a081-4eea-928a-60d77460fc82` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-24fb5891-3d5c-4808-b926-2b7f39d443c0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a2e9b713-85b3-4c53-8dbf-214681db3305` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-a0fa408e-5152-45db-833d-bc2c119da6b0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-679d63e4-db3d-4150-8059-9c02b7b286e6` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-0119fec9-7caa-4b0e-9ccd-3b2c43e88db4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0d2aca06-0693-4e8e-b3c2-d6d243ccc91b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d2aca06-0693-4e8e-b3c2-d6d243ccc91b
Content-Type: application/json

--- request body ---
{"handle":"qa-463cf3a4d37e","displayName":"QA 463cf3a4d37e","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d2aca06-0693-4e8e-b3c2-d6d243ccc91b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Location: /v1/accounts/qa-463cf3a4d37e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af5f730e-187e-4db9-bcc8-8a12a18539dd","handle":"qa-463cf3a4d37e","displayName":"QA 463cf3a4d37e","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.660289735Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-73289f30-656c-4e5c-91dd-d96512d384c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73289f30-656c-4e5c-91dd-d96512d384c3
Content-Type: application/json

--- request body ---
{"handle":"qa-2423c93d1ea8","displayName":"QA 2423c93d1ea8","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-73289f30-656c-4e5c-91dd-d96512d384c3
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
Location: /v1/accounts/qa-2423c93d1ea8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d7b47d88-f8e9-43c0-ab2b-82994adb47c1","handle":"qa-2423c93d1ea8","displayName":"QA 2423c93d1ea8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.715283258Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c11a43a0-4f2a-4cc7-a5b2-5abdeb3d2659

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c11a43a0-4f2a-4cc7-a5b2-5abdeb3d2659
Content-Type: application/json

--- request body ---
{"handle":"qa-463cf3a4d37e","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c11a43a0-4f2a-4cc7-a5b2-5abdeb3d2659
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af5f730e-187e-4db9-bcc8-8a12a18539dd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-164f9c87-8a2f-4ab5-99c2-98561d506f11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-164f9c87-8a2f-4ab5-99c2-98561d506f11
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2423c93d1ea8","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-164f9c87-8a2f-4ab5-99c2-98561d506f11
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
Location: /v1/conversations/cnv_043fd15b-4b58-45b2-a91d-aa447c5cecf0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_043fd15b-4b58-45b2-a91d-aa447c5cecf0","subject":"Error contract","status":"open","region":"eu","participants":["qa-463cf3a4d37e","qa-2423c93d1ea8"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.767506729Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_043fd15b-4b58-45b2-a91d-aa447c5cecf0/messages
correlation: qa-75552a33-a081-4eea-928a-60d77460fc82

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 716898b5-2ea8-4ca4-9f87-f4aa37894505
X-Correlation-Id: qa-75552a33-a081-4eea-928a-60d77460fc82
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75552a33-a081-4eea-928a-60d77460fc82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_043fd15b-4b58-45b2-a91d-aa447c5cecf0/messages","correlationId":"qa-75552a33-a081-4eea-928a-60d77460fc82"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-24fb5891-3d5c-4808-b926-2b7f39d443c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24fb5891-3d5c-4808-b926-2b7f39d443c0
Content-Type: application/json

--- request body ---
{"handle":"qa-2423c93d1ea8","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-24fb5891-3d5c-4808-b926-2b7f39d443c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d7b47d88-f8e9-43c0-ab2b-82994adb47c1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a2e9b713-85b3-4c53-8dbf-214681db3305

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2e9b713-85b3-4c53-8dbf-214681db3305
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a2e9b713-85b3-4c53-8dbf-214681db3305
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
correlation: qa-a0fa408e-5152-45db-833d-bc2c119da6b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0fa408e-5152-45db-833d-bc2c119da6b0
Content-Type: application/json

--- request body ---
{"handle":"qa-2423c93d1ea8","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a0fa408e-5152-45db-833d-bc2c119da6b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a0fa408e-5152-45db-833d-bc2c119da6b0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-679d63e4-db3d-4150-8059-9c02b7b286e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-679d63e4-db3d-4150-8059-9c02b7b286e6
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-679d63e4-db3d-4150-8059-9c02b7b286e6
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
correlation: qa-0119fec9-7caa-4b0e-9ccd-3b2c43e88db4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0119fec9-7caa-4b0e-9ccd-3b2c43e88db4
Content-Type: application/json

--- request body ---
{"handle":"qa-463cf3a4d37e","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0119fec9-7caa-4b0e-9ccd-3b2c43e88db4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0119fec9-7caa-4b0e-9ccd-3b2c43e88db4"}
```
