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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-8efd36b0-cc26-4e0d-9052-4546058958e9` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-ffa10e73-23c5-4b3d-8cde-c60ea51fbe06` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-53988318-a644-4ed1-90dc-61e662a44221` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-be5756a0-e5a2-409f-b1bc-43c073122a61` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 15 | `qa-4bf5e0e7-fbe1-4770-b63e-d08572d43b48` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-c9fc8f91-f558-4664-8c68-ba69d3d9a07f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-56f21cf7-a094-4c48-9793-2cb643f531cd` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-7e82fd6a-3430-41cf-883e-3eaacead03f6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-afde231d-5786-4f32-baf7-0c5ad0b1e523` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-36539a52-e1db-4864-a491-68a2cca10f4d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8efd36b0-cc26-4e0d-9052-4546058958e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8efd36b0-cc26-4e0d-9052-4546058958e9
Content-Type: application/json

--- request body ---
{"handle":"qa-be76b47e030c","displayName":"QA be76b47e030c","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-8efd36b0-cc26-4e0d-9052-4546058958e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Location: /v1/accounts/qa-be76b47e030c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1f52ac86-d292-4ecb-9026-2d0d07625d83","handle":"qa-be76b47e030c","displayName":"QA be76b47e030c","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.765411173Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ffa10e73-23c5-4b3d-8cde-c60ea51fbe06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffa10e73-23c5-4b3d-8cde-c60ea51fbe06
Content-Type: application/json

--- request body ---
{"handle":"qa-b8561389d51f","displayName":"QA b8561389d51f","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffa10e73-23c5-4b3d-8cde-c60ea51fbe06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Location: /v1/accounts/qa-b8561389d51f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3f48d450-7781-4dcf-985e-4adb2b255a1b","handle":"qa-b8561389d51f","displayName":"QA b8561389d51f","region":"eu","role":"user","createdAt":"2026-12-12T17:00:10.807768676Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-53988318-a644-4ed1-90dc-61e662a44221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53988318-a644-4ed1-90dc-61e662a44221
Content-Type: application/json

--- request body ---
{"handle":"qa-be76b47e030c","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-53988318-a644-4ed1-90dc-61e662a44221
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1f52ac86-d292-4ecb-9026-2d0d07625d83"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-be5756a0-e5a2-409f-b1bc-43c073122a61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be5756a0-e5a2-409f-b1bc-43c073122a61
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b8561389d51f","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-be5756a0-e5a2-409f-b1bc-43c073122a61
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
Location: /v1/conversations/cnv_752a4f5f-a3be-4e0c-9ab7-aba7fa172b68
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_752a4f5f-a3be-4e0c-9ab7-aba7fa172b68","subject":"Error contract","status":"open","region":"eu","participants":["qa-be76b47e030c","qa-b8561389d51f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:10.874654758Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_752a4f5f-a3be-4e0c-9ab7-aba7fa172b68/messages
correlation: qa-4bf5e0e7-fbe1-4770-b63e-d08572d43b48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf5e0e7-fbe1-4770-b63e-d08572d43b48
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4bf5e0e7-fbe1-4770-b63e-d08572d43b48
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_752a4f5f-a3be-4e0c-9ab7-aba7fa172b68/messages","correlationId":"qa-4bf5e0e7-fbe1-4770-b63e-d08572d43b48"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c9fc8f91-f558-4664-8c68-ba69d3d9a07f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9fc8f91-f558-4664-8c68-ba69d3d9a07f
Content-Type: application/json

--- request body ---
{"handle":"qa-b8561389d51f","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9fc8f91-f558-4664-8c68-ba69d3d9a07f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3f48d450-7781-4dcf-985e-4adb2b255a1b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56f21cf7-a094-4c48-9793-2cb643f531cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56f21cf7-a094-4c48-9793-2cb643f531cd
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56f21cf7-a094-4c48-9793-2cb643f531cd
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
correlation: qa-7e82fd6a-3430-41cf-883e-3eaacead03f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e82fd6a-3430-41cf-883e-3eaacead03f6
Content-Type: application/json

--- request body ---
{"handle":"qa-b8561389d51f","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e82fd6a-3430-41cf-883e-3eaacead03f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7e82fd6a-3430-41cf-883e-3eaacead03f6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-afde231d-5786-4f32-baf7-0c5ad0b1e523

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afde231d-5786-4f32-baf7-0c5ad0b1e523
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-afde231d-5786-4f32-baf7-0c5ad0b1e523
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
correlation: qa-36539a52-e1db-4864-a491-68a2cca10f4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36539a52-e1db-4864-a491-68a2cca10f4d
Content-Type: application/json

--- request body ---
{"handle":"qa-be76b47e030c","password":"****"}

--- response: 401 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36539a52-e1db-4864-a491-68a2cca10f4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36539a52-e1db-4864-a491-68a2cca10f4d"}
```
