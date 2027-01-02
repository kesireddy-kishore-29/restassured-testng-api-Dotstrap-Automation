# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-1846ef0b-16c3-4b1e-99d3-80bdb11424af` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-e4602b3f-a5a2-4cbf-8bfb-7217b6c96370` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-c553320c-3de2-4712-953a-77169501b53d` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-549d9037-cfde-4ffa-9438-6b3a4e0ca15d` |
| 5 | `POST /v1/accounts` | 422 | 33 | `qa-f1ef01e3-308b-4f64-9112-7a12172daa18` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-c8843f83-d1b4-4207-8c77-4fc50ced8334` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-f6b810a2-c8cf-4f74-8f21-560e7e620b82` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-4aed6db8-b84f-42cb-99e6-7a08d1d24e67` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-6c2e5f68-2013-4c36-a3bb-8be8d81dc694` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-2a21bb7b-c659-4023-9ea7-5d5a21865b2c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1846ef0b-16c3-4b1e-99d3-80bdb11424af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1846ef0b-16c3-4b1e-99d3-80bdb11424af
Content-Type: application/json

--- request body ---
{"handle":"qa-e9951b8b3543","displayName":"QA e9951b8b3543","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1846ef0b-16c3-4b1e-99d3-80bdb11424af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Location: /v1/accounts/qa-e9951b8b3543
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0abb548-f39e-4692-9242-4ab77d6d9247","handle":"qa-e9951b8b3543","displayName":"QA e9951b8b3543","region":"eu","role":"user","createdAt":"2027-01-01T09:55:10.960644097Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e4602b3f-a5a2-4cbf-8bfb-7217b6c96370

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4602b3f-a5a2-4cbf-8bfb-7217b6c96370
Content-Type: application/json

--- request body ---
{"handle":"qa-f8e69dc50e4d","displayName":"QA f8e69dc50e4d","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e4602b3f-a5a2-4cbf-8bfb-7217b6c96370
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Location: /v1/accounts/qa-f8e69dc50e4d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99a317c5-3c53-4112-a0ac-349e3198231c","handle":"qa-f8e69dc50e4d","displayName":"QA f8e69dc50e4d","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.021855715Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c553320c-3de2-4712-953a-77169501b53d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c553320c-3de2-4712-953a-77169501b53d
Content-Type: application/json

--- request body ---
{"handle":"qa-e9951b8b3543","password":"****"}

--- response: 200 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c553320c-3de2-4712-953a-77169501b53d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0abb548-f39e-4692-9242-4ab77d6d9247"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-549d9037-cfde-4ffa-9438-6b3a4e0ca15d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-549d9037-cfde-4ffa-9438-6b3a4e0ca15d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f8e69dc50e4d","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-549d9037-cfde-4ffa-9438-6b3a4e0ca15d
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
Location: /v1/conversations/cnv_60dac3a1-4d50-4420-ba24-0847c5a942da
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_60dac3a1-4d50-4420-ba24-0847c5a942da","subject":"Error contract","status":"open","region":"eu","participants":["qa-e9951b8b3543","qa-f8e69dc50e4d"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:11.103908313Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-f1ef01e3-308b-4f64-9112-7a12172daa18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1ef01e3-308b-4f64-9112-7a12172daa18
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1ef01e3-308b-4f64-9112-7a12172daa18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 7
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-f1ef01e3-308b-4f64-9112-7a12172daa18","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c8843f83-d1b4-4207-8c77-4fc50ced8334

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8843f83-d1b4-4207-8c77-4fc50ced8334
Content-Type: application/json

--- request body ---
{"handle":"qa-f8e69dc50e4d","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8843f83-d1b4-4207-8c77-4fc50ced8334
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99a317c5-3c53-4112-a0ac-349e3198231c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6b810a2-c8cf-4f74-8f21-560e7e620b82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6b810a2-c8cf-4f74-8f21-560e7e620b82
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6b810a2-c8cf-4f74-8f21-560e7e620b82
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
correlation: qa-4aed6db8-b84f-42cb-99e6-7a08d1d24e67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aed6db8-b84f-42cb-99e6-7a08d1d24e67
Content-Type: application/json

--- request body ---
{"handle":"qa-f8e69dc50e4d","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4aed6db8-b84f-42cb-99e6-7a08d1d24e67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4aed6db8-b84f-42cb-99e6-7a08d1d24e67"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c2e5f68-2013-4c36-a3bb-8be8d81dc694

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c2e5f68-2013-4c36-a3bb-8be8d81dc694
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c2e5f68-2013-4c36-a3bb-8be8d81dc694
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
correlation: qa-2a21bb7b-c659-4023-9ea7-5d5a21865b2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a21bb7b-c659-4023-9ea7-5d5a21865b2c
Content-Type: application/json

--- request body ---
{"handle":"qa-e9951b8b3543","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a21bb7b-c659-4023-9ea7-5d5a21865b2c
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a21bb7b-c659-4023-9ea7-5d5a21865b2c"}
```
