# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-73a8adf8-47a3-4ee7-9a33-43c5bf98ae0e` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-e40444e3-184b-46ad-9332-70c971e30e57` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-7f9dc26c-a3b9-40ec-ad55-227cf3b56d52` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-0220d634-b64e-4a54-927f-1d1040d340bc` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 19 | `qa-8264d10c-666d-48e9-af8d-1134a7433838` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-076f6aa1-d031-4868-a815-db1c943cb9f3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 67 | `qa-64f8a92f-0b50-4f16-8c1c-29a1da765d96` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-ffa3a4d5-7f8a-4290-ac64-1c96517c022a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 50 | `qa-96769504-76ef-489c-b19e-dc9ec827883e` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-ad2d9794-9e7e-4488-b711-cc4bb0630b99` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-73a8adf8-47a3-4ee7-9a33-43c5bf98ae0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73a8adf8-47a3-4ee7-9a33-43c5bf98ae0e
Content-Type: application/json

--- request body ---
{"handle":"qa-700e421d2ddb","displayName":"QA 700e421d2ddb","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-73a8adf8-47a3-4ee7-9a33-43c5bf98ae0e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Location: /v1/accounts/qa-700e421d2ddb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c1005c1-c3b6-437b-a9cc-1a4f6fc630be","handle":"qa-700e421d2ddb","displayName":"QA 700e421d2ddb","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.186969024Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e40444e3-184b-46ad-9332-70c971e30e57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e40444e3-184b-46ad-9332-70c971e30e57
Content-Type: application/json

--- request body ---
{"handle":"qa-aecc67d4484b","displayName":"QA aecc67d4484b","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e40444e3-184b-46ad-9332-70c971e30e57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Location: /v1/accounts/qa-aecc67d4484b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_899dacbb-f1a9-4acc-b824-841c796e90e0","handle":"qa-aecc67d4484b","displayName":"QA aecc67d4484b","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.236532229Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7f9dc26c-a3b9-40ec-ad55-227cf3b56d52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f9dc26c-a3b9-40ec-ad55-227cf3b56d52
Content-Type: application/json

--- request body ---
{"handle":"qa-700e421d2ddb","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f9dc26c-a3b9-40ec-ad55-227cf3b56d52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c1005c1-c3b6-437b-a9cc-1a4f6fc630be"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0220d634-b64e-4a54-927f-1d1040d340bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0220d634-b64e-4a54-927f-1d1040d340bc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-aecc67d4484b","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-0220d634-b64e-4a54-927f-1d1040d340bc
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
Location: /v1/conversations/cnv_901f55c8-3214-40d9-a618-fcc0caee7359
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_901f55c8-3214-40d9-a618-fcc0caee7359","subject":"Error contract","status":"open","region":"eu","participants":["qa-700e421d2ddb","qa-aecc67d4484b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:14.350697146Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_901f55c8-3214-40d9-a618-fcc0caee7359/messages
correlation: qa-8264d10c-666d-48e9-af8d-1134a7433838

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 2869af73-83b9-4ca0-8d7f-7d88e2b3c886
X-Correlation-Id: qa-8264d10c-666d-48e9-af8d-1134a7433838
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8264d10c-666d-48e9-af8d-1134a7433838
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_901f55c8-3214-40d9-a618-fcc0caee7359/messages","correlationId":"qa-8264d10c-666d-48e9-af8d-1134a7433838"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-076f6aa1-d031-4868-a815-db1c943cb9f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076f6aa1-d031-4868-a815-db1c943cb9f3
Content-Type: application/json

--- request body ---
{"handle":"qa-aecc67d4484b","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-076f6aa1-d031-4868-a815-db1c943cb9f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_899dacbb-f1a9-4acc-b824-841c796e90e0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-64f8a92f-0b50-4f16-8c1c-29a1da765d96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64f8a92f-0b50-4f16-8c1c-29a1da765d96
Content-Type: application/json

--- response: 204 in 67 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-64f8a92f-0b50-4f16-8c1c-29a1da765d96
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
correlation: qa-ffa3a4d5-7f8a-4290-ac64-1c96517c022a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffa3a4d5-7f8a-4290-ac64-1c96517c022a
Content-Type: application/json

--- request body ---
{"handle":"qa-aecc67d4484b","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ffa3a4d5-7f8a-4290-ac64-1c96517c022a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ffa3a4d5-7f8a-4290-ac64-1c96517c022a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-96769504-76ef-489c-b19e-dc9ec827883e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96769504-76ef-489c-b19e-dc9ec827883e
Content-Type: application/json

--- response: 204 in 50 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-96769504-76ef-489c-b19e-dc9ec827883e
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
correlation: qa-ad2d9794-9e7e-4488-b711-cc4bb0630b99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad2d9794-9e7e-4488-b711-cc4bb0630b99
Content-Type: application/json

--- request body ---
{"handle":"qa-700e421d2ddb","password":"****"}

--- response: 401 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad2d9794-9e7e-4488-b711-cc4bb0630b99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad2d9794-9e7e-4488-b711-cc4bb0630b99"}
```
