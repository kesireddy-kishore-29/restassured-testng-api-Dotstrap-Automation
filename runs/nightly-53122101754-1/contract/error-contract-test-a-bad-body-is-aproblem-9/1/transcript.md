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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-e5950e51-e848-4311-a04d-1ea6cf41fd31` |
| 2 | `POST /v1/accounts` | 201 | 41 | `qa-6ef71976-c593-4cad-b4fb-e1214d654c5a` |
| 3 | `POST /v1/auth/token` | 200 | 77 | `qa-29e78e4c-99b7-4c74-969a-66efcad88b61` |
| 4 | `POST /v1/conversations` | 201 | 37 | `qa-66c43768-c3f1-4b89-8a00-c775f4d94712` |
| 5 | `POST /v1/conversations` | 400 | 18 | `qa-30769d49-55e6-4ddb-87a7-82e9f7b8d3fb` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-caf24762-df53-464d-ab4c-62f2c2735083` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-3c0645f6-393f-4d8a-96f3-7e9148dc21b6` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-0f6c6aaa-7a25-4c73-b475-fa7602aff87e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-ca08ecd0-e05b-436a-8c7a-358ba34faee2` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-f00a54e4-4294-44d2-9644-78770e234dca` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e5950e51-e848-4311-a04d-1ea6cf41fd31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5950e51-e848-4311-a04d-1ea6cf41fd31
Content-Type: application/json

--- request body ---
{"handle":"qa-796f7ac0fdc9","displayName":"QA 796f7ac0fdc9","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5950e51-e848-4311-a04d-1ea6cf41fd31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Location: /v1/accounts/qa-796f7ac0fdc9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7746303-1d39-4d70-b3cf-7fbe8c254cd1","handle":"qa-796f7ac0fdc9","displayName":"QA 796f7ac0fdc9","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.576241204Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6ef71976-c593-4cad-b4fb-e1214d654c5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ef71976-c593-4cad-b4fb-e1214d654c5a
Content-Type: application/json

--- request body ---
{"handle":"qa-601d79004cf4","displayName":"QA 601d79004cf4","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ef71976-c593-4cad-b4fb-e1214d654c5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Location: /v1/accounts/qa-601d79004cf4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c4a907d-e1dd-4974-9e3f-1cba44066a98","handle":"qa-601d79004cf4","displayName":"QA 601d79004cf4","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.628659370Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-29e78e4c-99b7-4c74-969a-66efcad88b61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29e78e4c-99b7-4c74-969a-66efcad88b61
Content-Type: application/json

--- request body ---
{"handle":"qa-796f7ac0fdc9","password":"****"}

--- response: 200 in 77 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-29e78e4c-99b7-4c74-969a-66efcad88b61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7746303-1d39-4d70-b3cf-7fbe8c254cd1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-66c43768-c3f1-4b89-8a00-c775f4d94712

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66c43768-c3f1-4b89-8a00-c775f4d94712
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-601d79004cf4","subject":"Error contract","message":"Hi"}

--- response: 201 in 37 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-66c43768-c3f1-4b89-8a00-c775f4d94712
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
Location: /v1/conversations/cnv_909d21c3-fd95-4d2d-b738-20c5ee493379
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_909d21c3-fd95-4d2d-b738-20c5ee493379","subject":"Error contract","status":"open","region":"eu","participants":["qa-796f7ac0fdc9","qa-601d79004cf4"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.766572400Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-30769d49-55e6-4ddb-87a7-82e9f7b8d3fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30769d49-55e6-4ddb-87a7-82e9f7b8d3fb
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30769d49-55e6-4ddb-87a7-82e9f7b8d3fb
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-30769d49-55e6-4ddb-87a7-82e9f7b8d3fb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-caf24762-df53-464d-ab4c-62f2c2735083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caf24762-df53-464d-ab4c-62f2c2735083
Content-Type: application/json

--- request body ---
{"handle":"qa-601d79004cf4","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-caf24762-df53-464d-ab4c-62f2c2735083
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c4a907d-e1dd-4974-9e3f-1cba44066a98"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c0645f6-393f-4d8a-96f3-7e9148dc21b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c0645f6-393f-4d8a-96f3-7e9148dc21b6
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c0645f6-393f-4d8a-96f3-7e9148dc21b6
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
correlation: qa-0f6c6aaa-7a25-4c73-b475-fa7602aff87e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f6c6aaa-7a25-4c73-b475-fa7602aff87e
Content-Type: application/json

--- request body ---
{"handle":"qa-601d79004cf4","password":"****"}

--- response: 401 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f6c6aaa-7a25-4c73-b475-fa7602aff87e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f6c6aaa-7a25-4c73-b475-fa7602aff87e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca08ecd0-e05b-436a-8c7a-358ba34faee2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca08ecd0-e05b-436a-8c7a-358ba34faee2
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca08ecd0-e05b-436a-8c7a-358ba34faee2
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
correlation: qa-f00a54e4-4294-44d2-9644-78770e234dca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f00a54e4-4294-44d2-9644-78770e234dca
Content-Type: application/json

--- request body ---
{"handle":"qa-796f7ac0fdc9","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f00a54e4-4294-44d2-9644-78770e234dca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f00a54e4-4294-44d2-9644-78770e234dca"}
```
