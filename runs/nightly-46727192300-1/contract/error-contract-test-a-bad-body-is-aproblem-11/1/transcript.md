# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-d3463538-e33f-41b9-ae31-d4dfaef69626` |
| 2 | `POST /v1/accounts` | 201 | 63 | `qa-48feae8c-f40b-4e96-be1f-530871966f9d` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-7893545d-ab04-4646-8809-afa495531c37` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-010ab669-b258-41c6-9ca7-94b6dbc127ee` |
| 5 | `POST /v1/conversations` | 422 | 18 | `qa-08a5c5cf-6154-4181-b6a2-094aae032497` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-4b2fdef8-a623-402c-82a2-46d2b1f9a1ca` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-17100f6f-ea2a-4ae1-b195-41a49118a01f` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-a844299a-059d-403e-9ff1-ecfeb72acca3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-8d185b69-2d9d-4ce0-b17e-1b8812111629` |
| 10 | `POST /v1/auth/token` | 401 | 41 | `qa-c3c377ff-4328-4398-812c-241e0ffa5bf1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d3463538-e33f-41b9-ae31-d4dfaef69626

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3463538-e33f-41b9-ae31-d4dfaef69626
Content-Type: application/json

--- request body ---
{"handle":"qa-f1ed6f7c6545","displayName":"QA f1ed6f7c6545","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3463538-e33f-41b9-ae31-d4dfaef69626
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
Location: /v1/accounts/qa-f1ed6f7c6545
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c6be7320-3acd-4b81-9653-a16afb5e66ed","handle":"qa-f1ed6f7c6545","displayName":"QA f1ed6f7c6545","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.600883860Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-48feae8c-f40b-4e96-be1f-530871966f9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48feae8c-f40b-4e96-be1f-530871966f9d
Content-Type: application/json

--- request body ---
{"handle":"qa-08b05b38ba8b","displayName":"QA 08b05b38ba8b","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-48feae8c-f40b-4e96-be1f-530871966f9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 6
Location: /v1/accounts/qa-08b05b38ba8b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4497752c-9050-48f1-958c-9e85b2f16615","handle":"qa-08b05b38ba8b","displayName":"QA 08b05b38ba8b","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.676845824Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7893545d-ab04-4646-8809-afa495531c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7893545d-ab04-4646-8809-afa495531c37
Content-Type: application/json

--- request body ---
{"handle":"qa-f1ed6f7c6545","password":"****"}

--- response: 200 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-7893545d-ab04-4646-8809-afa495531c37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c6be7320-3acd-4b81-9653-a16afb5e66ed"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-010ab669-b258-41c6-9ca7-94b6dbc127ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-010ab669-b258-41c6-9ca7-94b6dbc127ee
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-08b05b38ba8b","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-010ab669-b258-41c6-9ca7-94b6dbc127ee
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
Location: /v1/conversations/cnv_3934962a-5756-4c15-993a-053cfcd962c4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3934962a-5756-4c15-993a-053cfcd962c4","subject":"Error contract","status":"open","region":"eu","participants":["qa-f1ed6f7c6545","qa-08b05b38ba8b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.789286249Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-08a5c5cf-6154-4181-b6a2-094aae032497

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08a5c5cf-6154-4181-b6a2-094aae032497
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-08b05b38ba8b","subject":" ","message":"Hi"}

--- response: 422 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08a5c5cf-6154-4181-b6a2-094aae032497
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-08a5c5cf-6154-4181-b6a2-094aae032497","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4b2fdef8-a623-402c-82a2-46d2b1f9a1ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b2fdef8-a623-402c-82a2-46d2b1f9a1ca
Content-Type: application/json

--- request body ---
{"handle":"qa-08b05b38ba8b","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b2fdef8-a623-402c-82a2-46d2b1f9a1ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4497752c-9050-48f1-958c-9e85b2f16615"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-17100f6f-ea2a-4ae1-b195-41a49118a01f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17100f6f-ea2a-4ae1-b195-41a49118a01f
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-17100f6f-ea2a-4ae1-b195-41a49118a01f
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
correlation: qa-a844299a-059d-403e-9ff1-ecfeb72acca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a844299a-059d-403e-9ff1-ecfeb72acca3
Content-Type: application/json

--- request body ---
{"handle":"qa-08b05b38ba8b","password":"****"}

--- response: 401 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a844299a-059d-403e-9ff1-ecfeb72acca3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a844299a-059d-403e-9ff1-ecfeb72acca3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d185b69-2d9d-4ce0-b17e-1b8812111629

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d185b69-2d9d-4ce0-b17e-1b8812111629
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d185b69-2d9d-4ce0-b17e-1b8812111629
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
correlation: qa-c3c377ff-4328-4398-812c-241e0ffa5bf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3c377ff-4328-4398-812c-241e0ffa5bf1
Content-Type: application/json

--- request body ---
{"handle":"qa-f1ed6f7c6545","password":"****"}

--- response: 401 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3c377ff-4328-4398-812c-241e0ffa5bf1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c3c377ff-4328-4398-812c-241e0ffa5bf1"}
```
