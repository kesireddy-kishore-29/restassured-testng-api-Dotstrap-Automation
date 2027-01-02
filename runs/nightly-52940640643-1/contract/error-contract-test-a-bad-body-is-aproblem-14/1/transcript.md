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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-6c1f82ee-d198-4773-9ec6-7fd05c318e15` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-a53a1a6c-91b5-4345-8448-8cf9df7a5271` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-f6a60c08-11f3-4cab-943b-92dea48509b5` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-5ca65d97-bcb0-4375-ba3f-19866780f658` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 21 | `qa-13a27bf4-49b6-4fce-a18a-c282cde0d96f` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-16e76637-8565-478a-9350-7f1715e45dc8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-f86fdf2b-4d50-415a-9585-a91615bad4b8` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-a529dbd5-0f63-4c14-87d4-267a05be4dd6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-191af588-8b90-4000-a663-2ab7e4c9a738` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-ace34faa-f438-4116-965c-b2584598e075` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6c1f82ee-d198-4773-9ec6-7fd05c318e15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c1f82ee-d198-4773-9ec6-7fd05c318e15
Content-Type: application/json

--- request body ---
{"handle":"qa-68cefc93210c","displayName":"QA 68cefc93210c","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c1f82ee-d198-4773-9ec6-7fd05c318e15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Location: /v1/accounts/qa-68cefc93210c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9e35279-c4c0-41bb-b80d-f734fb206aa0","handle":"qa-68cefc93210c","displayName":"QA 68cefc93210c","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.150350086Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a53a1a6c-91b5-4345-8448-8cf9df7a5271

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a53a1a6c-91b5-4345-8448-8cf9df7a5271
Content-Type: application/json

--- request body ---
{"handle":"qa-e3ce5380a1c7","displayName":"QA e3ce5380a1c7","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a53a1a6c-91b5-4345-8448-8cf9df7a5271
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Location: /v1/accounts/qa-e3ce5380a1c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1064e6ef-3c01-44fe-8f9a-2a68fa0706bd","handle":"qa-e3ce5380a1c7","displayName":"QA e3ce5380a1c7","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.191722532Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f6a60c08-11f3-4cab-943b-92dea48509b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6a60c08-11f3-4cab-943b-92dea48509b5
Content-Type: application/json

--- request body ---
{"handle":"qa-68cefc93210c","password":"****"}

--- response: 200 in 55 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6a60c08-11f3-4cab-943b-92dea48509b5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9e35279-c4c0-41bb-b80d-f734fb206aa0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5ca65d97-bcb0-4375-ba3f-19866780f658

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca65d97-bcb0-4375-ba3f-19866780f658
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e3ce5380a1c7","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ca65d97-bcb0-4375-ba3f-19866780f658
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
Location: /v1/conversations/cnv_0d2c31b0-3207-4c3b-bff9-ca2a5c533f75
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0d2c31b0-3207-4c3b-bff9-ca2a5c533f75","subject":"Error contract","status":"open","region":"eu","participants":["qa-68cefc93210c","qa-e3ce5380a1c7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.307985207Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0d2c31b0-3207-4c3b-bff9-ca2a5c533f75/messages
correlation: qa-13a27bf4-49b6-4fce-a18a-c282cde0d96f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13a27bf4-49b6-4fce-a18a-c282cde0d96f
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13a27bf4-49b6-4fce-a18a-c282cde0d96f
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_0d2c31b0-3207-4c3b-bff9-ca2a5c533f75/messages","correlationId":"qa-13a27bf4-49b6-4fce-a18a-c282cde0d96f","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-16e76637-8565-478a-9350-7f1715e45dc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16e76637-8565-478a-9350-7f1715e45dc8
Content-Type: application/json

--- request body ---
{"handle":"qa-e3ce5380a1c7","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-16e76637-8565-478a-9350-7f1715e45dc8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1064e6ef-3c01-44fe-8f9a-2a68fa0706bd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f86fdf2b-4d50-415a-9585-a91615bad4b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f86fdf2b-4d50-415a-9585-a91615bad4b8
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f86fdf2b-4d50-415a-9585-a91615bad4b8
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
correlation: qa-a529dbd5-0f63-4c14-87d4-267a05be4dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a529dbd5-0f63-4c14-87d4-267a05be4dd6
Content-Type: application/json

--- request body ---
{"handle":"qa-e3ce5380a1c7","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a529dbd5-0f63-4c14-87d4-267a05be4dd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a529dbd5-0f63-4c14-87d4-267a05be4dd6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-191af588-8b90-4000-a663-2ab7e4c9a738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-191af588-8b90-4000-a663-2ab7e4c9a738
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-191af588-8b90-4000-a663-2ab7e4c9a738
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
correlation: qa-ace34faa-f438-4116-965c-b2584598e075

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ace34faa-f438-4116-965c-b2584598e075
Content-Type: application/json

--- request body ---
{"handle":"qa-68cefc93210c","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ace34faa-f438-4116-965c-b2584598e075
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ace34faa-f438-4116-965c-b2584598e075"}
```
