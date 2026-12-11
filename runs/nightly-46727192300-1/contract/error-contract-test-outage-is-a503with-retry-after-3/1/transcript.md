# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-acc9eae7-c735-46ce-8e2b-7d776e7012c7` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-0ded475b-9f34-4003-a9e6-799098b08626` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-48fd3033-8f8d-41b5-98b1-6d4e47dee22e` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-781b2cc6-3a57-435b-bb0a-2f72f8e4d632` |
| 5 | `PATCH /v1/accounts/me` | 503 | 28 | `qa-d8a70f1f-570e-4543-a7fe-84533f4e4997` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-d5e2ebf9-3b65-40fc-a0ac-c62078f7db4d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 34 | `qa-2e76ed91-1aaa-4bab-84fa-1e1c09acd1a0` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-3ac64d25-71e0-4a3a-aa1e-0d8db904052f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 68 | `qa-f7f139f4-47e1-4505-86cc-cbdf8e2d87e5` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-cfdd31a5-2d45-4c76-bc4d-e2e739cd9a8b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-acc9eae7-c735-46ce-8e2b-7d776e7012c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acc9eae7-c735-46ce-8e2b-7d776e7012c7
Content-Type: application/json

--- request body ---
{"handle":"qa-330428765863","displayName":"QA 330428765863","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-acc9eae7-c735-46ce-8e2b-7d776e7012c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-330428765863
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62a0db6d-712d-4945-b58b-6ab1c249d8b8","handle":"qa-330428765863","displayName":"QA 330428765863","region":"eu","role":"user","createdAt":"2026-12-01T19:31:39.979194517Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0ded475b-9f34-4003-a9e6-799098b08626

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ded475b-9f34-4003-a9e6-799098b08626
Content-Type: application/json

--- request body ---
{"handle":"qa-9492d157f330","displayName":"QA 9492d157f330","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ded475b-9f34-4003-a9e6-799098b08626
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-9492d157f330
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3051eed4-438b-4ad0-abfb-a1f4a4d342e8","handle":"qa-9492d157f330","displayName":"QA 9492d157f330","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.044417945Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-48fd3033-8f8d-41b5-98b1-6d4e47dee22e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48fd3033-8f8d-41b5-98b1-6d4e47dee22e
Content-Type: application/json

--- request body ---
{"handle":"qa-330428765863","password":"****"}

--- response: 200 in 65 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-48fd3033-8f8d-41b5-98b1-6d4e47dee22e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62a0db6d-712d-4945-b58b-6ab1c249d8b8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-781b2cc6-3a57-435b-bb0a-2f72f8e4d632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-781b2cc6-3a57-435b-bb0a-2f72f8e4d632
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9492d157f330","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-781b2cc6-3a57-435b-bb0a-2f72f8e4d632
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
Location: /v1/conversations/cnv_f0f6ec55-879a-4405-b4ee-d1f73cf1981d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f0f6ec55-879a-4405-b4ee-d1f73cf1981d","subject":"Error contract","status":"open","region":"eu","participants":["qa-330428765863","qa-9492d157f330"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.156950864Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-d8a70f1f-570e-4543-a7fe-84533f4e4997

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 7ef4956f-edf6-4adb-b4ec-a41ae2d090c1
X-Correlation-Id: qa-d8a70f1f-570e-4543-a7fe-84533f4e4997
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8a70f1f-570e-4543-a7fe-84533f4e4997
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-d8a70f1f-570e-4543-a7fe-84533f4e4997"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d5e2ebf9-3b65-40fc-a0ac-c62078f7db4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5e2ebf9-3b65-40fc-a0ac-c62078f7db4d
Content-Type: application/json

--- request body ---
{"handle":"qa-9492d157f330","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5e2ebf9-3b65-40fc-a0ac-c62078f7db4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3051eed4-438b-4ad0-abfb-a1f4a4d342e8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2e76ed91-1aaa-4bab-84fa-1e1c09acd1a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e76ed91-1aaa-4bab-84fa-1e1c09acd1a0
Content-Type: application/json

--- response: 204 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2e76ed91-1aaa-4bab-84fa-1e1c09acd1a0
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
correlation: qa-3ac64d25-71e0-4a3a-aa1e-0d8db904052f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ac64d25-71e0-4a3a-aa1e-0d8db904052f
Content-Type: application/json

--- request body ---
{"handle":"qa-9492d157f330","password":"****"}

--- response: 401 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3ac64d25-71e0-4a3a-aa1e-0d8db904052f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3ac64d25-71e0-4a3a-aa1e-0d8db904052f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7f139f4-47e1-4505-86cc-cbdf8e2d87e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7f139f4-47e1-4505-86cc-cbdf8e2d87e5
Content-Type: application/json

--- response: 204 in 68 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7f139f4-47e1-4505-86cc-cbdf8e2d87e5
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
correlation: qa-cfdd31a5-2d45-4c76-bc4d-e2e739cd9a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfdd31a5-2d45-4c76-bc4d-e2e739cd9a8b
Content-Type: application/json

--- request body ---
{"handle":"qa-330428765863","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfdd31a5-2d45-4c76-bc4d-e2e739cd9a8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cfdd31a5-2d45-4c76-bc4d-e2e739cd9a8b"}
```
