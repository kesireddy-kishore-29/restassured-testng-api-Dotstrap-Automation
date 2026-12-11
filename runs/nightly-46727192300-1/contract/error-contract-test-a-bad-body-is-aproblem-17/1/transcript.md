# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-13259f07-05f5-4f47-8155-7d2352485b04` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-72fd41b0-b614-48a0-ac3b-08bdaf91bd3e` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-517d42c2-ea0a-450e-90bf-e593f34cd732` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-b4241040-df38-44ba-ba66-f78cf3a71214` |
| 5 | `POST /v1/credits/purchases` | 422 | 16 | `qa-524a8ab3-f8ce-4408-937d-f198ea7b3371` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-7ee57154-325f-45ed-b82d-2ad17c09b8d8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-03b7ea03-ffc9-42e1-b0fc-7edf9401f118` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-3bd04f1c-e4a7-4811-87d3-b8a20eaa9b12` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-c8ac4c4f-d418-47a8-847b-687b64273dfc` |
| 10 | `POST /v1/auth/token` | 401 | 50 | `qa-a22f612b-2446-43b5-ba2e-7e3f0107800b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-13259f07-05f5-4f47-8155-7d2352485b04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13259f07-05f5-4f47-8155-7d2352485b04
Content-Type: application/json

--- request body ---
{"handle":"qa-b17699336775","displayName":"QA b17699336775","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-13259f07-05f5-4f47-8155-7d2352485b04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 5
Location: /v1/accounts/qa-b17699336775
X-Served-Region: eu
Content-Length: 181

{"id":"acc_582bc9d5-2bda-42a4-9f40-789a559587ac","handle":"qa-b17699336775","displayName":"QA b17699336775","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.649768588Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-72fd41b0-b614-48a0-ac3b-08bdaf91bd3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72fd41b0-b614-48a0-ac3b-08bdaf91bd3e
Content-Type: application/json

--- request body ---
{"handle":"qa-f35620db8c23","displayName":"QA f35620db8c23","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-72fd41b0-b614-48a0-ac3b-08bdaf91bd3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 5
Location: /v1/accounts/qa-f35620db8c23
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b55d0176-919a-4623-b797-0880967af3e8","handle":"qa-f35620db8c23","displayName":"QA f35620db8c23","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.683318804Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-517d42c2-ea0a-450e-90bf-e593f34cd732

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-517d42c2-ea0a-450e-90bf-e593f34cd732
Content-Type: application/json

--- request body ---
{"handle":"qa-b17699336775","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-517d42c2-ea0a-450e-90bf-e593f34cd732
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_582bc9d5-2bda-42a4-9f40-789a559587ac"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b4241040-df38-44ba-ba66-f78cf3a71214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4241040-df38-44ba-ba66-f78cf3a71214
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f35620db8c23","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4241040-df38-44ba-ba66-f78cf3a71214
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
Location: /v1/conversations/cnv_fe950e5d-f9f8-43e7-93f6-9c01c4526ec2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fe950e5d-f9f8-43e7-93f6-9c01c4526ec2","subject":"Error contract","status":"open","region":"eu","participants":["qa-b17699336775","qa-f35620db8c23"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.735525970Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-524a8ab3-f8ce-4408-937d-f198ea7b3371

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3bb6a3b16f4e45d183932cd039dfe310
X-Correlation-Id: qa-524a8ab3-f8ce-4408-937d-f198ea7b3371
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-524a8ab3-f8ce-4408-937d-f198ea7b3371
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-524a8ab3-f8ce-4408-937d-f198ea7b3371","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7ee57154-325f-45ed-b82d-2ad17c09b8d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ee57154-325f-45ed-b82d-2ad17c09b8d8
Content-Type: application/json

--- request body ---
{"handle":"qa-f35620db8c23","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ee57154-325f-45ed-b82d-2ad17c09b8d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b55d0176-919a-4623-b797-0880967af3e8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-03b7ea03-ffc9-42e1-b0fc-7edf9401f118

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03b7ea03-ffc9-42e1-b0fc-7edf9401f118
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-03b7ea03-ffc9-42e1-b0fc-7edf9401f118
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
correlation: qa-3bd04f1c-e4a7-4811-87d3-b8a20eaa9b12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bd04f1c-e4a7-4811-87d3-b8a20eaa9b12
Content-Type: application/json

--- request body ---
{"handle":"qa-f35620db8c23","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3bd04f1c-e4a7-4811-87d3-b8a20eaa9b12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3bd04f1c-e4a7-4811-87d3-b8a20eaa9b12"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8ac4c4f-d418-47a8-847b-687b64273dfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8ac4c4f-d418-47a8-847b-687b64273dfc
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8ac4c4f-d418-47a8-847b-687b64273dfc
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
correlation: qa-a22f612b-2446-43b5-ba2e-7e3f0107800b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a22f612b-2446-43b5-ba2e-7e3f0107800b
Content-Type: application/json

--- request body ---
{"handle":"qa-b17699336775","password":"****"}

--- response: 401 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a22f612b-2446-43b5-ba2e-7e3f0107800b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a22f612b-2446-43b5-ba2e-7e3f0107800b"}
```
