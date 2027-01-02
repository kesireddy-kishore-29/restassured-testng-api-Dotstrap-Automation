# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 391 | `qa-63df1eb1-0986-4f2d-a1a2-e54ceaba76a3` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-845ffb7a-5aa7-410f-be4f-193b1436cb12` |
| 3 | `POST /v1/auth/token` | 200 | 59 | `qa-abcb3438-bb88-433d-b45f-d69913e07863` |
| 4 | `POST /v1/conversations` | 201 | 55 | `qa-57e783d0-ca63-4db0-aa7d-cf3cefe5c960` |
| 5 | `POST /v1/auth/token` | 400 | 16 | `qa-1223631c-b885-49a3-9431-d68331315e88` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-a01c6cc0-f1e3-4672-81cc-860f2e23e7d4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-e80bf022-4824-485a-84dc-afd0db4ce85a` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-e7f1b1e3-4960-434e-a870-3f0b94a6590c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-22eb0fe1-5700-409e-bd49-499e76aea40e` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-2f792a89-4c5b-4007-8391-197ed9c1ca9d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63df1eb1-0986-4f2d-a1a2-e54ceaba76a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63df1eb1-0986-4f2d-a1a2-e54ceaba76a3
Content-Type: application/json

--- request body ---
{"handle":"qa-20bd4938b37c","displayName":"QA 20bd4938b37c","password":"****","region":"eu"}

--- response: 201 in 391 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-63df1eb1-0986-4f2d-a1a2-e54ceaba76a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-20bd4938b37c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81c8d5ac-fd40-4aa4-a5b6-71200f7f7ebb","handle":"qa-20bd4938b37c","displayName":"QA 20bd4938b37c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.379764578Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-845ffb7a-5aa7-410f-be4f-193b1436cb12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-845ffb7a-5aa7-410f-be4f-193b1436cb12
Content-Type: application/json

--- request body ---
{"handle":"qa-fcfc986816e6","displayName":"QA fcfc986816e6","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-845ffb7a-5aa7-410f-be4f-193b1436cb12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-fcfc986816e6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f759eb43-255f-4b8e-9c87-3bd09586c82e","handle":"qa-fcfc986816e6","displayName":"QA fcfc986816e6","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.839842032Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-abcb3438-bb88-433d-b45f-d69913e07863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abcb3438-bb88-433d-b45f-d69913e07863
Content-Type: application/json

--- request body ---
{"handle":"qa-20bd4938b37c","password":"****"}

--- response: 200 in 59 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-abcb3438-bb88-433d-b45f-d69913e07863
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81c8d5ac-fd40-4aa4-a5b6-71200f7f7ebb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-57e783d0-ca63-4db0-aa7d-cf3cefe5c960

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e783d0-ca63-4db0-aa7d-cf3cefe5c960
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fcfc986816e6","subject":"Error contract","message":"Hi"}

--- response: 201 in 55 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-57e783d0-ca63-4db0-aa7d-cf3cefe5c960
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
Location: /v1/conversations/cnv_935dee01-e7a8-4150-9c23-ae591d2fbe89
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_935dee01-e7a8-4150-9c23-ae591d2fbe89","subject":"Error contract","status":"open","region":"eu","participants":["qa-20bd4938b37c","qa-fcfc986816e6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.029123133Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-1223631c-b885-49a3-9431-d68331315e88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1223631c-b885-49a3-9431-d68331315e88
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1223631c-b885-49a3-9431-d68331315e88
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-1223631c-b885-49a3-9431-d68331315e88"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a01c6cc0-f1e3-4672-81cc-860f2e23e7d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a01c6cc0-f1e3-4672-81cc-860f2e23e7d4
Content-Type: application/json

--- request body ---
{"handle":"qa-fcfc986816e6","password":"****"}

--- response: 200 in 44 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a01c6cc0-f1e3-4672-81cc-860f2e23e7d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f759eb43-255f-4b8e-9c87-3bd09586c82e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e80bf022-4824-485a-84dc-afd0db4ce85a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e80bf022-4824-485a-84dc-afd0db4ce85a
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e80bf022-4824-485a-84dc-afd0db4ce85a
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
correlation: qa-e7f1b1e3-4960-434e-a870-3f0b94a6590c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7f1b1e3-4960-434e-a870-3f0b94a6590c
Content-Type: application/json

--- request body ---
{"handle":"qa-fcfc986816e6","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7f1b1e3-4960-434e-a870-3f0b94a6590c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7f1b1e3-4960-434e-a870-3f0b94a6590c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22eb0fe1-5700-409e-bd49-499e76aea40e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22eb0fe1-5700-409e-bd49-499e76aea40e
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22eb0fe1-5700-409e-bd49-499e76aea40e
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
correlation: qa-2f792a89-4c5b-4007-8391-197ed9c1ca9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f792a89-4c5b-4007-8391-197ed9c1ca9d
Content-Type: application/json

--- request body ---
{"handle":"qa-20bd4938b37c","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f792a89-4c5b-4007-8391-197ed9c1ca9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f792a89-4c5b-4007-8391-197ed9c1ca9d"}
```
