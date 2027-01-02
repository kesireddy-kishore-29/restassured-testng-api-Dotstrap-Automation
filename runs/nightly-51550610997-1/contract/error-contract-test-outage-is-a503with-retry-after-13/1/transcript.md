# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/balance]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[13]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-eb3990c3-7ea7-426f-8330-7bc3ccb36e23` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-cf421937-c0ce-4eda-a034-b07fe89170ff` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-1db35ec3-73da-42f2-89e4-7cdd969fcb3d` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-bcb694e8-7070-4de4-88a3-a4ccf2ea8689` |
| 5 | `GET /v1/credits/balance` | 503 | 11 | `qa-91b2fd6e-666b-4073-824a-c74cc8b7df02` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-ab12dd53-6d2e-4fde-9732-ac0e823b0b83` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-4936c8b3-4dd4-45cb-a21b-20d9e3200dd6` |
| 8 | `POST /v1/auth/token` | 401 | 37 | `qa-411d9a90-e062-4646-b724-ae14eaf820a3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 57 | `qa-7bf25bfb-245c-4876-b43f-e56d22be7493` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-ad53f0a8-7dc2-4b05-bb6a-352aabd7ee78` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-eb3990c3-7ea7-426f-8330-7bc3ccb36e23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb3990c3-7ea7-426f-8330-7bc3ccb36e23
Content-Type: application/json

--- request body ---
{"handle":"qa-bc9ea179468c","displayName":"QA bc9ea179468c","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb3990c3-7ea7-426f-8330-7bc3ccb36e23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Location: /v1/accounts/qa-bc9ea179468c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ec6205ff-602a-4bf7-a5f5-474c12bf950f","handle":"qa-bc9ea179468c","displayName":"QA bc9ea179468c","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.724793558Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cf421937-c0ce-4eda-a034-b07fe89170ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf421937-c0ce-4eda-a034-b07fe89170ff
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2b31c3e408","displayName":"QA 8b2b31c3e408","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf421937-c0ce-4eda-a034-b07fe89170ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Location: /v1/accounts/qa-8b2b31c3e408
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0a0850e5-42dc-4acf-9815-eafb6c36783e","handle":"qa-8b2b31c3e408","displayName":"QA 8b2b31c3e408","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.781945645Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1db35ec3-73da-42f2-89e4-7cdd969fcb3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1db35ec3-73da-42f2-89e4-7cdd969fcb3d
Content-Type: application/json

--- request body ---
{"handle":"qa-bc9ea179468c","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1db35ec3-73da-42f2-89e4-7cdd969fcb3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ec6205ff-602a-4bf7-a5f5-474c12bf950f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bcb694e8-7070-4de4-88a3-a4ccf2ea8689

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcb694e8-7070-4de4-88a3-a4ccf2ea8689
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8b2b31c3e408","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcb694e8-7070-4de4-88a3-a4ccf2ea8689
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
Location: /v1/conversations/cnv_93013fcb-0bf0-433b-a111-89a2923346f5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_93013fcb-0bf0-433b-a111-89a2923346f5","subject":"Error contract","status":"open","region":"eu","participants":["qa-bc9ea179468c","qa-8b2b31c3e408"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.852520118Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-91b2fd6e-666b-4073-824a-c74cc8b7df02

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 69603e14-9eda-479c-9821-fe98f2751525
X-Correlation-Id: qa-91b2fd6e-666b-4073-824a-c74cc8b7df02
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91b2fd6e-666b-4073-824a-c74cc8b7df02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-91b2fd6e-666b-4073-824a-c74cc8b7df02"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ab12dd53-6d2e-4fde-9732-ac0e823b0b83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab12dd53-6d2e-4fde-9732-ac0e823b0b83
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2b31c3e408","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab12dd53-6d2e-4fde-9732-ac0e823b0b83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0a0850e5-42dc-4acf-9815-eafb6c36783e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4936c8b3-4dd4-45cb-a21b-20d9e3200dd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4936c8b3-4dd4-45cb-a21b-20d9e3200dd6
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4936c8b3-4dd4-45cb-a21b-20d9e3200dd6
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
correlation: qa-411d9a90-e062-4646-b724-ae14eaf820a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-411d9a90-e062-4646-b724-ae14eaf820a3
Content-Type: application/json

--- request body ---
{"handle":"qa-8b2b31c3e408","password":"****"}

--- response: 401 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-411d9a90-e062-4646-b724-ae14eaf820a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-411d9a90-e062-4646-b724-ae14eaf820a3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7bf25bfb-245c-4876-b43f-e56d22be7493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bf25bfb-245c-4876-b43f-e56d22be7493
Content-Type: application/json

--- response: 204 in 57 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7bf25bfb-245c-4876-b43f-e56d22be7493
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
correlation: qa-ad53f0a8-7dc2-4b05-bb6a-352aabd7ee78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad53f0a8-7dc2-4b05-bb6a-352aabd7ee78
Content-Type: application/json

--- request body ---
{"handle":"qa-bc9ea179468c","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad53f0a8-7dc2-4b05-bb6a-352aabd7ee78
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad53f0a8-7dc2-4b05-bb6a-352aabd7ee78"}
```
