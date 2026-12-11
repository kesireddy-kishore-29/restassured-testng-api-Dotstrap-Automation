# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-961a9549-1f7b-4ba1-a2bd-3b985f5b711a` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-2ac3bb9e-924e-47af-9245-b5276c2112c1` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-6041e8cd-8efa-4e07-96eb-21b0f07c62d9` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-32500172-b876-4267-a7a9-963ec8dbe57c` |
| 5 | `DELETE /v1/accounts/me` | 503 | 8 | `qa-55fd16ae-ce62-459c-b00f-1f6df194e9ae` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-d35ccc41-15ff-4912-9189-7d26a0d7c5b6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 37 | `qa-f599667d-ef87-4708-a57d-b5fded3c8599` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-877e2962-a945-40bf-9229-58b245a9bf5a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-27081493-211c-49bd-af37-e86bede67918` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-adba554a-9bcd-48f1-9287-deb7ef435d71` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-961a9549-1f7b-4ba1-a2bd-3b985f5b711a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-961a9549-1f7b-4ba1-a2bd-3b985f5b711a
Content-Type: application/json

--- request body ---
{"handle":"qa-771665bb4099","displayName":"QA 771665bb4099","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-961a9549-1f7b-4ba1-a2bd-3b985f5b711a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 9
Location: /v1/accounts/qa-771665bb4099
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b02db7b2-e9df-43fa-b468-dc35748c65ac","handle":"qa-771665bb4099","displayName":"QA 771665bb4099","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.019798582Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2ac3bb9e-924e-47af-9245-b5276c2112c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ac3bb9e-924e-47af-9245-b5276c2112c1
Content-Type: application/json

--- request body ---
{"handle":"qa-49c623c851c7","displayName":"QA 49c623c851c7","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ac3bb9e-924e-47af-9245-b5276c2112c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 9
Location: /v1/accounts/qa-49c623c851c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2c76246d-f760-4a74-86b7-3cddc1c1e355","handle":"qa-49c623c851c7","displayName":"QA 49c623c851c7","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.050433595Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6041e8cd-8efa-4e07-96eb-21b0f07c62d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6041e8cd-8efa-4e07-96eb-21b0f07c62d9
Content-Type: application/json

--- request body ---
{"handle":"qa-771665bb4099","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6041e8cd-8efa-4e07-96eb-21b0f07c62d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b02db7b2-e9df-43fa-b468-dc35748c65ac"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-32500172-b876-4267-a7a9-963ec8dbe57c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32500172-b876-4267-a7a9-963ec8dbe57c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-49c623c851c7","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-32500172-b876-4267-a7a9-963ec8dbe57c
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
Location: /v1/conversations/cnv_ca2f3864-ea95-4199-9f52-ca79fed593f1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ca2f3864-ea95-4199-9f52-ca79fed593f1","subject":"Error contract","status":"open","region":"eu","participants":["qa-771665bb4099","qa-49c623c851c7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.141923614Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55fd16ae-ce62-459c-b00f-1f6df194e9ae

--- request headers ---
Accept: application/json
X-Fault-Key: 790537c1-6106-43b7-a230-f226f3e4157e
X-Fault: unavailable-once
X-Correlation-Id: qa-55fd16ae-ce62-459c-b00f-1f6df194e9ae
Content-Type: application/json

--- response: 503 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55fd16ae-ce62-459c-b00f-1f6df194e9ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-55fd16ae-ce62-459c-b00f-1f6df194e9ae"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d35ccc41-15ff-4912-9189-7d26a0d7c5b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d35ccc41-15ff-4912-9189-7d26a0d7c5b6
Content-Type: application/json

--- request body ---
{"handle":"qa-49c623c851c7","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d35ccc41-15ff-4912-9189-7d26a0d7c5b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2c76246d-f760-4a74-86b7-3cddc1c1e355"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f599667d-ef87-4708-a57d-b5fded3c8599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f599667d-ef87-4708-a57d-b5fded3c8599
Content-Type: application/json

--- response: 204 in 37 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f599667d-ef87-4708-a57d-b5fded3c8599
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
correlation: qa-877e2962-a945-40bf-9229-58b245a9bf5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-877e2962-a945-40bf-9229-58b245a9bf5a
Content-Type: application/json

--- request body ---
{"handle":"qa-49c623c851c7","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-877e2962-a945-40bf-9229-58b245a9bf5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-877e2962-a945-40bf-9229-58b245a9bf5a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27081493-211c-49bd-af37-e86bede67918

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27081493-211c-49bd-af37-e86bede67918
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27081493-211c-49bd-af37-e86bede67918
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
correlation: qa-adba554a-9bcd-48f1-9287-deb7ef435d71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adba554a-9bcd-48f1-9287-deb7ef435d71
Content-Type: application/json

--- request body ---
{"handle":"qa-771665bb4099","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adba554a-9bcd-48f1-9287-deb7ef435d71
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-adba554a-9bcd-48f1-9287-deb7ef435d71"}
```
