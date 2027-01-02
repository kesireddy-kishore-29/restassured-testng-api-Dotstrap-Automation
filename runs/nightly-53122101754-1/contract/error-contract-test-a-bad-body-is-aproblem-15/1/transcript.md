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
| 1 | `POST /v1/accounts` | 201 | 70 | `qa-7aee4ca1-8e11-4018-adf7-aaaa21924740` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-aef29d86-2226-4449-9ac8-d77e1c0b47ed` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-d475e1ce-a24e-4f84-9fe8-6390d95faf5c` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-3c669b77-ad9c-4f81-bafc-50fc3a627ce6` |
| 5 | `POST /v1/credits/purchases` | 400 | 20 | `qa-06a85f94-29db-4a02-b31c-c7bd93d42223` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-9ef54774-caf5-4c7c-bdfe-eb4e2814ceb1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-f95120ec-7470-4661-881a-7df04651157f` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-f576f2c3-514f-4795-98b9-fcdd882d2b9e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-895db7be-df0e-40a9-9cf3-a02db6e8a4b3` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-8ffdaba6-b8e7-49fd-a58d-33c2f1bc106f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7aee4ca1-8e11-4018-adf7-aaaa21924740

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aee4ca1-8e11-4018-adf7-aaaa21924740
Content-Type: application/json

--- request body ---
{"handle":"qa-b8f76c3624a8","displayName":"QA b8f76c3624a8","password":"****","region":"eu"}

--- response: 201 in 70 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7aee4ca1-8e11-4018-adf7-aaaa21924740
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Location: /v1/accounts/qa-b8f76c3624a8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d3de955-010e-4b48-8c54-64d9bf29f9a5","handle":"qa-b8f76c3624a8","displayName":"QA b8f76c3624a8","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.314430689Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aef29d86-2226-4449-9ac8-d77e1c0b47ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aef29d86-2226-4449-9ac8-d77e1c0b47ed
Content-Type: application/json

--- request body ---
{"handle":"qa-78850019aaa3","displayName":"QA 78850019aaa3","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-aef29d86-2226-4449-9ac8-d77e1c0b47ed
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
Location: /v1/accounts/qa-78850019aaa3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_035195f2-987a-4a68-a042-b23a5bd074bd","handle":"qa-78850019aaa3","displayName":"QA 78850019aaa3","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.387291049Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d475e1ce-a24e-4f84-9fe8-6390d95faf5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d475e1ce-a24e-4f84-9fe8-6390d95faf5c
Content-Type: application/json

--- request body ---
{"handle":"qa-b8f76c3624a8","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-d475e1ce-a24e-4f84-9fe8-6390d95faf5c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d3de955-010e-4b48-8c54-64d9bf29f9a5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3c669b77-ad9c-4f81-bafc-50fc3a627ce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c669b77-ad9c-4f81-bafc-50fc3a627ce6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-78850019aaa3","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c669b77-ad9c-4f81-bafc-50fc3a627ce6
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
Location: /v1/conversations/cnv_7ee43d79-3399-421d-b380-6469d21d2bcb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7ee43d79-3399-421d-b380-6469d21d2bcb","subject":"Error contract","status":"open","region":"eu","participants":["qa-b8f76c3624a8","qa-78850019aaa3"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.465328419Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06a85f94-29db-4a02-b31c-c7bd93d42223

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ae06557a90eb49529efd53b36f8fe2bd
X-Correlation-Id: qa-06a85f94-29db-4a02-b31c-c7bd93d42223
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06a85f94-29db-4a02-b31c-c7bd93d42223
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-06a85f94-29db-4a02-b31c-c7bd93d42223"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9ef54774-caf5-4c7c-bdfe-eb4e2814ceb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ef54774-caf5-4c7c-bdfe-eb4e2814ceb1
Content-Type: application/json

--- request body ---
{"handle":"qa-78850019aaa3","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ef54774-caf5-4c7c-bdfe-eb4e2814ceb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_035195f2-987a-4a68-a042-b23a5bd074bd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f95120ec-7470-4661-881a-7df04651157f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f95120ec-7470-4661-881a-7df04651157f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f95120ec-7470-4661-881a-7df04651157f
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
correlation: qa-f576f2c3-514f-4795-98b9-fcdd882d2b9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f576f2c3-514f-4795-98b9-fcdd882d2b9e
Content-Type: application/json

--- request body ---
{"handle":"qa-78850019aaa3","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f576f2c3-514f-4795-98b9-fcdd882d2b9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f576f2c3-514f-4795-98b9-fcdd882d2b9e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-895db7be-df0e-40a9-9cf3-a02db6e8a4b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-895db7be-df0e-40a9-9cf3-a02db6e8a4b3
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-895db7be-df0e-40a9-9cf3-a02db6e8a4b3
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
correlation: qa-8ffdaba6-b8e7-49fd-a58d-33c2f1bc106f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ffdaba6-b8e7-49fd-a58d-33c2f1bc106f
Content-Type: application/json

--- request body ---
{"handle":"qa-b8f76c3624a8","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ffdaba6-b8e7-49fd-a58d-33c2f1bc106f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ffdaba6-b8e7-49fd-a58d-33c2f1bc106f"}
```
