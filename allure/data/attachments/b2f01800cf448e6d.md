# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-c092f4e6-43d7-475c-9c21-5f84e337b537` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-4fe6ad2e-a263-4d4d-a46a-36410d46bb52` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-23c8b0ff-c875-407b-b74a-5ee0e7bd9481` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-bd8a6361-8a4b-4c49-bba8-9f76c16a7487` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 17 | `qa-4949d231-7001-43ed-9dce-998174d0cb08` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-294fe52b-e714-4f38-8eca-604adc484a12` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-a0d18387-00de-4fc8-9438-46b37fca84ff` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-c2abe009-fe8d-4c38-9d1a-987f404101c4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-1f884991-8f26-4ec1-b816-be890a1c7b42` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-148d477e-f871-439b-a934-a9b88efe3295` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c092f4e6-43d7-475c-9c21-5f84e337b537

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c092f4e6-43d7-475c-9c21-5f84e337b537
Content-Type: application/json

--- request body ---
{"handle":"qa-3b6a9aba9cdc","displayName":"QA 3b6a9aba9cdc","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c092f4e6-43d7-475c-9c21-5f84e337b537
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Location: /v1/accounts/qa-3b6a9aba9cdc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88ca64f8-8464-4b38-9f8f-46ad39463adb","handle":"qa-3b6a9aba9cdc","displayName":"QA 3b6a9aba9cdc","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.311939761Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4fe6ad2e-a263-4d4d-a46a-36410d46bb52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fe6ad2e-a263-4d4d-a46a-36410d46bb52
Content-Type: application/json

--- request body ---
{"handle":"qa-fb5194b12a1b","displayName":"QA fb5194b12a1b","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fe6ad2e-a263-4d4d-a46a-36410d46bb52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 8
Location: /v1/accounts/qa-fb5194b12a1b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3db0c0f5-431b-4d69-9595-330aee10981c","handle":"qa-fb5194b12a1b","displayName":"QA fb5194b12a1b","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.341576002Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-23c8b0ff-c875-407b-b74a-5ee0e7bd9481

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23c8b0ff-c875-407b-b74a-5ee0e7bd9481
Content-Type: application/json

--- request body ---
{"handle":"qa-3b6a9aba9cdc","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-23c8b0ff-c875-407b-b74a-5ee0e7bd9481
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88ca64f8-8464-4b38-9f8f-46ad39463adb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bd8a6361-8a4b-4c49-bba8-9f76c16a7487

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd8a6361-8a4b-4c49-bba8-9f76c16a7487
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fb5194b12a1b","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd8a6361-8a4b-4c49-bba8-9f76c16a7487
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
Location: /v1/conversations/cnv_5582c1fe-44d5-4d3d-ba27-35477bafb519
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5582c1fe-44d5-4d3d-ba27-35477bafb519","subject":"Error contract","status":"open","region":"eu","participants":["qa-3b6a9aba9cdc","qa-fb5194b12a1b"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.371004102Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5582c1fe-44d5-4d3d-ba27-35477bafb519/messages
correlation: qa-4949d231-7001-43ed-9dce-998174d0cb08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4949d231-7001-43ed-9dce-998174d0cb08
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4949d231-7001-43ed-9dce-998174d0cb08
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_5582c1fe-44d5-4d3d-ba27-35477bafb519/messages","correlationId":"qa-4949d231-7001-43ed-9dce-998174d0cb08"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-294fe52b-e714-4f38-8eca-604adc484a12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-294fe52b-e714-4f38-8eca-604adc484a12
Content-Type: application/json

--- request body ---
{"handle":"qa-fb5194b12a1b","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-294fe52b-e714-4f38-8eca-604adc484a12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3db0c0f5-431b-4d69-9595-330aee10981c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0d18387-00de-4fc8-9438-46b37fca84ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0d18387-00de-4fc8-9438-46b37fca84ff
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0d18387-00de-4fc8-9438-46b37fca84ff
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
correlation: qa-c2abe009-fe8d-4c38-9d1a-987f404101c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2abe009-fe8d-4c38-9d1a-987f404101c4
Content-Type: application/json

--- request body ---
{"handle":"qa-fb5194b12a1b","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2abe009-fe8d-4c38-9d1a-987f404101c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c2abe009-fe8d-4c38-9d1a-987f404101c4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1f884991-8f26-4ec1-b816-be890a1c7b42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f884991-8f26-4ec1-b816-be890a1c7b42
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1f884991-8f26-4ec1-b816-be890a1c7b42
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
correlation: qa-148d477e-f871-439b-a934-a9b88efe3295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-148d477e-f871-439b-a934-a9b88efe3295
Content-Type: application/json

--- request body ---
{"handle":"qa-3b6a9aba9cdc","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-148d477e-f871-439b-a934-a9b88efe3295
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-148d477e-f871-439b-a934-a9b88efe3295"}
```
