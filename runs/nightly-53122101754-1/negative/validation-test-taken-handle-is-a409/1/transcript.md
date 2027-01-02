# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 395 | `qa-e0b9c42f-9a19-4883-81a6-4c7c0cdf0970` |
| 2 | `POST /v1/accounts` | 409 | 14 | `qa-52009980-f68d-44cd-9d72-4189fb450c81` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-889676ad-f3f5-45fa-b4e2-77dd6473f3e4` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f6dac4e9-525d-471f-8403-5334a02ca624` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-d4b73941-e7d1-4ae2-a007-edeb630d0cf1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0b9c42f-9a19-4883-81a6-4c7c0cdf0970

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0b9c42f-9a19-4883-81a6-4c7c0cdf0970
Content-Type: application/json

--- request body ---
{"handle":"qa-2ec9385b2293","displayName":"QA 2ec9385b2293","password":"****","region":"eu"}

--- response: 201 in 395 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0b9c42f-9a19-4883-81a6-4c7c0cdf0970
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-2ec9385b2293
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f10b5113-59a6-4ec7-8248-a6c2f9c224cd","handle":"qa-2ec9385b2293","displayName":"QA 2ec9385b2293","region":"eu","role":"user","createdAt":"2027-01-01T09:55:06.639534969Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-52009980-f68d-44cd-9d72-4189fb450c81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52009980-f68d-44cd-9d72-4189fb450c81
Content-Type: application/json

--- request body ---
{"handle":"qa-2ec9385b2293","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:06 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-52009980-f68d-44cd-9d72-4189fb450c81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-2ec9385b2293' is in use.","instance":"/v1/accounts","correlationId":"qa-52009980-f68d-44cd-9d72-4189fb450c81"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-889676ad-f3f5-45fa-b4e2-77dd6473f3e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-889676ad-f3f5-45fa-b4e2-77dd6473f3e4
Content-Type: application/json

--- request body ---
{"handle":"qa-2ec9385b2293","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-889676ad-f3f5-45fa-b4e2-77dd6473f3e4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f10b5113-59a6-4ec7-8248-a6c2f9c224cd"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6dac4e9-525d-471f-8403-5334a02ca624

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6dac4e9-525d-471f-8403-5334a02ca624
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6dac4e9-525d-471f-8403-5334a02ca624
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d4b73941-e7d1-4ae2-a007-edeb630d0cf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4b73941-e7d1-4ae2-a007-edeb630d0cf1
Content-Type: application/json

--- request body ---
{"handle":"qa-2ec9385b2293","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:07 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4b73941-e7d1-4ae2-a007-edeb630d0cf1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4b73941-e7d1-4ae2-a007-edeb630d0cf1"}
```
