# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-4291fa60-6105-4142-b4f2-cbbf7a98ebe9` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-75d55357-54ba-4505-9943-5007acb1f1b8` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-8637a1e8-3eb4-4aef-8bf0-b2eb6e971be6` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-861c3590-b1bc-42f0-b545-1eb50dfc47b9` |
| 5 | `POST /v1/conversations` | 415 | 22 | `qa-968dea36-896b-4e7c-8a98-4bc447639586` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-3157e97b-f1e4-4c68-90c8-3218cbd80968` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-b59bd8ec-acfc-4297-b980-dd5dce051e0a` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-26573db2-96de-4add-8be6-b72b69f0d2b6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-01fdb5b9-9b2c-4251-b8f5-dddd4ce669cf` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-656778bb-e273-4a5f-8af2-df9fedb1af4f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4291fa60-6105-4142-b4f2-cbbf7a98ebe9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4291fa60-6105-4142-b4f2-cbbf7a98ebe9
Content-Type: application/json

--- request body ---
{"handle":"qa-78e4d0f6ccab","displayName":"QA 78e4d0f6ccab","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-4291fa60-6105-4142-b4f2-cbbf7a98ebe9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Location: /v1/accounts/qa-78e4d0f6ccab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_53808500-9fd1-43a2-8c53-8f221726a805","handle":"qa-78e4d0f6ccab","displayName":"QA 78e4d0f6ccab","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.646929302Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-75d55357-54ba-4505-9943-5007acb1f1b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75d55357-54ba-4505-9943-5007acb1f1b8
Content-Type: application/json

--- request body ---
{"handle":"qa-de60a73d6e37","displayName":"QA de60a73d6e37","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-75d55357-54ba-4505-9943-5007acb1f1b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Location: /v1/accounts/qa-de60a73d6e37
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ec1e7cf2-d01c-4cf1-a724-7e8d776e0e97","handle":"qa-de60a73d6e37","displayName":"QA de60a73d6e37","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.711252769Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8637a1e8-3eb4-4aef-8bf0-b2eb6e971be6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8637a1e8-3eb4-4aef-8bf0-b2eb6e971be6
Content-Type: application/json

--- request body ---
{"handle":"qa-78e4d0f6ccab","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-8637a1e8-3eb4-4aef-8bf0-b2eb6e971be6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_53808500-9fd1-43a2-8c53-8f221726a805"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-861c3590-b1bc-42f0-b545-1eb50dfc47b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-861c3590-b1bc-42f0-b545-1eb50dfc47b9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-de60a73d6e37","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-861c3590-b1bc-42f0-b545-1eb50dfc47b9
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
Location: /v1/conversations/cnv_2a5d8324-7fa9-40ea-abdf-924afcaa8ef6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2a5d8324-7fa9-40ea-abdf-924afcaa8ef6","subject":"Error contract","status":"open","region":"eu","participants":["qa-78e4d0f6ccab","qa-de60a73d6e37"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.829621945Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-968dea36-896b-4e7c-8a98-4bc447639586

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-968dea36-896b-4e7c-8a98-4bc447639586
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-968dea36-896b-4e7c-8a98-4bc447639586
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-968dea36-896b-4e7c-8a98-4bc447639586"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3157e97b-f1e4-4c68-90c8-3218cbd80968

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3157e97b-f1e4-4c68-90c8-3218cbd80968
Content-Type: application/json

--- request body ---
{"handle":"qa-de60a73d6e37","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3157e97b-f1e4-4c68-90c8-3218cbd80968
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ec1e7cf2-d01c-4cf1-a724-7e8d776e0e97"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b59bd8ec-acfc-4297-b980-dd5dce051e0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b59bd8ec-acfc-4297-b980-dd5dce051e0a
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b59bd8ec-acfc-4297-b980-dd5dce051e0a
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
correlation: qa-26573db2-96de-4add-8be6-b72b69f0d2b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26573db2-96de-4add-8be6-b72b69f0d2b6
Content-Type: application/json

--- request body ---
{"handle":"qa-de60a73d6e37","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-26573db2-96de-4add-8be6-b72b69f0d2b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-26573db2-96de-4add-8be6-b72b69f0d2b6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01fdb5b9-9b2c-4251-b8f5-dddd4ce669cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01fdb5b9-9b2c-4251-b8f5-dddd4ce669cf
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01fdb5b9-9b2c-4251-b8f5-dddd4ce669cf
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
correlation: qa-656778bb-e273-4a5f-8af2-df9fedb1af4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-656778bb-e273-4a5f-8af2-df9fedb1af4f
Content-Type: application/json

--- request body ---
{"handle":"qa-78e4d0f6ccab","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-656778bb-e273-4a5f-8af2-df9fedb1af4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-656778bb-e273-4a5f-8af2-df9fedb1af4f"}
```
