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
| 1 | `POST /v1/accounts` | 201 | 424 | `qa-148af61b-9ae1-4ecf-b560-18ecf371c9f8` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-fc4ea2d9-56f5-4810-8920-ba771d5622f7` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-863eb634-3123-4231-ad92-4b738133c30e` |
| 4 | `POST /v1/conversations` | 201 | 74 | `qa-9867d229-fe95-4321-8bd3-2816f3a8f5c7` |
| 5 | `POST /v1/auth/token` | 415 | 81 | `qa-1cbef1f3-5664-44fe-b853-9e617e0d10a6` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-45ec0506-208c-42b9-8a1d-d67ef6850d9b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-4fc43b39-02d6-4849-b967-7472054d742f` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-ba4b8b21-142c-4001-9529-960508cd212f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-528945d9-b756-4c38-8bd1-6ffeea80db1a` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-17a18433-389f-422b-b260-a9f58d9d0ee8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-148af61b-9ae1-4ecf-b560-18ecf371c9f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-148af61b-9ae1-4ecf-b560-18ecf371c9f8
Content-Type: application/json

--- request body ---
{"handle":"qa-9632b6198e33","displayName":"QA 9632b6198e33","password":"****","region":"eu"}

--- response: 201 in 424 ms ---
Date: Sat, 02 Jan 2027 09:19:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-148af61b-9ae1-4ecf-b560-18ecf371c9f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-9632b6198e33
X-Served-Region: eu
Content-Length: 181

{"id":"acc_27d0eb8c-8696-4351-960d-a462ed45e675","handle":"qa-9632b6198e33","displayName":"QA 9632b6198e33","region":"eu","role":"user","createdAt":"2027-01-02T09:19:58.781812609Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fc4ea2d9-56f5-4810-8920-ba771d5622f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc4ea2d9-56f5-4810-8920-ba771d5622f7
Content-Type: application/json

--- request body ---
{"handle":"qa-45a098c23adc","displayName":"QA 45a098c23adc","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc4ea2d9-56f5-4810-8920-ba771d5622f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-45a098c23adc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_37906237-1305-4ed1-af62-6da3cce2bd81","handle":"qa-45a098c23adc","displayName":"QA 45a098c23adc","region":"eu","role":"user","createdAt":"2027-01-02T09:19:59.154953970Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-863eb634-3123-4231-ad92-4b738133c30e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-863eb634-3123-4231-ad92-4b738133c30e
Content-Type: application/json

--- request body ---
{"handle":"qa-9632b6198e33","password":"****"}

--- response: 200 in 50 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-863eb634-3123-4231-ad92-4b738133c30e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27d0eb8c-8696-4351-960d-a462ed45e675"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9867d229-fe95-4321-8bd3-2816f3a8f5c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9867d229-fe95-4321-8bd3-2816f3a8f5c7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-45a098c23adc","subject":"Error contract","message":"Hi"}

--- response: 201 in 74 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9867d229-fe95-4321-8bd3-2816f3a8f5c7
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
Location: /v1/conversations/cnv_c0e041da-8a86-4919-8187-d36b733e9cb3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c0e041da-8a86-4919-8187-d36b733e9cb3","subject":"Error contract","status":"open","region":"eu","participants":["qa-9632b6198e33","qa-45a098c23adc"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:59.333008276Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-1cbef1f3-5664-44fe-b853-9e617e0d10a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cbef1f3-5664-44fe-b853-9e617e0d10a6
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 81 ms ---
Date: Sat, 02 Jan 2027 09:19:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1cbef1f3-5664-44fe-b853-9e617e0d10a6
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-1cbef1f3-5664-44fe-b853-9e617e0d10a6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-45ec0506-208c-42b9-8a1d-d67ef6850d9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45ec0506-208c-42b9-8a1d-d67ef6850d9b
Content-Type: application/json

--- request body ---
{"handle":"qa-45a098c23adc","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-45ec0506-208c-42b9-8a1d-d67ef6850d9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_37906237-1305-4ed1-af62-6da3cce2bd81"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4fc43b39-02d6-4849-b967-7472054d742f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fc43b39-02d6-4849-b967-7472054d742f
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4fc43b39-02d6-4849-b967-7472054d742f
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
correlation: qa-ba4b8b21-142c-4001-9529-960508cd212f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba4b8b21-142c-4001-9529-960508cd212f
Content-Type: application/json

--- request body ---
{"handle":"qa-45a098c23adc","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba4b8b21-142c-4001-9529-960508cd212f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ba4b8b21-142c-4001-9529-960508cd212f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-528945d9-b756-4c38-8bd1-6ffeea80db1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-528945d9-b756-4c38-8bd1-6ffeea80db1a
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-528945d9-b756-4c38-8bd1-6ffeea80db1a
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
correlation: qa-17a18433-389f-422b-b260-a9f58d9d0ee8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17a18433-389f-422b-b260-a9f58d9d0ee8
Content-Type: application/json

--- request body ---
{"handle":"qa-9632b6198e33","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17a18433-389f-422b-b260-a9f58d9d0ee8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17a18433-389f-422b-b260-a9f58d9d0ee8"}
```
