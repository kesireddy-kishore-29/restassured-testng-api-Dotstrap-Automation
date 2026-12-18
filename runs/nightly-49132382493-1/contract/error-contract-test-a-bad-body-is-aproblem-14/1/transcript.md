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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-875ddef2-4a60-4baf-8835-5949e1bc6c4d` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-028b5428-08cb-4538-b31b-01f573999087` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-9f809683-0f6f-46bd-b16c-7a0d4ba227e8` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-2941428d-045f-4ca5-961b-e10223f44a14` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 18 | `qa-7e3d6bc9-7c69-420d-827d-7983414a1ad7` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-11dc78a2-ec33-487f-8285-11ce6da32c35` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-a3dcbe6d-c52d-477f-a06f-9210e70f3f13` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-97f3b60a-00b0-4018-a7b0-867441bce867` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-823c9c78-a61a-478f-8382-a89c46a4348d` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-2587e0c0-8ec9-4acf-a057-4d25193595a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-875ddef2-4a60-4baf-8835-5949e1bc6c4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-875ddef2-4a60-4baf-8835-5949e1bc6c4d
Content-Type: application/json

--- request body ---
{"handle":"qa-b4daa1472180","displayName":"QA b4daa1472180","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-875ddef2-4a60-4baf-8835-5949e1bc6c4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Location: /v1/accounts/qa-b4daa1472180
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a4c9ce70-b85c-4c50-a1de-271b07e761ca","handle":"qa-b4daa1472180","displayName":"QA b4daa1472180","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.481222002Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-028b5428-08cb-4538-b31b-01f573999087

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-028b5428-08cb-4538-b31b-01f573999087
Content-Type: application/json

--- request body ---
{"handle":"qa-ab3124accfc2","displayName":"QA ab3124accfc2","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-028b5428-08cb-4538-b31b-01f573999087
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Location: /v1/accounts/qa-ab3124accfc2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c660f2ca-402c-4506-ba2e-8aad895cbedb","handle":"qa-ab3124accfc2","displayName":"QA ab3124accfc2","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.520592362Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9f809683-0f6f-46bd-b16c-7a0d4ba227e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f809683-0f6f-46bd-b16c-7a0d4ba227e8
Content-Type: application/json

--- request body ---
{"handle":"qa-b4daa1472180","password":"****"}

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f809683-0f6f-46bd-b16c-7a0d4ba227e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a4c9ce70-b85c-4c50-a1de-271b07e761ca"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2941428d-045f-4ca5-961b-e10223f44a14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2941428d-045f-4ca5-961b-e10223f44a14
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ab3124accfc2","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2941428d-045f-4ca5-961b-e10223f44a14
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
Location: /v1/conversations/cnv_bb4bce1b-49fd-4ad6-97ce-2e3cb174f786
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bb4bce1b-49fd-4ad6-97ce-2e3cb174f786","subject":"Error contract","status":"open","region":"eu","participants":["qa-b4daa1472180","qa-ab3124accfc2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.582737294Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_bb4bce1b-49fd-4ad6-97ce-2e3cb174f786/messages
correlation: qa-7e3d6bc9-7c69-420d-827d-7983414a1ad7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e3d6bc9-7c69-420d-827d-7983414a1ad7
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7e3d6bc9-7c69-420d-827d-7983414a1ad7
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_bb4bce1b-49fd-4ad6-97ce-2e3cb174f786/messages","correlationId":"qa-7e3d6bc9-7c69-420d-827d-7983414a1ad7","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-11dc78a2-ec33-487f-8285-11ce6da32c35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11dc78a2-ec33-487f-8285-11ce6da32c35
Content-Type: application/json

--- request body ---
{"handle":"qa-ab3124accfc2","password":"****"}

--- response: 200 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-11dc78a2-ec33-487f-8285-11ce6da32c35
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c660f2ca-402c-4506-ba2e-8aad895cbedb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a3dcbe6d-c52d-477f-a06f-9210e70f3f13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3dcbe6d-c52d-477f-a06f-9210e70f3f13
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a3dcbe6d-c52d-477f-a06f-9210e70f3f13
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
correlation: qa-97f3b60a-00b0-4018-a7b0-867441bce867

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97f3b60a-00b0-4018-a7b0-867441bce867
Content-Type: application/json

--- request body ---
{"handle":"qa-ab3124accfc2","password":"****"}

--- response: 401 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-97f3b60a-00b0-4018-a7b0-867441bce867
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-97f3b60a-00b0-4018-a7b0-867441bce867"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-823c9c78-a61a-478f-8382-a89c46a4348d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-823c9c78-a61a-478f-8382-a89c46a4348d
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-823c9c78-a61a-478f-8382-a89c46a4348d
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
correlation: qa-2587e0c0-8ec9-4acf-a057-4d25193595a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2587e0c0-8ec9-4acf-a057-4d25193595a6
Content-Type: application/json

--- request body ---
{"handle":"qa-b4daa1472180","password":"****"}

--- response: 401 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2587e0c0-8ec9-4acf-a057-4d25193595a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2587e0c0-8ec9-4acf-a057-4d25193595a6"}
```
