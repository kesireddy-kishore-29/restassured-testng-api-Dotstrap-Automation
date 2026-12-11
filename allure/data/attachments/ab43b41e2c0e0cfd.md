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
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-e52e4fed-9f13-46fb-af4e-67dab8985e9b` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-69025962-d750-49a7-9afb-8eb6e388db4a` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-7ed6e01e-43e5-4a59-99c5-d34e1ec353c2` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-7e401c34-4059-4da7-ae66-bb72270b5865` |
| 5 | `POST /v1/conversations` | 400 | 20 | `qa-1797ec28-3c19-45fc-ba06-a9673e291513` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-70a4cede-f67a-4c7a-be83-9c685b764d3b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-e138614c-3e8c-47d6-a3d9-ca7f1364cce7` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-0da86fbd-e5c6-45f9-94ed-2a480d71fda2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-65dd9b10-38f0-43ac-bd11-d9e31c2a45d6` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-ce020d37-07f4-4650-9c79-9f8d17e74f3f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e52e4fed-9f13-46fb-af4e-67dab8985e9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e52e4fed-9f13-46fb-af4e-67dab8985e9b
Content-Type: application/json

--- request body ---
{"handle":"qa-503ac4bc9098","displayName":"QA 503ac4bc9098","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e52e4fed-9f13-46fb-af4e-67dab8985e9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 7
Location: /v1/accounts/qa-503ac4bc9098
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f61834e-fc0f-431c-9eee-9d3edc601553","handle":"qa-503ac4bc9098","displayName":"QA 503ac4bc9098","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.982307306Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-69025962-d750-49a7-9afb-8eb6e388db4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69025962-d750-49a7-9afb-8eb6e388db4a
Content-Type: application/json

--- request body ---
{"handle":"qa-0b2bb9d91d66","displayName":"QA 0b2bb9d91d66","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-69025962-d750-49a7-9afb-8eb6e388db4a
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
Location: /v1/accounts/qa-0b2bb9d91d66
X-Served-Region: eu
Content-Length: 181

{"id":"acc_479b15f7-0b90-4082-aaa7-d23d0cbb3a56","handle":"qa-0b2bb9d91d66","displayName":"QA 0b2bb9d91d66","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.034976105Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7ed6e01e-43e5-4a59-99c5-d34e1ec353c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed6e01e-43e5-4a59-99c5-d34e1ec353c2
Content-Type: application/json

--- request body ---
{"handle":"qa-503ac4bc9098","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ed6e01e-43e5-4a59-99c5-d34e1ec353c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f61834e-fc0f-431c-9eee-9d3edc601553"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7e401c34-4059-4da7-ae66-bb72270b5865

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e401c34-4059-4da7-ae66-bb72270b5865
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0b2bb9d91d66","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e401c34-4059-4da7-ae66-bb72270b5865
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
Location: /v1/conversations/cnv_df010677-ee99-4c1d-a383-be6b22d4ab00
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_df010677-ee99-4c1d-a383-be6b22d4ab00","subject":"Error contract","status":"open","region":"eu","participants":["qa-503ac4bc9098","qa-0b2bb9d91d66"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.121881871Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-1797ec28-3c19-45fc-ba06-a9673e291513

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1797ec28-3c19-45fc-ba06-a9673e291513
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1797ec28-3c19-45fc-ba06-a9673e291513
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-1797ec28-3c19-45fc-ba06-a9673e291513"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-70a4cede-f67a-4c7a-be83-9c685b764d3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70a4cede-f67a-4c7a-be83-9c685b764d3b
Content-Type: application/json

--- request body ---
{"handle":"qa-0b2bb9d91d66","password":"****"}

--- response: 200 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-70a4cede-f67a-4c7a-be83-9c685b764d3b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_479b15f7-0b90-4082-aaa7-d23d0cbb3a56"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e138614c-3e8c-47d6-a3d9-ca7f1364cce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e138614c-3e8c-47d6-a3d9-ca7f1364cce7
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e138614c-3e8c-47d6-a3d9-ca7f1364cce7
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
correlation: qa-0da86fbd-e5c6-45f9-94ed-2a480d71fda2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0da86fbd-e5c6-45f9-94ed-2a480d71fda2
Content-Type: application/json

--- request body ---
{"handle":"qa-0b2bb9d91d66","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0da86fbd-e5c6-45f9-94ed-2a480d71fda2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0da86fbd-e5c6-45f9-94ed-2a480d71fda2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65dd9b10-38f0-43ac-bd11-d9e31c2a45d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65dd9b10-38f0-43ac-bd11-d9e31c2a45d6
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65dd9b10-38f0-43ac-bd11-d9e31c2a45d6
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
correlation: qa-ce020d37-07f4-4650-9c79-9f8d17e74f3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce020d37-07f4-4650-9c79-9f8d17e74f3f
Content-Type: application/json

--- request body ---
{"handle":"qa-503ac4bc9098","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce020d37-07f4-4650-9c79-9f8d17e74f3f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce020d37-07f4-4650-9c79-9f8d17e74f3f"}
```
