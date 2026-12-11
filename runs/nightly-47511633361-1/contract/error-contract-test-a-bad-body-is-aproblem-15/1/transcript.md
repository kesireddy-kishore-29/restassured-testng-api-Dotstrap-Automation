# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-ca443e30-dc30-4900-beb8-9444ced40e12` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-5dbc1adc-2319-4a0f-99da-d6a6af6b0567` |
| 3 | `POST /v1/auth/token` | 200 | 45 | `qa-2cb51b18-1458-44d2-9b4e-32bc833d00a5` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-9329ca8e-dadb-4758-91bf-9bc0b91d0bd7` |
| 5 | `POST /v1/credits/purchases` | 400 | 25 | `qa-aae5e1bf-133d-4e25-ad76-2925ab9cc47e` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-bb715578-3112-450e-99a4-152c2c7b3088` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-8923b408-3527-48a3-8e30-dab363e3c59c` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-89b67eca-e078-4e94-a7e0-1a51f47d645a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-7ffaf543-c78c-4cc6-af48-c01fddae566c` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-0275685f-8470-4900-ae27-d8fb39253a84` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ca443e30-dc30-4900-beb8-9444ced40e12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca443e30-dc30-4900-beb8-9444ced40e12
Content-Type: application/json

--- request body ---
{"handle":"qa-6cb0330b7a7e","displayName":"QA 6cb0330b7a7e","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca443e30-dc30-4900-beb8-9444ced40e12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Location: /v1/accounts/qa-6cb0330b7a7e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac8ee126-4c1f-4826-bd09-3be17e03cc8d","handle":"qa-6cb0330b7a7e","displayName":"QA 6cb0330b7a7e","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.626574523Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5dbc1adc-2319-4a0f-99da-d6a6af6b0567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dbc1adc-2319-4a0f-99da-d6a6af6b0567
Content-Type: application/json

--- request body ---
{"handle":"qa-f7a15185bc64","displayName":"QA f7a15185bc64","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5dbc1adc-2319-4a0f-99da-d6a6af6b0567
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
Location: /v1/accounts/qa-f7a15185bc64
X-Served-Region: eu
Content-Length: 181

{"id":"acc_33dea885-58e0-4da7-b759-5f3beb27acdb","handle":"qa-f7a15185bc64","displayName":"QA f7a15185bc64","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.671472995Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2cb51b18-1458-44d2-9b4e-32bc833d00a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cb51b18-1458-44d2-9b4e-32bc833d00a5
Content-Type: application/json

--- request body ---
{"handle":"qa-6cb0330b7a7e","password":"****"}

--- response: 200 in 45 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cb51b18-1458-44d2-9b4e-32bc833d00a5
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac8ee126-4c1f-4826-bd09-3be17e03cc8d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9329ca8e-dadb-4758-91bf-9bc0b91d0bd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9329ca8e-dadb-4758-91bf-9bc0b91d0bd7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f7a15185bc64","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-9329ca8e-dadb-4758-91bf-9bc0b91d0bd7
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
Location: /v1/conversations/cnv_1cf495f5-684d-4d34-ad58-f412734a2209
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1cf495f5-684d-4d34-ad58-f412734a2209","subject":"Error contract","status":"open","region":"eu","participants":["qa-6cb0330b7a7e","qa-f7a15185bc64"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.738704213Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-aae5e1bf-133d-4e25-ad76-2925ab9cc47e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-da8437e685c54005b9dd5416e9a4cbdf
X-Correlation-Id: qa-aae5e1bf-133d-4e25-ad76-2925ab9cc47e
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aae5e1bf-133d-4e25-ad76-2925ab9cc47e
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-aae5e1bf-133d-4e25-ad76-2925ab9cc47e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bb715578-3112-450e-99a4-152c2c7b3088

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb715578-3112-450e-99a4-152c2c7b3088
Content-Type: application/json

--- request body ---
{"handle":"qa-f7a15185bc64","password":"****"}

--- response: 200 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb715578-3112-450e-99a4-152c2c7b3088
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_33dea885-58e0-4da7-b759-5f3beb27acdb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8923b408-3527-48a3-8e30-dab363e3c59c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8923b408-3527-48a3-8e30-dab363e3c59c
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8923b408-3527-48a3-8e30-dab363e3c59c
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
correlation: qa-89b67eca-e078-4e94-a7e0-1a51f47d645a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89b67eca-e078-4e94-a7e0-1a51f47d645a
Content-Type: application/json

--- request body ---
{"handle":"qa-f7a15185bc64","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89b67eca-e078-4e94-a7e0-1a51f47d645a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-89b67eca-e078-4e94-a7e0-1a51f47d645a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ffaf543-c78c-4cc6-af48-c01fddae566c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ffaf543-c78c-4cc6-af48-c01fddae566c
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ffaf543-c78c-4cc6-af48-c01fddae566c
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
correlation: qa-0275685f-8470-4900-ae27-d8fb39253a84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0275685f-8470-4900-ae27-d8fb39253a84
Content-Type: application/json

--- request body ---
{"handle":"qa-6cb0330b7a7e","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0275685f-8470-4900-ae27-d8fb39253a84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0275685f-8470-4900-ae27-d8fb39253a84"}
```
