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
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-54a8b50b-8738-4c86-8671-cdb430d1682a` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-ffcd4d42-60f3-4094-986b-e02b28dee03b` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-4ad983ba-705a-4cc7-addd-589be86c6f8c` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-24f67a86-5db6-4c28-9e83-672cf99270e5` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 19 | `qa-9e16d873-ecd7-4b2f-a9b2-6e979157f83a` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-71ab22c4-a21d-4b6c-8b5c-3688e7b313d2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-491b9442-1801-498f-a8c5-788fd8442a97` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-2f6099a1-9259-44b5-9e32-9d496f068532` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-d51814ab-9b4a-4ec7-9060-5a9c5906ab6e` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-02e1e02d-52cb-4342-9934-b7b355b5b6b8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-54a8b50b-8738-4c86-8671-cdb430d1682a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54a8b50b-8738-4c86-8671-cdb430d1682a
Content-Type: application/json

--- request body ---
{"handle":"qa-bcc5c69ca6bf","displayName":"QA bcc5c69ca6bf","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-54a8b50b-8738-4c86-8671-cdb430d1682a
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
Location: /v1/accounts/qa-bcc5c69ca6bf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fcd80502-aee6-40fe-aaec-71e83386d7ca","handle":"qa-bcc5c69ca6bf","displayName":"QA bcc5c69ca6bf","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.732212174Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ffcd4d42-60f3-4094-986b-e02b28dee03b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffcd4d42-60f3-4094-986b-e02b28dee03b
Content-Type: application/json

--- request body ---
{"handle":"qa-f87c5bee1ad6","displayName":"QA f87c5bee1ad6","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffcd4d42-60f3-4094-986b-e02b28dee03b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Location: /v1/accounts/qa-f87c5bee1ad6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96ac3213-db37-4c66-b410-0e64a1f5549d","handle":"qa-f87c5bee1ad6","displayName":"QA f87c5bee1ad6","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.778600011Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4ad983ba-705a-4cc7-addd-589be86c6f8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ad983ba-705a-4cc7-addd-589be86c6f8c
Content-Type: application/json

--- request body ---
{"handle":"qa-bcc5c69ca6bf","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ad983ba-705a-4cc7-addd-589be86c6f8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fcd80502-aee6-40fe-aaec-71e83386d7ca"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-24f67a86-5db6-4c28-9e83-672cf99270e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24f67a86-5db6-4c28-9e83-672cf99270e5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f87c5bee1ad6","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-24f67a86-5db6-4c28-9e83-672cf99270e5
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
Location: /v1/conversations/cnv_f571c79c-85e7-440f-87d7-554c11ba1c1c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f571c79c-85e7-440f-87d7-554c11ba1c1c","subject":"Error contract","status":"open","region":"eu","participants":["qa-bcc5c69ca6bf","qa-f87c5bee1ad6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.835042026Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f571c79c-85e7-440f-87d7-554c11ba1c1c/messages
correlation: qa-9e16d873-ecd7-4b2f-a9b2-6e979157f83a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e16d873-ecd7-4b2f-a9b2-6e979157f83a
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e16d873-ecd7-4b2f-a9b2-6e979157f83a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_f571c79c-85e7-440f-87d7-554c11ba1c1c/messages","correlationId":"qa-9e16d873-ecd7-4b2f-a9b2-6e979157f83a","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-71ab22c4-a21d-4b6c-8b5c-3688e7b313d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71ab22c4-a21d-4b6c-8b5c-3688e7b313d2
Content-Type: application/json

--- request body ---
{"handle":"qa-f87c5bee1ad6","password":"****"}

--- response: 200 in 53 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-71ab22c4-a21d-4b6c-8b5c-3688e7b313d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96ac3213-db37-4c66-b410-0e64a1f5549d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-491b9442-1801-498f-a8c5-788fd8442a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-491b9442-1801-498f-a8c5-788fd8442a97
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-491b9442-1801-498f-a8c5-788fd8442a97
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
correlation: qa-2f6099a1-9259-44b5-9e32-9d496f068532

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f6099a1-9259-44b5-9e32-9d496f068532
Content-Type: application/json

--- request body ---
{"handle":"qa-f87c5bee1ad6","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f6099a1-9259-44b5-9e32-9d496f068532
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f6099a1-9259-44b5-9e32-9d496f068532"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d51814ab-9b4a-4ec7-9060-5a9c5906ab6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d51814ab-9b4a-4ec7-9060-5a9c5906ab6e
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d51814ab-9b4a-4ec7-9060-5a9c5906ab6e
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
correlation: qa-02e1e02d-52cb-4342-9934-b7b355b5b6b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02e1e02d-52cb-4342-9934-b7b355b5b6b8
Content-Type: application/json

--- request body ---
{"handle":"qa-bcc5c69ca6bf","password":"****"}

--- response: 401 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02e1e02d-52cb-4342-9934-b7b355b5b6b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02e1e02d-52cb-4342-9934-b7b355b5b6b8"}
```
