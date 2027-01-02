# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 393 | `qa-6a87f542-8d1d-4673-be8f-6ba343ed7e31` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-339eae3d-2f48-4722-88ea-ea5081227e60` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-cd880d8d-a92d-4c9c-a42b-604cb26cb849` |
| 4 | `POST /v1/conversations` | 201 | 53 | `qa-183e5a2c-706f-465a-a559-e74963d7e2b9` |
| 5 | `POST /v1/auth/token` | 503 | 29 | `qa-951c4c61-ccd9-4fbb-8f1f-7704c81f361d` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-4d74ba70-2ff9-493e-9f34-1a97c064b23f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-61d008b9-5e10-4a74-bea1-7246de225aa7` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-e0a27889-4212-4185-984d-28300ca85c0d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-e8cbf58f-f4f8-4b73-b9ba-da19f3ff014b` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-eea87d13-c03b-4835-8666-9187d19dcd96` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6a87f542-8d1d-4673-be8f-6ba343ed7e31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a87f542-8d1d-4673-be8f-6ba343ed7e31
Content-Type: application/json

--- request body ---
{"handle":"qa-86f85bcfd09e","displayName":"QA 86f85bcfd09e","password":"****","region":"eu"}

--- response: 201 in 393 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a87f542-8d1d-4673-be8f-6ba343ed7e31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-86f85bcfd09e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fafcabc3-12a4-44ad-94ba-ae57721144f2","handle":"qa-86f85bcfd09e","displayName":"QA 86f85bcfd09e","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.422354290Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-339eae3d-2f48-4722-88ea-ea5081227e60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-339eae3d-2f48-4722-88ea-ea5081227e60
Content-Type: application/json

--- request body ---
{"handle":"qa-b1dc1341cd0c","displayName":"QA b1dc1341cd0c","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-339eae3d-2f48-4722-88ea-ea5081227e60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-b1dc1341cd0c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f7c0a9f-737b-4c78-91bd-d070de1d98ae","handle":"qa-b1dc1341cd0c","displayName":"QA b1dc1341cd0c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.827484954Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cd880d8d-a92d-4c9c-a42b-604cb26cb849

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd880d8d-a92d-4c9c-a42b-604cb26cb849
Content-Type: application/json

--- request body ---
{"handle":"qa-86f85bcfd09e","password":"****"}

--- response: 200 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd880d8d-a92d-4c9c-a42b-604cb26cb849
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fafcabc3-12a4-44ad-94ba-ae57721144f2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-183e5a2c-706f-465a-a559-e74963d7e2b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-183e5a2c-706f-465a-a559-e74963d7e2b9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b1dc1341cd0c","subject":"Error contract","message":"Hi"}

--- response: 201 in 53 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-183e5a2c-706f-465a-a559-e74963d7e2b9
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
Location: /v1/conversations/cnv_b9a57b65-58ec-4fa7-b6b0-794f27734401
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b9a57b65-58ec-4fa7-b6b0-794f27734401","subject":"Error contract","status":"open","region":"eu","participants":["qa-86f85bcfd09e","qa-b1dc1341cd0c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.028100165Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-951c4c61-ccd9-4fbb-8f1f-7704c81f361d

--- request headers ---
Accept: application/json
X-Fault-Key: 0ff05a41-b561-4f1d-bff0-f7fcfb7d0dcf
X-Fault: unavailable-once
X-Correlation-Id: qa-951c4c61-ccd9-4fbb-8f1f-7704c81f361d
Content-Type: application/json

--- request body ---
{"handle":"qa-86f85bcfd09e","password":"****"}

--- response: 503 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-951c4c61-ccd9-4fbb-8f1f-7704c81f361d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-951c4c61-ccd9-4fbb-8f1f-7704c81f361d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4d74ba70-2ff9-493e-9f34-1a97c064b23f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d74ba70-2ff9-493e-9f34-1a97c064b23f
Content-Type: application/json

--- request body ---
{"handle":"qa-b1dc1341cd0c","password":"****"}

--- response: 200 in 30 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d74ba70-2ff9-493e-9f34-1a97c064b23f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f7c0a9f-737b-4c78-91bd-d070de1d98ae"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-61d008b9-5e10-4a74-bea1-7246de225aa7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61d008b9-5e10-4a74-bea1-7246de225aa7
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-61d008b9-5e10-4a74-bea1-7246de225aa7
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
correlation: qa-e0a27889-4212-4185-984d-28300ca85c0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0a27889-4212-4185-984d-28300ca85c0d
Content-Type: application/json

--- request body ---
{"handle":"qa-b1dc1341cd0c","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0a27889-4212-4185-984d-28300ca85c0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0a27889-4212-4185-984d-28300ca85c0d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e8cbf58f-f4f8-4b73-b9ba-da19f3ff014b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8cbf58f-f4f8-4b73-b9ba-da19f3ff014b
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e8cbf58f-f4f8-4b73-b9ba-da19f3ff014b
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
correlation: qa-eea87d13-c03b-4835-8666-9187d19dcd96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eea87d13-c03b-4835-8666-9187d19dcd96
Content-Type: application/json

--- request body ---
{"handle":"qa-86f85bcfd09e","password":"****"}

--- response: 401 in 38 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eea87d13-c03b-4835-8666-9187d19dcd96
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eea87d13-c03b-4835-8666-9187d19dcd96"}
```
