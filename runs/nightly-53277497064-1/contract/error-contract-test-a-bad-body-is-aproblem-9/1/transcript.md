# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-31807c9a-97fd-4d4b-9860-9d6bfe0038c4` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-a351cdee-100a-43aa-9ca4-e5b0cd1ba4d5` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-b369b1f5-04da-4496-952c-5050cf882a72` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-4daf215f-9d7d-469c-afd8-92744b390efb` |
| 5 | `POST /v1/conversations` | 400 | 14 | `qa-4b92e692-2184-4f06-8917-1de19c48e432` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-346466ff-e8ad-4768-ac83-bcc91387eb14` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-7cb4311f-e951-47b0-93c5-24b1813ab113` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-f5a57e0d-e66a-43af-bdfa-37a313f2f610` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c197dddb-543f-450f-b92f-9672ed31a7de` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-20a89601-2aa4-4081-ad6a-e0326a68ef8c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-31807c9a-97fd-4d4b-9860-9d6bfe0038c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31807c9a-97fd-4d4b-9860-9d6bfe0038c4
Content-Type: application/json

--- request body ---
{"handle":"qa-f32260155a8a","displayName":"QA f32260155a8a","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sat, 02 Jan 2027 09:20:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-31807c9a-97fd-4d4b-9860-9d6bfe0038c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Location: /v1/accounts/qa-f32260155a8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8c58af4d-3a0f-4c12-bf0a-8318cb53d1aa","handle":"qa-f32260155a8a","displayName":"QA f32260155a8a","region":"eu","role":"user","createdAt":"2027-01-02T09:20:00.977392894Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a351cdee-100a-43aa-9ca4-e5b0cd1ba4d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a351cdee-100a-43aa-9ca4-e5b0cd1ba4d5
Content-Type: application/json

--- request body ---
{"handle":"qa-4fd481860ab7","displayName":"QA 4fd481860ab7","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-a351cdee-100a-43aa-9ca4-e5b0cd1ba4d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Location: /v1/accounts/qa-4fd481860ab7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f5b74779-3bfb-440d-bd4f-a3a4c1d10767","handle":"qa-4fd481860ab7","displayName":"QA 4fd481860ab7","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.008885137Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b369b1f5-04da-4496-952c-5050cf882a72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b369b1f5-04da-4496-952c-5050cf882a72
Content-Type: application/json

--- request body ---
{"handle":"qa-f32260155a8a","password":"****"}

--- response: 200 in 25 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b369b1f5-04da-4496-952c-5050cf882a72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8c58af4d-3a0f-4c12-bf0a-8318cb53d1aa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4daf215f-9d7d-469c-afd8-92744b390efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4daf215f-9d7d-469c-afd8-92744b390efb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4fd481860ab7","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4daf215f-9d7d-469c-afd8-92744b390efb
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
Location: /v1/conversations/cnv_fb001b4e-6f26-4b7c-8d5f-9e220fe8c20d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fb001b4e-6f26-4b7c-8d5f-9e220fe8c20d","subject":"Error contract","status":"open","region":"eu","participants":["qa-f32260155a8a","qa-4fd481860ab7"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.061288942Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4b92e692-2184-4f06-8917-1de19c48e432

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b92e692-2184-4f06-8917-1de19c48e432
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b92e692-2184-4f06-8917-1de19c48e432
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-4b92e692-2184-4f06-8917-1de19c48e432"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-346466ff-e8ad-4768-ac83-bcc91387eb14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-346466ff-e8ad-4768-ac83-bcc91387eb14
Content-Type: application/json

--- request body ---
{"handle":"qa-4fd481860ab7","password":"****"}

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-346466ff-e8ad-4768-ac83-bcc91387eb14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f5b74779-3bfb-440d-bd4f-a3a4c1d10767"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7cb4311f-e951-47b0-93c5-24b1813ab113

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cb4311f-e951-47b0-93c5-24b1813ab113
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7cb4311f-e951-47b0-93c5-24b1813ab113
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
correlation: qa-f5a57e0d-e66a-43af-bdfa-37a313f2f610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5a57e0d-e66a-43af-bdfa-37a313f2f610
Content-Type: application/json

--- request body ---
{"handle":"qa-4fd481860ab7","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5a57e0d-e66a-43af-bdfa-37a313f2f610
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f5a57e0d-e66a-43af-bdfa-37a313f2f610"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c197dddb-543f-450f-b92f-9672ed31a7de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c197dddb-543f-450f-b92f-9672ed31a7de
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c197dddb-543f-450f-b92f-9672ed31a7de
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
correlation: qa-20a89601-2aa4-4081-ad6a-e0326a68ef8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20a89601-2aa4-4081-ad6a-e0326a68ef8c
Content-Type: application/json

--- request body ---
{"handle":"qa-f32260155a8a","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20a89601-2aa4-4081-ad6a-e0326a68ef8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20a89601-2aa4-4081-ad6a-e0326a68ef8c"}
```
