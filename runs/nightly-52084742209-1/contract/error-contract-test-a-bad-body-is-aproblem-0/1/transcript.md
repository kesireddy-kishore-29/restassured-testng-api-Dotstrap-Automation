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
| 1 | `POST /v1/accounts` | 201 | 334 | `qa-cf637761-9ee4-4cea-8c07-6cf29e598a23` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-1b850e2e-8c69-4509-b78f-78e5f4137f59` |
| 3 | `POST /v1/auth/token` | 200 | 66 | `qa-0559bf40-a534-4dba-88b7-adfabc6d405a` |
| 4 | `POST /v1/conversations` | 201 | 62 | `qa-b528a633-e8a7-4fc2-af49-87ef643e60b5` |
| 5 | `POST /v1/auth/token` | 400 | 16 | `qa-9cfabf23-a570-44d7-a904-6df4bd4cca19` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-88230cdd-8a63-46a0-9996-130becea0c2a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-331c58f7-cda1-4c9c-9f16-8123a4130a28` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-e0884e83-dbd5-4f98-909f-fde1bdcfa0a3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-83e56711-28ed-41d1-9e59-e1643082968a` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-9d73fc1d-9436-486c-991c-3f1e11b77087` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cf637761-9ee4-4cea-8c07-6cf29e598a23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf637761-9ee4-4cea-8c07-6cf29e598a23
Content-Type: application/json

--- request body ---
{"handle":"qa-9b402460afbe","displayName":"QA 9b402460afbe","password":"****","region":"eu"}

--- response: 201 in 334 ms ---
Date: Sun, 27 Dec 2026 08:58:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf637761-9ee4-4cea-8c07-6cf29e598a23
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
Location: /v1/accounts/qa-9b402460afbe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_857222e9-432c-482c-a3fa-5752674f85dc","handle":"qa-9b402460afbe","displayName":"QA 9b402460afbe","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.004234562Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1b850e2e-8c69-4509-b78f-78e5f4137f59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b850e2e-8c69-4509-b78f-78e5f4137f59
Content-Type: application/json

--- request body ---
{"handle":"qa-63b406a8d393","displayName":"QA 63b406a8d393","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b850e2e-8c69-4509-b78f-78e5f4137f59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-63b406a8d393
X-Served-Region: eu
Content-Length: 181

{"id":"acc_94346f70-a331-45bd-9aaa-2f81ccb35792","handle":"qa-63b406a8d393","displayName":"QA 63b406a8d393","region":"eu","role":"user","createdAt":"2026-12-27T08:58:58.352971418Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0559bf40-a534-4dba-88b7-adfabc6d405a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0559bf40-a534-4dba-88b7-adfabc6d405a
Content-Type: application/json

--- request body ---
{"handle":"qa-9b402460afbe","password":"****"}

--- response: 200 in 66 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-0559bf40-a534-4dba-88b7-adfabc6d405a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_857222e9-432c-482c-a3fa-5752674f85dc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b528a633-e8a7-4fc2-af49-87ef643e60b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b528a633-e8a7-4fc2-af49-87ef643e60b5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-63b406a8d393","subject":"Error contract","message":"Hi"}

--- response: 201 in 62 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b528a633-e8a7-4fc2-af49-87ef643e60b5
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
Location: /v1/conversations/cnv_bc762a82-fedc-49a0-972d-c1337ecad3b4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bc762a82-fedc-49a0-972d-c1337ecad3b4","subject":"Error contract","status":"open","region":"eu","participants":["qa-9b402460afbe","qa-63b406a8d393"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:58.539009641Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9cfabf23-a570-44d7-a904-6df4bd4cca19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cfabf23-a570-44d7-a904-6df4bd4cca19
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 16 ms ---
Date: Sun, 27 Dec 2026 08:58:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cfabf23-a570-44d7-a904-6df4bd4cca19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-9cfabf23-a570-44d7-a904-6df4bd4cca19"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-88230cdd-8a63-46a0-9996-130becea0c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88230cdd-8a63-46a0-9996-130becea0c2a
Content-Type: application/json

--- request body ---
{"handle":"qa-63b406a8d393","password":"****"}

--- response: 200 in 53 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-88230cdd-8a63-46a0-9996-130becea0c2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_94346f70-a331-45bd-9aaa-2f81ccb35792"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-331c58f7-cda1-4c9c-9f16-8123a4130a28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-331c58f7-cda1-4c9c-9f16-8123a4130a28
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-331c58f7-cda1-4c9c-9f16-8123a4130a28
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
correlation: qa-e0884e83-dbd5-4f98-909f-fde1bdcfa0a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0884e83-dbd5-4f98-909f-fde1bdcfa0a3
Content-Type: application/json

--- request body ---
{"handle":"qa-63b406a8d393","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0884e83-dbd5-4f98-909f-fde1bdcfa0a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0884e83-dbd5-4f98-909f-fde1bdcfa0a3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83e56711-28ed-41d1-9e59-e1643082968a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83e56711-28ed-41d1-9e59-e1643082968a
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83e56711-28ed-41d1-9e59-e1643082968a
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
correlation: qa-9d73fc1d-9436-486c-991c-3f1e11b77087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d73fc1d-9436-486c-991c-3f1e11b77087
Content-Type: application/json

--- request body ---
{"handle":"qa-9b402460afbe","password":"****"}

--- response: 401 in 27 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d73fc1d-9436-486c-991c-3f1e11b77087
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d73fc1d-9436-486c-991c-3f1e11b77087"}
```
