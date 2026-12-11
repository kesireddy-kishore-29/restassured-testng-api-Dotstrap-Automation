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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-78dd4651-5c8b-475d-8797-64e624647acb` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-4144c2e8-0ee3-4deb-af21-ff0ef3bfb7e6` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-f8135883-0cf1-45e5-a9c4-1d203fabde46` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-0db4b9a8-4530-43fc-aaf5-808609dce56f` |
| 5 | `GET /v1/credits/balance` | 503 | 9 | `qa-f978c720-f474-4f66-9acd-0920ccc9c7ab` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-8b63fb42-51d5-4208-9cac-8427c681dac2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 50 | `qa-50f86232-44ac-4737-bc4d-a4a2174ce431` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-729e5442-7829-482f-9dde-303042614156` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-46f7be83-76d5-4368-92a8-ea90c09586ad` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-b62b2039-f209-4b00-9cce-f90962a41100` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-78dd4651-5c8b-475d-8797-64e624647acb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78dd4651-5c8b-475d-8797-64e624647acb
Content-Type: application/json

--- request body ---
{"handle":"qa-262d9d087648","displayName":"QA 262d9d087648","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-78dd4651-5c8b-475d-8797-64e624647acb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Location: /v1/accounts/qa-262d9d087648
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d40a76e8-87c3-45ea-acea-31eab23d163c","handle":"qa-262d9d087648","displayName":"QA 262d9d087648","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.909675462Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4144c2e8-0ee3-4deb-af21-ff0ef3bfb7e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4144c2e8-0ee3-4deb-af21-ff0ef3bfb7e6
Content-Type: application/json

--- request body ---
{"handle":"qa-64fba67c0409","displayName":"QA 64fba67c0409","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4144c2e8-0ee3-4deb-af21-ff0ef3bfb7e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Location: /v1/accounts/qa-64fba67c0409
X-Served-Region: eu
Content-Length: 181

{"id":"acc_476fecdd-b7f8-4569-b485-da1511743ae0","handle":"qa-64fba67c0409","displayName":"QA 64fba67c0409","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.948711870Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f8135883-0cf1-45e5-a9c4-1d203fabde46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8135883-0cf1-45e5-a9c4-1d203fabde46
Content-Type: application/json

--- request body ---
{"handle":"qa-262d9d087648","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8135883-0cf1-45e5-a9c4-1d203fabde46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d40a76e8-87c3-45ea-acea-31eab23d163c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0db4b9a8-4530-43fc-aaf5-808609dce56f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0db4b9a8-4530-43fc-aaf5-808609dce56f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-64fba67c0409","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0db4b9a8-4530-43fc-aaf5-808609dce56f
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
Location: /v1/conversations/cnv_6b2e44b9-837e-4231-8983-6fdd50d019c7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6b2e44b9-837e-4231-8983-6fdd50d019c7","subject":"Error contract","status":"open","region":"eu","participants":["qa-262d9d087648","qa-64fba67c0409"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.015939103Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f978c720-f474-4f66-9acd-0920ccc9c7ab

--- request headers ---
Accept: application/json
X-Fault-Key: aa9b31dc-2401-48ed-88c5-8163a6c1250c
X-Fault: unavailable-once
X-Correlation-Id: qa-f978c720-f474-4f66-9acd-0920ccc9c7ab
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f978c720-f474-4f66-9acd-0920ccc9c7ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-f978c720-f474-4f66-9acd-0920ccc9c7ab"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8b63fb42-51d5-4208-9cac-8427c681dac2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b63fb42-51d5-4208-9cac-8427c681dac2
Content-Type: application/json

--- request body ---
{"handle":"qa-64fba67c0409","password":"****"}

--- response: 200 in 51 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b63fb42-51d5-4208-9cac-8427c681dac2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_476fecdd-b7f8-4569-b485-da1511743ae0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50f86232-44ac-4737-bc4d-a4a2174ce431

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50f86232-44ac-4737-bc4d-a4a2174ce431
Content-Type: application/json

--- response: 204 in 50 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50f86232-44ac-4737-bc4d-a4a2174ce431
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
correlation: qa-729e5442-7829-482f-9dde-303042614156

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-729e5442-7829-482f-9dde-303042614156
Content-Type: application/json

--- request body ---
{"handle":"qa-64fba67c0409","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-729e5442-7829-482f-9dde-303042614156
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-729e5442-7829-482f-9dde-303042614156"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46f7be83-76d5-4368-92a8-ea90c09586ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46f7be83-76d5-4368-92a8-ea90c09586ad
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46f7be83-76d5-4368-92a8-ea90c09586ad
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
correlation: qa-b62b2039-f209-4b00-9cce-f90962a41100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b62b2039-f209-4b00-9cce-f90962a41100
Content-Type: application/json

--- request body ---
{"handle":"qa-262d9d087648","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b62b2039-f209-4b00-9cce-f90962a41100
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b62b2039-f209-4b00-9cce-f90962a41100"}
```
