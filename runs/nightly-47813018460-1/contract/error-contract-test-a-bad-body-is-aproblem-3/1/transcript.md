# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-0c55f13b-145d-40fc-9a93-c1dc0b2ffa6d` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-d3501236-6aa5-4307-8273-a813d234d555` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-71872771-0b62-4c23-9214-4df06b42b2e1` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-2d9f34f4-9759-414f-af46-5f5544cff929` |
| 5 | `POST /v1/accounts` | 400 | 30 | `qa-048d2827-0941-48c9-b14e-2cb305fd80f6` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-5adc98cc-2221-4f42-8159-6d5d03b3e9e8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-c13e6e3b-fb58-4640-afbd-b62fddad6506` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-c3f7a3ac-6b72-44b9-8349-602b7446a2bd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-510f11dd-f873-4e12-b7a9-24e7fa2d866c` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-0da0ecec-5ccb-4587-9ea1-c882b41de5f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c55f13b-145d-40fc-9a93-c1dc0b2ffa6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c55f13b-145d-40fc-9a93-c1dc0b2ffa6d
Content-Type: application/json

--- request body ---
{"handle":"qa-ed1aa092136c","displayName":"QA ed1aa092136c","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c55f13b-145d-40fc-9a93-c1dc0b2ffa6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Location: /v1/accounts/qa-ed1aa092136c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_717728ba-c493-4549-a399-0041585eef6f","handle":"qa-ed1aa092136c","displayName":"QA ed1aa092136c","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.369618839Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d3501236-6aa5-4307-8273-a813d234d555

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3501236-6aa5-4307-8273-a813d234d555
Content-Type: application/json

--- request body ---
{"handle":"qa-07cdaa035657","displayName":"QA 07cdaa035657","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3501236-6aa5-4307-8273-a813d234d555
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Location: /v1/accounts/qa-07cdaa035657
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0866790a-9552-4088-b060-2c77f61a5cfb","handle":"qa-07cdaa035657","displayName":"QA 07cdaa035657","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.458071287Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-71872771-0b62-4c23-9214-4df06b42b2e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71872771-0b62-4c23-9214-4df06b42b2e1
Content-Type: application/json

--- request body ---
{"handle":"qa-ed1aa092136c","password":"****"}

--- response: 200 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-71872771-0b62-4c23-9214-4df06b42b2e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_717728ba-c493-4549-a399-0041585eef6f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2d9f34f4-9759-414f-af46-5f5544cff929

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d9f34f4-9759-414f-af46-5f5544cff929
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-07cdaa035657","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d9f34f4-9759-414f-af46-5f5544cff929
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
Location: /v1/conversations/cnv_1c903322-bbb0-4e95-a402-26615ae495df
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1c903322-bbb0-4e95-a402-26615ae495df","subject":"Error contract","status":"open","region":"eu","participants":["qa-ed1aa092136c","qa-07cdaa035657"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.555010379Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-048d2827-0941-48c9-b14e-2cb305fd80f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-048d2827-0941-48c9-b14e-2cb305fd80f6
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-048d2827-0941-48c9-b14e-2cb305fd80f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-048d2827-0941-48c9-b14e-2cb305fd80f6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5adc98cc-2221-4f42-8159-6d5d03b3e9e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5adc98cc-2221-4f42-8159-6d5d03b3e9e8
Content-Type: application/json

--- request body ---
{"handle":"qa-07cdaa035657","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5adc98cc-2221-4f42-8159-6d5d03b3e9e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0866790a-9552-4088-b060-2c77f61a5cfb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c13e6e3b-fb58-4640-afbd-b62fddad6506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c13e6e3b-fb58-4640-afbd-b62fddad6506
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c13e6e3b-fb58-4640-afbd-b62fddad6506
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
correlation: qa-c3f7a3ac-6b72-44b9-8349-602b7446a2bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3f7a3ac-6b72-44b9-8349-602b7446a2bd
Content-Type: application/json

--- request body ---
{"handle":"qa-07cdaa035657","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3f7a3ac-6b72-44b9-8349-602b7446a2bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c3f7a3ac-6b72-44b9-8349-602b7446a2bd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-510f11dd-f873-4e12-b7a9-24e7fa2d866c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-510f11dd-f873-4e12-b7a9-24e7fa2d866c
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-510f11dd-f873-4e12-b7a9-24e7fa2d866c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-0da0ecec-5ccb-4587-9ea1-c882b41de5f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0da0ecec-5ccb-4587-9ea1-c882b41de5f6
Content-Type: application/json

--- request body ---
{"handle":"qa-ed1aa092136c","password":"****"}

--- response: 401 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0da0ecec-5ccb-4587-9ea1-c882b41de5f6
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0da0ecec-5ccb-4587-9ea1-c882b41de5f6"}
```
