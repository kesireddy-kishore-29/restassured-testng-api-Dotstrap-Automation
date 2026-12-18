# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-5bef8900-a413-4b56-8470-811b7d929059` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-01bb57d5-dbe6-4da3-adc7-7ca2abf3b41f` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-26c4f638-d47d-4de9-982f-cde5a45085b3` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-0fcea6c5-9e55-4150-935c-99216ffad758` |
| 5 | `POST /v1/auth/token` | 400 | 21 | `qa-28ab1ccb-2e61-43fb-b708-cdd20b2892c8` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-5bfee790-f019-4c68-9367-cd870c1d5126` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-325a80be-3b8b-4a5d-8e0c-ce7bbd059eb0` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-bc8051c4-0486-417b-9882-019a2e382ddd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-e1d5c7e6-7976-4b69-926e-9ae9ed50a9f7` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-42061b7b-a038-4746-908a-890433e1d3a0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bef8900-a413-4b56-8470-811b7d929059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bef8900-a413-4b56-8470-811b7d929059
Content-Type: application/json

--- request body ---
{"handle":"qa-3405eb9397d6","displayName":"QA 3405eb9397d6","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bef8900-a413-4b56-8470-811b7d929059
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-3405eb9397d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4291c818-73c3-48e6-81fd-63a9c24e1e10","handle":"qa-3405eb9397d6","displayName":"QA 3405eb9397d6","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.624556133Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-01bb57d5-dbe6-4da3-adc7-7ca2abf3b41f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01bb57d5-dbe6-4da3-adc7-7ca2abf3b41f
Content-Type: application/json

--- request body ---
{"handle":"qa-655d92ea2e42","displayName":"QA 655d92ea2e42","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-01bb57d5-dbe6-4da3-adc7-7ca2abf3b41f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Location: /v1/accounts/qa-655d92ea2e42
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2079f7b4-ce85-456f-a4d9-67eeea4e4c4c","handle":"qa-655d92ea2e42","displayName":"QA 655d92ea2e42","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.677502409Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-26c4f638-d47d-4de9-982f-cde5a45085b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26c4f638-d47d-4de9-982f-cde5a45085b3
Content-Type: application/json

--- request body ---
{"handle":"qa-3405eb9397d6","password":"****"}

--- response: 200 in 40 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-26c4f638-d47d-4de9-982f-cde5a45085b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4291c818-73c3-48e6-81fd-63a9c24e1e10"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0fcea6c5-9e55-4150-935c-99216ffad758

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fcea6c5-9e55-4150-935c-99216ffad758
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-655d92ea2e42","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0fcea6c5-9e55-4150-935c-99216ffad758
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
Location: /v1/conversations/cnv_444bcf8e-f5e1-4afe-8a19-9e7cda2586aa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_444bcf8e-f5e1-4afe-8a19-9e7cda2586aa","subject":"Error contract","status":"open","region":"eu","participants":["qa-3405eb9397d6","qa-655d92ea2e42"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.800614945Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-28ab1ccb-2e61-43fb-b708-cdd20b2892c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28ab1ccb-2e61-43fb-b708-cdd20b2892c8
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28ab1ccb-2e61-43fb-b708-cdd20b2892c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-28ab1ccb-2e61-43fb-b708-cdd20b2892c8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5bfee790-f019-4c68-9367-cd870c1d5126

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bfee790-f019-4c68-9367-cd870c1d5126
Content-Type: application/json

--- request body ---
{"handle":"qa-655d92ea2e42","password":"****"}

--- response: 200 in 35 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bfee790-f019-4c68-9367-cd870c1d5126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2079f7b4-ce85-456f-a4d9-67eeea4e4c4c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-325a80be-3b8b-4a5d-8e0c-ce7bbd059eb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-325a80be-3b8b-4a5d-8e0c-ce7bbd059eb0
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-325a80be-3b8b-4a5d-8e0c-ce7bbd059eb0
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
correlation: qa-bc8051c4-0486-417b-9882-019a2e382ddd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc8051c4-0486-417b-9882-019a2e382ddd
Content-Type: application/json

--- request body ---
{"handle":"qa-655d92ea2e42","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc8051c4-0486-417b-9882-019a2e382ddd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc8051c4-0486-417b-9882-019a2e382ddd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1d5c7e6-7976-4b69-926e-9ae9ed50a9f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1d5c7e6-7976-4b69-926e-9ae9ed50a9f7
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1d5c7e6-7976-4b69-926e-9ae9ed50a9f7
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
correlation: qa-42061b7b-a038-4746-908a-890433e1d3a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42061b7b-a038-4746-908a-890433e1d3a0
Content-Type: application/json

--- request body ---
{"handle":"qa-3405eb9397d6","password":"****"}

--- response: 401 in 39 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42061b7b-a038-4746-908a-890433e1d3a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42061b7b-a038-4746-908a-890433e1d3a0"}
```
