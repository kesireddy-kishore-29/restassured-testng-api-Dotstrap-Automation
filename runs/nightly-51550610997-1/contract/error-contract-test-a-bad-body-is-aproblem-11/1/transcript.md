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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-9bbfbfe5-e088-4f58-9475-410d6dd2fd72` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-f79b9c54-7a0e-45d6-8511-1040f076e235` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-bdd59bad-5d78-4812-9bcc-65b66c92365a` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-e51b19ac-4054-4705-93ff-060c6e6fe8f7` |
| 5 | `POST /v1/conversations` | 422 | 18 | `qa-69a7ca11-6777-4342-ada5-845393ee660b` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-308f3794-ebdb-42e8-a6b8-62acc805c8e8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-bb01b23e-0be4-4190-aff9-d6a56073e69c` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-d3e43917-3632-4887-9b33-4445c4f08b2e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-8aad3e8a-9913-4080-970a-fac848f6b1a1` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-674cf878-11d3-4855-9744-5ec96575d2ad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9bbfbfe5-e088-4f58-9475-410d6dd2fd72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bbfbfe5-e088-4f58-9475-410d6dd2fd72
Content-Type: application/json

--- request body ---
{"handle":"qa-2ee36eee6c18","displayName":"QA 2ee36eee6c18","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bbfbfe5-e088-4f58-9475-410d6dd2fd72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Location: /v1/accounts/qa-2ee36eee6c18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f0280ae7-e7ea-41cb-950a-9ef69d1c7259","handle":"qa-2ee36eee6c18","displayName":"QA 2ee36eee6c18","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.262978117Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f79b9c54-7a0e-45d6-8511-1040f076e235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f79b9c54-7a0e-45d6-8511-1040f076e235
Content-Type: application/json

--- request body ---
{"handle":"qa-fc6a9a0f8b33","displayName":"QA fc6a9a0f8b33","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f79b9c54-7a0e-45d6-8511-1040f076e235
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Location: /v1/accounts/qa-fc6a9a0f8b33
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5f20dbd-1f1b-4e9c-a698-5be002b9ab95","handle":"qa-fc6a9a0f8b33","displayName":"QA fc6a9a0f8b33","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.330896915Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bdd59bad-5d78-4812-9bcc-65b66c92365a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdd59bad-5d78-4812-9bcc-65b66c92365a
Content-Type: application/json

--- request body ---
{"handle":"qa-2ee36eee6c18","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdd59bad-5d78-4812-9bcc-65b66c92365a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f0280ae7-e7ea-41cb-950a-9ef69d1c7259"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e51b19ac-4054-4705-93ff-060c6e6fe8f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e51b19ac-4054-4705-93ff-060c6e6fe8f7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fc6a9a0f8b33","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e51b19ac-4054-4705-93ff-060c6e6fe8f7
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
Location: /v1/conversations/cnv_85a340a9-d4d0-47e2-aca0-ec73a2eb7120
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_85a340a9-d4d0-47e2-aca0-ec73a2eb7120","subject":"Error contract","status":"open","region":"eu","participants":["qa-2ee36eee6c18","qa-fc6a9a0f8b33"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.423606135Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-69a7ca11-6777-4342-ada5-845393ee660b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69a7ca11-6777-4342-ada5-845393ee660b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fc6a9a0f8b33","subject":" ","message":"Hi"}

--- response: 422 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69a7ca11-6777-4342-ada5-845393ee660b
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-69a7ca11-6777-4342-ada5-845393ee660b","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-308f3794-ebdb-42e8-a6b8-62acc805c8e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-308f3794-ebdb-42e8-a6b8-62acc805c8e8
Content-Type: application/json

--- request body ---
{"handle":"qa-fc6a9a0f8b33","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-308f3794-ebdb-42e8-a6b8-62acc805c8e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5f20dbd-1f1b-4e9c-a698-5be002b9ab95"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb01b23e-0be4-4190-aff9-d6a56073e69c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb01b23e-0be4-4190-aff9-d6a56073e69c
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb01b23e-0be4-4190-aff9-d6a56073e69c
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
correlation: qa-d3e43917-3632-4887-9b33-4445c4f08b2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3e43917-3632-4887-9b33-4445c4f08b2e
Content-Type: application/json

--- request body ---
{"handle":"qa-fc6a9a0f8b33","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3e43917-3632-4887-9b33-4445c4f08b2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d3e43917-3632-4887-9b33-4445c4f08b2e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8aad3e8a-9913-4080-970a-fac848f6b1a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aad3e8a-9913-4080-970a-fac848f6b1a1
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8aad3e8a-9913-4080-970a-fac848f6b1a1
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
correlation: qa-674cf878-11d3-4855-9744-5ec96575d2ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-674cf878-11d3-4855-9744-5ec96575d2ad
Content-Type: application/json

--- request body ---
{"handle":"qa-2ee36eee6c18","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-674cf878-11d3-4855-9744-5ec96575d2ad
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-674cf878-11d3-4855-9744-5ec96575d2ad"}
```
