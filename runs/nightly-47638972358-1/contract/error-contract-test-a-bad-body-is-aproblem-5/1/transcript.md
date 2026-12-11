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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-a4e4ecec-e8b9-43aa-90c5-71527345e90d` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-32f80bf2-90b3-434a-a301-e5b53ad1484c` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-3a56bccf-5c8b-48c5-831d-52fd4ba2d539` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-317a9937-2849-49c2-a0a4-a8639d522f49` |
| 5 | `POST /v1/accounts` | 422 | 12 | `qa-eb981ad6-0f3c-4c63-a12e-c7afae611863` |
| 6 | `POST /v1/auth/token` | 200 | 14 | `qa-1aa78713-0696-4195-8922-3ce3f7577582` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-6b8f3f0d-cf90-448c-b98c-9d6b26c6db3c` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-263d7272-588e-4f20-ba90-917287d77be7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-f1c84617-08cd-4dd8-aedf-1c33041908e4` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-73821cfe-4e5f-4e0d-a803-648a2796fd4b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a4e4ecec-e8b9-43aa-90c5-71527345e90d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4e4ecec-e8b9-43aa-90c5-71527345e90d
Content-Type: application/json

--- request body ---
{"handle":"qa-b754f0fa8316","displayName":"QA b754f0fa8316","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4e4ecec-e8b9-43aa-90c5-71527345e90d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Location: /v1/accounts/qa-b754f0fa8316
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1e8bd6dd-f62e-4c3f-af90-8ef2708cf354","handle":"qa-b754f0fa8316","displayName":"QA b754f0fa8316","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.306276116Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-32f80bf2-90b3-434a-a301-e5b53ad1484c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32f80bf2-90b3-434a-a301-e5b53ad1484c
Content-Type: application/json

--- request body ---
{"handle":"qa-d9981344c2d8","displayName":"QA d9981344c2d8","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-32f80bf2-90b3-434a-a301-e5b53ad1484c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 8
Location: /v1/accounts/qa-d9981344c2d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18df5c47-1560-4223-b404-3c91316abaaa","handle":"qa-d9981344c2d8","displayName":"QA d9981344c2d8","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.332545681Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3a56bccf-5c8b-48c5-831d-52fd4ba2d539

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a56bccf-5c8b-48c5-831d-52fd4ba2d539
Content-Type: application/json

--- request body ---
{"handle":"qa-b754f0fa8316","password":"****"}

--- response: 200 in 43 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a56bccf-5c8b-48c5-831d-52fd4ba2d539
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1e8bd6dd-f62e-4c3f-af90-8ef2708cf354"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-317a9937-2849-49c2-a0a4-a8639d522f49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-317a9937-2849-49c2-a0a4-a8639d522f49
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d9981344c2d8","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-317a9937-2849-49c2-a0a4-a8639d522f49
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
Location: /v1/conversations/cnv_4937f351-6e14-4f11-8a65-65fb0b5dfbf3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4937f351-6e14-4f11-8a65-65fb0b5dfbf3","subject":"Error contract","status":"open","region":"eu","participants":["qa-b754f0fa8316","qa-d9981344c2d8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.428801152Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-eb981ad6-0f3c-4c63-a12e-c7afae611863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb981ad6-0f3c-4c63-a12e-c7afae611863
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb981ad6-0f3c-4c63-a12e-c7afae611863
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-eb981ad6-0f3c-4c63-a12e-c7afae611863","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1aa78713-0696-4195-8922-3ce3f7577582

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1aa78713-0696-4195-8922-3ce3f7577582
Content-Type: application/json

--- request body ---
{"handle":"qa-d9981344c2d8","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-1aa78713-0696-4195-8922-3ce3f7577582
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18df5c47-1560-4223-b404-3c91316abaaa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b8f3f0d-cf90-448c-b98c-9d6b26c6db3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b8f3f0d-cf90-448c-b98c-9d6b26c6db3c
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b8f3f0d-cf90-448c-b98c-9d6b26c6db3c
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
correlation: qa-263d7272-588e-4f20-ba90-917287d77be7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-263d7272-588e-4f20-ba90-917287d77be7
Content-Type: application/json

--- request body ---
{"handle":"qa-d9981344c2d8","password":"****"}

--- response: 401 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-263d7272-588e-4f20-ba90-917287d77be7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-263d7272-588e-4f20-ba90-917287d77be7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f1c84617-08cd-4dd8-aedf-1c33041908e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1c84617-08cd-4dd8-aedf-1c33041908e4
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f1c84617-08cd-4dd8-aedf-1c33041908e4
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
correlation: qa-73821cfe-4e5f-4e0d-a803-648a2796fd4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73821cfe-4e5f-4e0d-a803-648a2796fd4b
Content-Type: application/json

--- request body ---
{"handle":"qa-b754f0fa8316","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73821cfe-4e5f-4e0d-a803-648a2796fd4b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 430
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-73821cfe-4e5f-4e0d-a803-648a2796fd4b"}
```
