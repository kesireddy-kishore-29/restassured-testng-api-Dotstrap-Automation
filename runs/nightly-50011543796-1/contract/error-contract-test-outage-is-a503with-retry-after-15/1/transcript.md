# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-c9bba70b-f562-4ec6-b7e7-40bafc3e2434` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-4d62e1a3-960e-410d-bc4d-2de22f2e87cc` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-c6f04a48-8be9-4a2f-b98a-26488311fe60` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-4191c3be-0d72-4ed1-8c55-e67a9393cc25` |
| 5 | `POST /v1/credits/purchases` | 503 | 12 | `qa-e03bd06d-bd71-4e7a-b59d-ebfb208c4162` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-4e7dbc9b-9240-46da-9e69-d14a9fd69471` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-a325d143-bd8e-47c1-8f6f-7b3c7f642df6` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-ec2f2a67-0f09-47cd-a519-6f6de3df1656` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-b3b3c4c5-ea5c-4b14-8eb8-7f854dd5036e` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-772ccee7-bfb5-40f2-98aa-d22b7f1652a3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9bba70b-f562-4ec6-b7e7-40bafc3e2434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9bba70b-f562-4ec6-b7e7-40bafc3e2434
Content-Type: application/json

--- request body ---
{"handle":"qa-c3537ccf6ced","displayName":"QA c3537ccf6ced","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9bba70b-f562-4ec6-b7e7-40bafc3e2434
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 6
Location: /v1/accounts/qa-c3537ccf6ced
X-Served-Region: eu
Content-Length: 181

{"id":"acc_93246d62-f56b-4afc-8471-46db29c62ea3","handle":"qa-c3537ccf6ced","displayName":"QA c3537ccf6ced","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.025657552Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4d62e1a3-960e-410d-bc4d-2de22f2e87cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d62e1a3-960e-410d-bc4d-2de22f2e87cc
Content-Type: application/json

--- request body ---
{"handle":"qa-749cc982fc71","displayName":"QA 749cc982fc71","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d62e1a3-960e-410d-bc4d-2de22f2e87cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 6
Location: /v1/accounts/qa-749cc982fc71
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af4c7b15-6b28-4ef3-95b3-8ef8938640d7","handle":"qa-749cc982fc71","displayName":"QA 749cc982fc71","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.065629462Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c6f04a48-8be9-4a2f-b98a-26488311fe60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6f04a48-8be9-4a2f-b98a-26488311fe60
Content-Type: application/json

--- request body ---
{"handle":"qa-c3537ccf6ced","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6f04a48-8be9-4a2f-b98a-26488311fe60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_93246d62-f56b-4afc-8471-46db29c62ea3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4191c3be-0d72-4ed1-8c55-e67a9393cc25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4191c3be-0d72-4ed1-8c55-e67a9393cc25
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-749cc982fc71","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4191c3be-0d72-4ed1-8c55-e67a9393cc25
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
Location: /v1/conversations/cnv_3136fe9f-46ad-492d-ab6d-1ea3c0b88d4a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3136fe9f-46ad-492d-ab6d-1ea3c0b88d4a","subject":"Error contract","status":"open","region":"eu","participants":["qa-c3537ccf6ced","qa-749cc982fc71"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.118850351Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e03bd06d-bd71-4e7a-b59d-ebfb208c4162

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
Idempotency-Key: qa-b43d396d3e594505b85052ca3a67b7ae
X-Fault-Key: 01162177-82e0-4116-9549-d3c19e0bc6e5
X-Correlation-Id: qa-e03bd06d-bd71-4e7a-b59d-ebfb208c4162
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e03bd06d-bd71-4e7a-b59d-ebfb208c4162
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-e03bd06d-bd71-4e7a-b59d-ebfb208c4162"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4e7dbc9b-9240-46da-9e69-d14a9fd69471

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e7dbc9b-9240-46da-9e69-d14a9fd69471
Content-Type: application/json

--- request body ---
{"handle":"qa-749cc982fc71","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e7dbc9b-9240-46da-9e69-d14a9fd69471
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af4c7b15-6b28-4ef3-95b3-8ef8938640d7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a325d143-bd8e-47c1-8f6f-7b3c7f642df6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a325d143-bd8e-47c1-8f6f-7b3c7f642df6
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a325d143-bd8e-47c1-8f6f-7b3c7f642df6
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
correlation: qa-ec2f2a67-0f09-47cd-a519-6f6de3df1656

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec2f2a67-0f09-47cd-a519-6f6de3df1656
Content-Type: application/json

--- request body ---
{"handle":"qa-749cc982fc71","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec2f2a67-0f09-47cd-a519-6f6de3df1656
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ec2f2a67-0f09-47cd-a519-6f6de3df1656"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3b3c4c5-ea5c-4b14-8eb8-7f854dd5036e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3b3c4c5-ea5c-4b14-8eb8-7f854dd5036e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3b3c4c5-ea5c-4b14-8eb8-7f854dd5036e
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
correlation: qa-772ccee7-bfb5-40f2-98aa-d22b7f1652a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-772ccee7-bfb5-40f2-98aa-d22b7f1652a3
Content-Type: application/json

--- request body ---
{"handle":"qa-c3537ccf6ced","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-772ccee7-bfb5-40f2-98aa-d22b7f1652a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-772ccee7-bfb5-40f2-98aa-d22b7f1652a3"}
```
