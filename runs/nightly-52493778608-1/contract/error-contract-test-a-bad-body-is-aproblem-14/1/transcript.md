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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-e3bb16d5-8eda-47c8-9ad4-810f7c277ad5` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-24081be1-14ae-4379-9d58-5c6e90fbb7e7` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-243a7553-92da-4ec1-86f4-c9e91d2d1f73` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-fd926cea-95dd-46bf-9c20-4bbc8925c5bb` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 24 | `qa-73d34496-626a-42de-ad1c-ecc57cf574d9` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-3f88d9ea-71a5-4ce6-9658-c0d9f6b3882f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-a125e969-d53a-428c-be6e-d9ab7be016e6` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-20126819-8f91-4a42-99f1-76b117a17ce2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-1eac1fd2-800a-4007-83eb-27aef7123b27` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-745da9cf-8f46-49c3-81ae-3df13dec20c5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e3bb16d5-8eda-47c8-9ad4-810f7c277ad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3bb16d5-8eda-47c8-9ad4-810f7c277ad5
Content-Type: application/json

--- request body ---
{"handle":"qa-1ec94aa8f565","displayName":"QA 1ec94aa8f565","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3bb16d5-8eda-47c8-9ad4-810f7c277ad5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Location: /v1/accounts/qa-1ec94aa8f565
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0329f06-e5c2-4526-99b7-6e4c94b810e9","handle":"qa-1ec94aa8f565","displayName":"QA 1ec94aa8f565","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.318873534Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-24081be1-14ae-4379-9d58-5c6e90fbb7e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24081be1-14ae-4379-9d58-5c6e90fbb7e7
Content-Type: application/json

--- request body ---
{"handle":"qa-73142264a861","displayName":"QA 73142264a861","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-24081be1-14ae-4379-9d58-5c6e90fbb7e7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Location: /v1/accounts/qa-73142264a861
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c15bebc8-d0ea-47aa-970d-d35882e1c47c","handle":"qa-73142264a861","displayName":"QA 73142264a861","region":"eu","role":"user","createdAt":"2026-12-29T09:44:23.352274362Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-243a7553-92da-4ec1-86f4-c9e91d2d1f73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-243a7553-92da-4ec1-86f4-c9e91d2d1f73
Content-Type: application/json

--- request body ---
{"handle":"qa-1ec94aa8f565","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-243a7553-92da-4ec1-86f4-c9e91d2d1f73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0329f06-e5c2-4526-99b7-6e4c94b810e9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fd926cea-95dd-46bf-9c20-4bbc8925c5bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd926cea-95dd-46bf-9c20-4bbc8925c5bb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-73142264a861","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd926cea-95dd-46bf-9c20-4bbc8925c5bb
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
Location: /v1/conversations/cnv_93fab940-c62f-4796-919a-1226d2e3e49f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_93fab940-c62f-4796-919a-1226d2e3e49f","subject":"Error contract","status":"open","region":"eu","participants":["qa-1ec94aa8f565","qa-73142264a861"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:23.414748303Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_93fab940-c62f-4796-919a-1226d2e3e49f/messages
correlation: qa-73d34496-626a-42de-ad1c-ecc57cf574d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73d34496-626a-42de-ad1c-ecc57cf574d9
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73d34496-626a-42de-ad1c-ecc57cf574d9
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_93fab940-c62f-4796-919a-1226d2e3e49f/messages","correlationId":"qa-73d34496-626a-42de-ad1c-ecc57cf574d9","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3f88d9ea-71a5-4ce6-9658-c0d9f6b3882f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f88d9ea-71a5-4ce6-9658-c0d9f6b3882f
Content-Type: application/json

--- request body ---
{"handle":"qa-73142264a861","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f88d9ea-71a5-4ce6-9658-c0d9f6b3882f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c15bebc8-d0ea-47aa-970d-d35882e1c47c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a125e969-d53a-428c-be6e-d9ab7be016e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a125e969-d53a-428c-be6e-d9ab7be016e6
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a125e969-d53a-428c-be6e-d9ab7be016e6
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
correlation: qa-20126819-8f91-4a42-99f1-76b117a17ce2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20126819-8f91-4a42-99f1-76b117a17ce2
Content-Type: application/json

--- request body ---
{"handle":"qa-73142264a861","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20126819-8f91-4a42-99f1-76b117a17ce2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20126819-8f91-4a42-99f1-76b117a17ce2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1eac1fd2-800a-4007-83eb-27aef7123b27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1eac1fd2-800a-4007-83eb-27aef7123b27
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1eac1fd2-800a-4007-83eb-27aef7123b27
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
correlation: qa-745da9cf-8f46-49c3-81ae-3df13dec20c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-745da9cf-8f46-49c3-81ae-3df13dec20c5
Content-Type: application/json

--- request body ---
{"handle":"qa-1ec94aa8f565","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-745da9cf-8f46-49c3-81ae-3df13dec20c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-745da9cf-8f46-49c3-81ae-3df13dec20c5"}
```
