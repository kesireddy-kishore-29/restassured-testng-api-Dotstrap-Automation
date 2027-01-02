# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-fbe1cad1-7462-41b3-b3d6-3e875f83ff0b` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-c1989bd4-b168-42c4-acff-ed2b0f2ba2e8` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-cd7a991d-b423-4a4f-ace6-2fea1870d8ab` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-d9ff8772-b027-4438-aa7f-5c5a5cd5343d` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 28 | `qa-16ede496-886b-412e-ab8a-7fb1926fe2b1` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-480930bf-5a64-435d-bcf9-fa3845035be0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-786aebd7-ca2d-42fe-aac5-3695712cf463` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-21647a7c-50f9-47e8-aa61-e473d81cde05` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-0450c206-b43e-49c5-a1f3-7ff3e48fc7a5` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-a1955aa7-dcbd-46fa-83cc-5152caa2be37` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fbe1cad1-7462-41b3-b3d6-3e875f83ff0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbe1cad1-7462-41b3-b3d6-3e875f83ff0b
Content-Type: application/json

--- request body ---
{"handle":"qa-a31062357d45","displayName":"QA a31062357d45","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbe1cad1-7462-41b3-b3d6-3e875f83ff0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Location: /v1/accounts/qa-a31062357d45
X-Served-Region: eu
Content-Length: 181

{"id":"acc_735cf665-d48a-4466-adb3-04d9d0e5b4a6","handle":"qa-a31062357d45","displayName":"QA a31062357d45","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.945449946Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c1989bd4-b168-42c4-acff-ed2b0f2ba2e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1989bd4-b168-42c4-acff-ed2b0f2ba2e8
Content-Type: application/json

--- request body ---
{"handle":"qa-eab713b715b6","displayName":"QA eab713b715b6","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1989bd4-b168-42c4-acff-ed2b0f2ba2e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 7
Location: /v1/accounts/qa-eab713b715b6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9f08e2b9-5cb9-4ea3-af59-b2dd1c4ab69e","handle":"qa-eab713b715b6","displayName":"QA eab713b715b6","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.980021282Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cd7a991d-b423-4a4f-ace6-2fea1870d8ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd7a991d-b423-4a4f-ace6-2fea1870d8ab
Content-Type: application/json

--- request body ---
{"handle":"qa-a31062357d45","password":"****"}

--- response: 200 in 50 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd7a991d-b423-4a4f-ace6-2fea1870d8ab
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_735cf665-d48a-4466-adb3-04d9d0e5b4a6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d9ff8772-b027-4438-aa7f-5c5a5cd5343d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9ff8772-b027-4438-aa7f-5c5a5cd5343d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-eab713b715b6","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9ff8772-b027-4438-aa7f-5c5a5cd5343d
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
Location: /v1/conversations/cnv_7015492e-9f8d-4a28-bb13-ee1752d05c25
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7015492e-9f8d-4a28-bb13-ee1752d05c25","subject":"Error contract","status":"open","region":"eu","participants":["qa-a31062357d45","qa-eab713b715b6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.082833499Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7015492e-9f8d-4a28-bb13-ee1752d05c25/messages
correlation: qa-16ede496-886b-412e-ab8a-7fb1926fe2b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16ede496-886b-412e-ab8a-7fb1926fe2b1
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16ede496-886b-412e-ab8a-7fb1926fe2b1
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_7015492e-9f8d-4a28-bb13-ee1752d05c25/messages","correlationId":"qa-16ede496-886b-412e-ab8a-7fb1926fe2b1","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-480930bf-5a64-435d-bcf9-fa3845035be0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-480930bf-5a64-435d-bcf9-fa3845035be0
Content-Type: application/json

--- request body ---
{"handle":"qa-eab713b715b6","password":"****"}

--- response: 200 in 40 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-480930bf-5a64-435d-bcf9-fa3845035be0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9f08e2b9-5cb9-4ea3-af59-b2dd1c4ab69e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-786aebd7-ca2d-42fe-aac5-3695712cf463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-786aebd7-ca2d-42fe-aac5-3695712cf463
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-786aebd7-ca2d-42fe-aac5-3695712cf463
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
correlation: qa-21647a7c-50f9-47e8-aa61-e473d81cde05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21647a7c-50f9-47e8-aa61-e473d81cde05
Content-Type: application/json

--- request body ---
{"handle":"qa-eab713b715b6","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21647a7c-50f9-47e8-aa61-e473d81cde05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21647a7c-50f9-47e8-aa61-e473d81cde05"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0450c206-b43e-49c5-a1f3-7ff3e48fc7a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0450c206-b43e-49c5-a1f3-7ff3e48fc7a5
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0450c206-b43e-49c5-a1f3-7ff3e48fc7a5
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
correlation: qa-a1955aa7-dcbd-46fa-83cc-5152caa2be37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1955aa7-dcbd-46fa-83cc-5152caa2be37
Content-Type: application/json

--- request body ---
{"handle":"qa-a31062357d45","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1955aa7-dcbd-46fa-83cc-5152caa2be37
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1955aa7-dcbd-46fa-83cc-5152caa2be37"}
```
