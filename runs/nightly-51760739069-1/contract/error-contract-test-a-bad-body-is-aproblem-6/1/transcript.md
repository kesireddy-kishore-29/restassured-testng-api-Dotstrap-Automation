# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-4647a4d8-c221-43ff-a49c-8cc0afde0805` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-26f71b24-4759-4323-b6f4-f3b869daa23d` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-2d4c6399-06ef-4d59-8e19-caab380fd50d` |
| 4 | `POST /v1/conversations` | 201 | 42 | `qa-35a0e2bb-2544-4007-b5de-7c34c1539ef5` |
| 5 | `PATCH /v1/accounts/me` | 400 | 42 | `qa-018b0f85-05fa-408b-abf5-f06da8756e6d` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-f9a6f98a-20d0-49e6-b0f0-e41f54caf451` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c33ead07-ffa5-4d64-a5eb-471f5001e2d1` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-57e1465a-735f-4ad4-b9d1-0b53ce40d4fb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-2066ec9b-442d-44ea-9ff5-a044e85fd19a` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-f0d66783-67ae-4549-89ed-6a3bef670a74` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4647a4d8-c221-43ff-a49c-8cc0afde0805

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4647a4d8-c221-43ff-a49c-8cc0afde0805
Content-Type: application/json

--- request body ---
{"handle":"qa-163bb0ab5ce9","displayName":"QA 163bb0ab5ce9","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-4647a4d8-c221-43ff-a49c-8cc0afde0805
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Location: /v1/accounts/qa-163bb0ab5ce9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9be91adc-cf91-4756-8a9d-a66638aa0666","handle":"qa-163bb0ab5ce9","displayName":"QA 163bb0ab5ce9","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.509702285Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-26f71b24-4759-4323-b6f4-f3b869daa23d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26f71b24-4759-4323-b6f4-f3b869daa23d
Content-Type: application/json

--- request body ---
{"handle":"qa-4af4a381b5a4","displayName":"QA 4af4a381b5a4","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-26f71b24-4759-4323-b6f4-f3b869daa23d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Location: /v1/accounts/qa-4af4a381b5a4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1515ee50-fd02-4170-989a-9d94629226ca","handle":"qa-4af4a381b5a4","displayName":"QA 4af4a381b5a4","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.591891454Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2d4c6399-06ef-4d59-8e19-caab380fd50d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d4c6399-06ef-4d59-8e19-caab380fd50d
Content-Type: application/json

--- request body ---
{"handle":"qa-163bb0ab5ce9","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d4c6399-06ef-4d59-8e19-caab380fd50d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9be91adc-cf91-4756-8a9d-a66638aa0666"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-35a0e2bb-2544-4007-b5de-7c34c1539ef5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35a0e2bb-2544-4007-b5de-7c34c1539ef5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4af4a381b5a4","subject":"Error contract","message":"Hi"}

--- response: 201 in 42 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-35a0e2bb-2544-4007-b5de-7c34c1539ef5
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
Location: /v1/conversations/cnv_19344c3a-b9b7-4084-af7a-14058a7806cd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_19344c3a-b9b7-4084-af7a-14058a7806cd","subject":"Error contract","status":"open","region":"eu","participants":["qa-163bb0ab5ce9","qa-4af4a381b5a4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.749046008Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-018b0f85-05fa-408b-abf5-f06da8756e6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-018b0f85-05fa-408b-abf5-f06da8756e6d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 42 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-018b0f85-05fa-408b-abf5-f06da8756e6d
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-018b0f85-05fa-408b-abf5-f06da8756e6d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f9a6f98a-20d0-49e6-b0f0-e41f54caf451

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9a6f98a-20d0-49e6-b0f0-e41f54caf451
Content-Type: application/json

--- request body ---
{"handle":"qa-4af4a381b5a4","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9a6f98a-20d0-49e6-b0f0-e41f54caf451
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1515ee50-fd02-4170-989a-9d94629226ca"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c33ead07-ffa5-4d64-a5eb-471f5001e2d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c33ead07-ffa5-4d64-a5eb-471f5001e2d1
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c33ead07-ffa5-4d64-a5eb-471f5001e2d1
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
correlation: qa-57e1465a-735f-4ad4-b9d1-0b53ce40d4fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e1465a-735f-4ad4-b9d1-0b53ce40d4fb
Content-Type: application/json

--- request body ---
{"handle":"qa-4af4a381b5a4","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57e1465a-735f-4ad4-b9d1-0b53ce40d4fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-57e1465a-735f-4ad4-b9d1-0b53ce40d4fb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2066ec9b-442d-44ea-9ff5-a044e85fd19a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2066ec9b-442d-44ea-9ff5-a044e85fd19a
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2066ec9b-442d-44ea-9ff5-a044e85fd19a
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
correlation: qa-f0d66783-67ae-4549-89ed-6a3bef670a74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0d66783-67ae-4549-89ed-6a3bef670a74
Content-Type: application/json

--- request body ---
{"handle":"qa-163bb0ab5ce9","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0d66783-67ae-4549-89ed-6a3bef670a74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0d66783-67ae-4549-89ed-6a3bef670a74"}
```
