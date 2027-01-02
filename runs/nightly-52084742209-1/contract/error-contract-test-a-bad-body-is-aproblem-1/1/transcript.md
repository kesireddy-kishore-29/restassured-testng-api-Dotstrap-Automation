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
| 1 | `POST /v1/accounts` | 201 | 370 | `qa-ca17045c-674a-4ead-b246-372a45b48346` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-0a52cc24-6660-4126-a8ac-d6aa8fb63a31` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-9c443a8c-46e8-4358-b069-d6f0392e553b` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-abeeca20-19dd-4ea4-8f48-0c5b9d963ad4` |
| 5 | `POST /v1/auth/token` | 415 | 27 | `qa-a826e0bc-3cff-4909-a956-4db48b4d70e2` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-8f8b49a0-6f4f-46fc-b834-8682b7ea826b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-cfe028e2-05b4-4f70-86ab-599fef89bb27` |
| 8 | `POST /v1/auth/token` | 401 | 39 | `qa-72f56e15-b4a7-440e-a9df-924d1f235d84` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-261120ed-84e0-4504-888e-05c559e9fa0a` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-aa1e0636-f970-4b96-8490-819094aadda3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ca17045c-674a-4ead-b246-372a45b48346

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca17045c-674a-4ead-b246-372a45b48346
Content-Type: application/json

--- request body ---
{"handle":"qa-d44f83778439","displayName":"QA d44f83778439","password":"****","region":"eu"}

--- response: 201 in 370 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca17045c-674a-4ead-b246-372a45b48346
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-d44f83778439
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cd78788e-ccfa-4664-85d9-c9711c4ae676","handle":"qa-d44f83778439","displayName":"QA d44f83778439","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.068353424Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0a52cc24-6660-4126-a8ac-d6aa8fb63a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a52cc24-6660-4126-a8ac-d6aa8fb63a31
Content-Type: application/json

--- request body ---
{"handle":"qa-9c51e11a380e","displayName":"QA 9c51e11a380e","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a52cc24-6660-4126-a8ac-d6aa8fb63a31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-9c51e11a380e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b070b7d-2c52-496a-b41d-434b04d1693d","handle":"qa-9c51e11a380e","displayName":"QA 9c51e11a380e","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.348352360Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9c443a8c-46e8-4358-b069-d6f0392e553b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c443a8c-46e8-4358-b069-d6f0392e553b
Content-Type: application/json

--- request body ---
{"handle":"qa-d44f83778439","password":"****"}

--- response: 200 in 56 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c443a8c-46e8-4358-b069-d6f0392e553b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd78788e-ccfa-4664-85d9-c9711c4ae676"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-abeeca20-19dd-4ea4-8f48-0c5b9d963ad4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abeeca20-19dd-4ea4-8f48-0c5b9d963ad4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9c51e11a380e","subject":"Error contract","message":"Hi"}

--- response: 201 in 53 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-abeeca20-19dd-4ea4-8f48-0c5b9d963ad4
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
Location: /v1/conversations/cnv_c8acd6cb-55b6-446b-b333-44592245e7d4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8acd6cb-55b6-446b-b333-44592245e7d4","subject":"Error contract","status":"open","region":"eu","participants":["qa-d44f83778439","qa-9c51e11a380e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.531830188Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a826e0bc-3cff-4909-a956-4db48b4d70e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a826e0bc-3cff-4909-a956-4db48b4d70e2
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 27 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a826e0bc-3cff-4909-a956-4db48b4d70e2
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
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-a826e0bc-3cff-4909-a956-4db48b4d70e2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8f8b49a0-6f4f-46fc-b834-8682b7ea826b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f8b49a0-6f4f-46fc-b834-8682b7ea826b
Content-Type: application/json

--- request body ---
{"handle":"qa-9c51e11a380e","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f8b49a0-6f4f-46fc-b834-8682b7ea826b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b070b7d-2c52-496a-b41d-434b04d1693d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfe028e2-05b4-4f70-86ab-599fef89bb27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfe028e2-05b4-4f70-86ab-599fef89bb27
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cfe028e2-05b4-4f70-86ab-599fef89bb27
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
correlation: qa-72f56e15-b4a7-440e-a9df-924d1f235d84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f56e15-b4a7-440e-a9df-924d1f235d84
Content-Type: application/json

--- request body ---
{"handle":"qa-9c51e11a380e","password":"****"}

--- response: 401 in 39 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72f56e15-b4a7-440e-a9df-924d1f235d84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72f56e15-b4a7-440e-a9df-924d1f235d84"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-261120ed-84e0-4504-888e-05c559e9fa0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-261120ed-84e0-4504-888e-05c559e9fa0a
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-261120ed-84e0-4504-888e-05c559e9fa0a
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-aa1e0636-f970-4b96-8490-819094aadda3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa1e0636-f970-4b96-8490-819094aadda3
Content-Type: application/json

--- request body ---
{"handle":"qa-d44f83778439","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa1e0636-f970-4b96-8490-819094aadda3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aa1e0636-f970-4b96-8490-819094aadda3"}
```
