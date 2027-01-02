# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-e61cc28e-be11-4253-9386-6c1ec45ab3f5` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-6d0aeeec-dbf9-49b3-84f3-13b15f3930bd` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-0d094a77-28ce-4b3e-8ac2-c285d746f5bf` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-0bbfb954-9d60-40e9-bf55-b8a9d55e2a43` |
| 5 | `PATCH /v1/accounts/me` | 422 | 7 | `qa-54aca5b2-3967-475f-9b37-36e92e96049c` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-65bdd2a0-4e7b-4c1f-8dca-74f86ee47b6a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f6896784-44bd-4490-a063-5e1006a924a5` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-24e60265-130b-4a8d-936f-c41f8e1535a1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-f3160c23-547a-40b7-8237-265a41939195` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-8be49fa3-3c0c-412e-ba92-296eb6ddc500` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e61cc28e-be11-4253-9386-6c1ec45ab3f5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e61cc28e-be11-4253-9386-6c1ec45ab3f5
Content-Type: application/json

--- request body ---
{"handle":"qa-bffabaaf4cf6","displayName":"QA bffabaaf4cf6","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e61cc28e-be11-4253-9386-6c1ec45ab3f5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Location: /v1/accounts/qa-bffabaaf4cf6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c614509d-a1d0-4365-b10a-3a8b407ba131","handle":"qa-bffabaaf4cf6","displayName":"QA bffabaaf4cf6","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.417022956Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6d0aeeec-dbf9-49b3-84f3-13b15f3930bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d0aeeec-dbf9-49b3-84f3-13b15f3930bd
Content-Type: application/json

--- request body ---
{"handle":"qa-bd7f0aba5161","displayName":"QA bd7f0aba5161","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d0aeeec-dbf9-49b3-84f3-13b15f3930bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Location: /v1/accounts/qa-bd7f0aba5161
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5d9f34dd-5676-4877-a843-2cbad8ce9df8","handle":"qa-bd7f0aba5161","displayName":"QA bd7f0aba5161","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.454625701Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0d094a77-28ce-4b3e-8ac2-c285d746f5bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d094a77-28ce-4b3e-8ac2-c285d746f5bf
Content-Type: application/json

--- request body ---
{"handle":"qa-bffabaaf4cf6","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d094a77-28ce-4b3e-8ac2-c285d746f5bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c614509d-a1d0-4365-b10a-3a8b407ba131"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0bbfb954-9d60-40e9-bf55-b8a9d55e2a43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bbfb954-9d60-40e9-bf55-b8a9d55e2a43
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bd7f0aba5161","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bbfb954-9d60-40e9-bf55-b8a9d55e2a43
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
Location: /v1/conversations/cnv_c6d8445b-f8de-4fec-a560-74b54392bf93
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c6d8445b-f8de-4fec-a560-74b54392bf93","subject":"Error contract","status":"open","region":"eu","participants":["qa-bffabaaf4cf6","qa-bd7f0aba5161"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.516366356Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-54aca5b2-3967-475f-9b37-36e92e96049c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54aca5b2-3967-475f-9b37-36e92e96049c
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54aca5b2-3967-475f-9b37-36e92e96049c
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-54aca5b2-3967-475f-9b37-36e92e96049c","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-65bdd2a0-4e7b-4c1f-8dca-74f86ee47b6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65bdd2a0-4e7b-4c1f-8dca-74f86ee47b6a
Content-Type: application/json

--- request body ---
{"handle":"qa-bd7f0aba5161","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-65bdd2a0-4e7b-4c1f-8dca-74f86ee47b6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5d9f34dd-5676-4877-a843-2cbad8ce9df8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6896784-44bd-4490-a063-5e1006a924a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6896784-44bd-4490-a063-5e1006a924a5
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6896784-44bd-4490-a063-5e1006a924a5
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
correlation: qa-24e60265-130b-4a8d-936f-c41f8e1535a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24e60265-130b-4a8d-936f-c41f8e1535a1
Content-Type: application/json

--- request body ---
{"handle":"qa-bd7f0aba5161","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24e60265-130b-4a8d-936f-c41f8e1535a1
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-24e60265-130b-4a8d-936f-c41f8e1535a1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3160c23-547a-40b7-8237-265a41939195

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3160c23-547a-40b7-8237-265a41939195
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3160c23-547a-40b7-8237-265a41939195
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
correlation: qa-8be49fa3-3c0c-412e-ba92-296eb6ddc500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8be49fa3-3c0c-412e-ba92-296eb6ddc500
Content-Type: application/json

--- request body ---
{"handle":"qa-bffabaaf4cf6","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8be49fa3-3c0c-412e-ba92-296eb6ddc500
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8be49fa3-3c0c-412e-ba92-296eb6ddc500"}
```
