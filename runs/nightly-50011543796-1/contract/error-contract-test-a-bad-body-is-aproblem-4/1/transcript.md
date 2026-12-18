# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-63697528-9895-475e-a8ce-08db8228faa2` |
| 2 | `POST /v1/accounts` | 201 | 76 | `qa-5d938dba-f7f1-428b-8a30-d24e17bdcef0` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-5f5f8ae8-8937-4283-9b30-240e21cd83d5` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-ff309767-e522-47a9-b672-e86cfcc702f6` |
| 5 | `POST /v1/accounts` | 415 | 54 | `qa-0d801d9b-4f75-4603-8811-5f9fd95bf738` |
| 6 | `POST /v1/auth/token` | 200 | 56 | `qa-29a5c1ba-1f44-45db-93cb-e50abf37dfaf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-90c45d98-fa98-4092-bd2c-41f0da4ac124` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-f44e60c7-817a-41e5-90ed-deca5004e2bb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-577acbea-4827-43b9-a725-de3abd7fa684` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-d0d95f56-6745-4c23-af53-3bf33275f6f5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63697528-9895-475e-a8ce-08db8228faa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63697528-9895-475e-a8ce-08db8228faa2
Content-Type: application/json

--- request body ---
{"handle":"qa-32f287327feb","displayName":"QA 32f287327feb","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-63697528-9895-475e-a8ce-08db8228faa2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Location: /v1/accounts/qa-32f287327feb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3c116c02-d386-437e-b093-433ae83e0890","handle":"qa-32f287327feb","displayName":"QA 32f287327feb","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.566861010Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5d938dba-f7f1-428b-8a30-d24e17bdcef0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d938dba-f7f1-428b-8a30-d24e17bdcef0
Content-Type: application/json

--- request body ---
{"handle":"qa-64434ab3ccf6","displayName":"QA 64434ab3ccf6","password":"****","region":"eu"}

--- response: 201 in 76 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d938dba-f7f1-428b-8a30-d24e17bdcef0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Location: /v1/accounts/qa-64434ab3ccf6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_84c89fea-63ec-4f3f-af61-3ff0b8dae1f4","handle":"qa-64434ab3ccf6","displayName":"QA 64434ab3ccf6","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.662252459Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5f5f8ae8-8937-4283-9b30-240e21cd83d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f5f8ae8-8937-4283-9b30-240e21cd83d5
Content-Type: application/json

--- request body ---
{"handle":"qa-32f287327feb","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f5f8ae8-8937-4283-9b30-240e21cd83d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3c116c02-d386-437e-b093-433ae83e0890"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ff309767-e522-47a9-b672-e86cfcc702f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff309767-e522-47a9-b672-e86cfcc702f6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-64434ab3ccf6","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff309767-e522-47a9-b672-e86cfcc702f6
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
Location: /v1/conversations/cnv_53bae43d-e195-49ef-8e6a-a0805334173e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_53bae43d-e195-49ef-8e6a-a0805334173e","subject":"Error contract","status":"open","region":"eu","participants":["qa-32f287327feb","qa-64434ab3ccf6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.819563511Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-0d801d9b-4f75-4603-8811-5f9fd95bf738

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d801d9b-4f75-4603-8811-5f9fd95bf738
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 54 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d801d9b-4f75-4603-8811-5f9fd95bf738
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-0d801d9b-4f75-4603-8811-5f9fd95bf738"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-29a5c1ba-1f44-45db-93cb-e50abf37dfaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29a5c1ba-1f44-45db-93cb-e50abf37dfaf
Content-Type: application/json

--- request body ---
{"handle":"qa-64434ab3ccf6","password":"****"}

--- response: 200 in 56 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-29a5c1ba-1f44-45db-93cb-e50abf37dfaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_84c89fea-63ec-4f3f-af61-3ff0b8dae1f4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90c45d98-fa98-4092-bd2c-41f0da4ac124

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90c45d98-fa98-4092-bd2c-41f0da4ac124
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90c45d98-fa98-4092-bd2c-41f0da4ac124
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
correlation: qa-f44e60c7-817a-41e5-90ed-deca5004e2bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f44e60c7-817a-41e5-90ed-deca5004e2bb
Content-Type: application/json

--- request body ---
{"handle":"qa-64434ab3ccf6","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f44e60c7-817a-41e5-90ed-deca5004e2bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f44e60c7-817a-41e5-90ed-deca5004e2bb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-577acbea-4827-43b9-a725-de3abd7fa684

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-577acbea-4827-43b9-a725-de3abd7fa684
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-577acbea-4827-43b9-a725-de3abd7fa684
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
correlation: qa-d0d95f56-6745-4c23-af53-3bf33275f6f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0d95f56-6745-4c23-af53-3bf33275f6f5
Content-Type: application/json

--- request body ---
{"handle":"qa-32f287327feb","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0d95f56-6745-4c23-af53-3bf33275f6f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0d95f56-6745-4c23-af53-3bf33275f6f5"}
```
