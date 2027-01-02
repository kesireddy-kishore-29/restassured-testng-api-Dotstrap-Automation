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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-33f4ab00-4386-45e4-8f2c-e60ab6f9b757` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-bc440db5-9335-40d1-afd3-7b027bb8d87a` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-5e940584-2b89-499d-8fe2-5f579b4b12be` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-dcb40b34-0cbf-4e45-b502-48edee3c2a08` |
| 5 | `POST /v1/conversations` | 400 | 6 | `qa-3eea0aa7-0416-4483-843e-933acc405521` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-fb930963-9a46-49f5-bd79-39b1957ab7a0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 41 | `qa-db1e80c3-8e62-40f4-8789-214c2f0ba424` |
| 8 | `POST /v1/auth/token` | 401 | 46 | `qa-f4cf8fad-27e2-43e5-8a4e-e62062c8e602` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-cdb78766-1355-428d-8574-7e89d6991bed` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-07c487f0-9a2d-429f-afc8-074f8774d50b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-33f4ab00-4386-45e4-8f2c-e60ab6f9b757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33f4ab00-4386-45e4-8f2c-e60ab6f9b757
Content-Type: application/json

--- request body ---
{"handle":"qa-d133b87c692d","displayName":"QA d133b87c692d","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-33f4ab00-4386-45e4-8f2c-e60ab6f9b757
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 435
RateLimit-Reset: 8
Location: /v1/accounts/qa-d133b87c692d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9502e076-373e-4343-9a17-5afbc2c46d61","handle":"qa-d133b87c692d","displayName":"QA d133b87c692d","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.168672992Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bc440db5-9335-40d1-afd3-7b027bb8d87a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc440db5-9335-40d1-afd3-7b027bb8d87a
Content-Type: application/json

--- request body ---
{"handle":"qa-951758240fc6","displayName":"QA 951758240fc6","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc440db5-9335-40d1-afd3-7b027bb8d87a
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
Location: /v1/accounts/qa-951758240fc6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d05321fb-148e-4a65-a75b-31ba05e6baeb","handle":"qa-951758240fc6","displayName":"QA 951758240fc6","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.204845213Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5e940584-2b89-499d-8fe2-5f579b4b12be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e940584-2b89-499d-8fe2-5f579b4b12be
Content-Type: application/json

--- request body ---
{"handle":"qa-d133b87c692d","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e940584-2b89-499d-8fe2-5f579b4b12be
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9502e076-373e-4343-9a17-5afbc2c46d61"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dcb40b34-0cbf-4e45-b502-48edee3c2a08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcb40b34-0cbf-4e45-b502-48edee3c2a08
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-951758240fc6","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcb40b34-0cbf-4e45-b502-48edee3c2a08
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
Location: /v1/conversations/cnv_5a5f0b37-b1ef-4a7c-beb7-1b6109a4f865
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5a5f0b37-b1ef-4a7c-beb7-1b6109a4f865","subject":"Error contract","status":"open","region":"eu","participants":["qa-d133b87c692d","qa-951758240fc6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.251692289Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3eea0aa7-0416-4483-843e-933acc405521

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eea0aa7-0416-4483-843e-933acc405521
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3eea0aa7-0416-4483-843e-933acc405521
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-3eea0aa7-0416-4483-843e-933acc405521"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb930963-9a46-49f5-bd79-39b1957ab7a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb930963-9a46-49f5-bd79-39b1957ab7a0
Content-Type: application/json

--- request body ---
{"handle":"qa-951758240fc6","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb930963-9a46-49f5-bd79-39b1957ab7a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d05321fb-148e-4a65-a75b-31ba05e6baeb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db1e80c3-8e62-40f4-8789-214c2f0ba424

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db1e80c3-8e62-40f4-8789-214c2f0ba424
Content-Type: application/json

--- response: 204 in 41 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db1e80c3-8e62-40f4-8789-214c2f0ba424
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
correlation: qa-f4cf8fad-27e2-43e5-8a4e-e62062c8e602

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4cf8fad-27e2-43e5-8a4e-e62062c8e602
Content-Type: application/json

--- request body ---
{"handle":"qa-951758240fc6","password":"****"}

--- response: 401 in 46 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4cf8fad-27e2-43e5-8a4e-e62062c8e602
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4cf8fad-27e2-43e5-8a4e-e62062c8e602"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cdb78766-1355-428d-8574-7e89d6991bed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdb78766-1355-428d-8574-7e89d6991bed
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cdb78766-1355-428d-8574-7e89d6991bed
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
correlation: qa-07c487f0-9a2d-429f-afc8-074f8774d50b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07c487f0-9a2d-429f-afc8-074f8774d50b
Content-Type: application/json

--- request body ---
{"handle":"qa-d133b87c692d","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07c487f0-9a2d-429f-afc8-074f8774d50b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07c487f0-9a2d-429f-afc8-074f8774d50b"}
```
