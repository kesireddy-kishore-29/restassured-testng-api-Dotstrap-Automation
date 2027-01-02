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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-b7767127-91df-4136-b8b7-cb1edeac9bf9` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-3be08e87-de88-4d39-9cd0-050b84a6322d` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-8cad4f33-1610-4d58-a9bc-dae9a040c3f9` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-0c96ca1e-675d-4792-b3d7-879a4a2afcbe` |
| 5 | `POST /v1/conversations` | 422 | 6 | `qa-5860d61e-d663-46b0-ab2a-b020229236dc` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-e7bfa77a-4a8e-431d-aa81-5f9004c00d20` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-49d309ea-13ea-45ef-86f4-63ece76175c4` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-66774ac6-54cd-4ae1-b887-65e188e51378` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-e1d8920e-5151-4656-97e4-181341f3aab0` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-cbf1e67d-ed5c-4155-8817-90ae29859065` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b7767127-91df-4136-b8b7-cb1edeac9bf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7767127-91df-4136-b8b7-cb1edeac9bf9
Content-Type: application/json

--- request body ---
{"handle":"qa-d3c934509694","displayName":"QA d3c934509694","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7767127-91df-4136-b8b7-cb1edeac9bf9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-d3c934509694
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f7b358c-be3a-459b-ad34-6d47099b9433","handle":"qa-d3c934509694","displayName":"QA d3c934509694","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.997738588Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3be08e87-de88-4d39-9cd0-050b84a6322d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3be08e87-de88-4d39-9cd0-050b84a6322d
Content-Type: application/json

--- request body ---
{"handle":"qa-c33188075635","displayName":"QA c33188075635","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3be08e87-de88-4d39-9cd0-050b84a6322d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-c33188075635
X-Served-Region: eu
Content-Length: 181

{"id":"acc_484e4e22-c6fd-49a8-b047-038a90b79101","handle":"qa-c33188075635","displayName":"QA c33188075635","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.034701128Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8cad4f33-1610-4d58-a9bc-dae9a040c3f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cad4f33-1610-4d58-a9bc-dae9a040c3f9
Content-Type: application/json

--- request body ---
{"handle":"qa-d3c934509694","password":"****"}

--- response: 200 in 39 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cad4f33-1610-4d58-a9bc-dae9a040c3f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f7b358c-be3a-459b-ad34-6d47099b9433"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0c96ca1e-675d-4792-b3d7-879a4a2afcbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c96ca1e-675d-4792-b3d7-879a4a2afcbe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c33188075635","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c96ca1e-675d-4792-b3d7-879a4a2afcbe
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
Location: /v1/conversations/cnv_671999b5-ab75-4cf3-b9bf-779d11439c3e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_671999b5-ab75-4cf3-b9bf-779d11439c3e","subject":"Error contract","status":"open","region":"eu","participants":["qa-d3c934509694","qa-c33188075635"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.114419847Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-5860d61e-d663-46b0-ab2a-b020229236dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5860d61e-d663-46b0-ab2a-b020229236dc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c33188075635","subject":" ","message":"Hi"}

--- response: 422 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5860d61e-d663-46b0-ab2a-b020229236dc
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-5860d61e-d663-46b0-ab2a-b020229236dc","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e7bfa77a-4a8e-431d-aa81-5f9004c00d20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7bfa77a-4a8e-431d-aa81-5f9004c00d20
Content-Type: application/json

--- request body ---
{"handle":"qa-c33188075635","password":"****"}

--- response: 200 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7bfa77a-4a8e-431d-aa81-5f9004c00d20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_484e4e22-c6fd-49a8-b047-038a90b79101"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-49d309ea-13ea-45ef-86f4-63ece76175c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49d309ea-13ea-45ef-86f4-63ece76175c4
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-49d309ea-13ea-45ef-86f4-63ece76175c4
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
correlation: qa-66774ac6-54cd-4ae1-b887-65e188e51378

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66774ac6-54cd-4ae1-b887-65e188e51378
Content-Type: application/json

--- request body ---
{"handle":"qa-c33188075635","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-66774ac6-54cd-4ae1-b887-65e188e51378
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-66774ac6-54cd-4ae1-b887-65e188e51378"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1d8920e-5151-4656-97e4-181341f3aab0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1d8920e-5151-4656-97e4-181341f3aab0
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1d8920e-5151-4656-97e4-181341f3aab0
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
correlation: qa-cbf1e67d-ed5c-4155-8817-90ae29859065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbf1e67d-ed5c-4155-8817-90ae29859065
Content-Type: application/json

--- request body ---
{"handle":"qa-d3c934509694","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cbf1e67d-ed5c-4155-8817-90ae29859065
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cbf1e67d-ed5c-4155-8817-90ae29859065"}
```
