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
| 1 | `POST /v1/accounts` | 201 | 489 | `qa-9df1278f-d11d-4cba-9e4d-c82a9f8e42b3` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-9c864cdc-86b0-48b2-94c2-b7b1ee565b6d` |
| 3 | `POST /v1/auth/token` | 200 | 88 | `qa-91162a74-5066-42b8-b42b-ca0d9cb77aa1` |
| 4 | `POST /v1/conversations` | 201 | 77 | `qa-2d516fd0-ad8b-483a-8c01-a6357c995d70` |
| 5 | `POST /v1/auth/token` | 503 | 24 | `qa-f15e21df-7a74-4131-8484-b047eb833596` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-10ce8c07-1b98-4a9b-87ab-0834099a5ee3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-80ca8cc0-170c-4b5c-a274-2a4713bdf778` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-b8865f54-96c6-4b0d-a35f-e702f64e9f22` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-ba761389-71f3-4194-91c7-a0f5b28d3226` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-03ca16a9-90b8-450b-a56d-1e5a06d2ea0f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9df1278f-d11d-4cba-9e4d-c82a9f8e42b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9df1278f-d11d-4cba-9e4d-c82a9f8e42b3
Content-Type: application/json

--- request body ---
{"handle":"qa-8ab680b4029d","displayName":"QA 8ab680b4029d","password":"****","region":"eu"}

--- response: 201 in 489 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9df1278f-d11d-4cba-9e4d-c82a9f8e42b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Location: /v1/accounts/qa-8ab680b4029d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dffc4943-2f77-4e9d-b83a-8c23c4a41429","handle":"qa-8ab680b4029d","displayName":"QA 8ab680b4029d","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.466945948Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9c864cdc-86b0-48b2-94c2-b7b1ee565b6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c864cdc-86b0-48b2-94c2-b7b1ee565b6d
Content-Type: application/json

--- request body ---
{"handle":"qa-0c91e1e42d48","displayName":"QA 0c91e1e42d48","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c864cdc-86b0-48b2-94c2-b7b1ee565b6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Location: /v1/accounts/qa-0c91e1e42d48
X-Served-Region: eu
Content-Length: 181

{"id":"acc_705d0653-523f-4c35-b0e8-91000397f7d3","handle":"qa-0c91e1e42d48","displayName":"QA 0c91e1e42d48","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.910220706Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-91162a74-5066-42b8-b42b-ca0d9cb77aa1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91162a74-5066-42b8-b42b-ca0d9cb77aa1
Content-Type: application/json

--- request body ---
{"handle":"qa-8ab680b4029d","password":"****"}

--- response: 200 in 88 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-91162a74-5066-42b8-b42b-ca0d9cb77aa1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dffc4943-2f77-4e9d-b83a-8c23c4a41429"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2d516fd0-ad8b-483a-8c01-a6357c995d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d516fd0-ad8b-483a-8c01-a6357c995d70
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0c91e1e42d48","subject":"Error contract","message":"Hi"}

--- response: 201 in 77 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d516fd0-ad8b-483a-8c01-a6357c995d70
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
Location: /v1/conversations/cnv_aed06a25-4017-472c-89af-e4281ec653d1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_aed06a25-4017-472c-89af-e4281ec653d1","subject":"Error contract","status":"open","region":"eu","participants":["qa-8ab680b4029d","qa-0c91e1e42d48"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.183650198Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f15e21df-7a74-4131-8484-b047eb833596

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: a82c3ed9-3e7e-443c-a056-9181555b2174
X-Correlation-Id: qa-f15e21df-7a74-4131-8484-b047eb833596
Content-Type: application/json

--- request body ---
{"handle":"qa-8ab680b4029d","password":"****"}

--- response: 503 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f15e21df-7a74-4131-8484-b047eb833596
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-f15e21df-7a74-4131-8484-b047eb833596"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-10ce8c07-1b98-4a9b-87ab-0834099a5ee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10ce8c07-1b98-4a9b-87ab-0834099a5ee3
Content-Type: application/json

--- request body ---
{"handle":"qa-0c91e1e42d48","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-10ce8c07-1b98-4a9b-87ab-0834099a5ee3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_705d0653-523f-4c35-b0e8-91000397f7d3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80ca8cc0-170c-4b5c-a274-2a4713bdf778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80ca8cc0-170c-4b5c-a274-2a4713bdf778
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80ca8cc0-170c-4b5c-a274-2a4713bdf778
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
correlation: qa-b8865f54-96c6-4b0d-a35f-e702f64e9f22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8865f54-96c6-4b0d-a35f-e702f64e9f22
Content-Type: application/json

--- request body ---
{"handle":"qa-0c91e1e42d48","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8865f54-96c6-4b0d-a35f-e702f64e9f22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8865f54-96c6-4b0d-a35f-e702f64e9f22"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ba761389-71f3-4194-91c7-a0f5b28d3226

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba761389-71f3-4194-91c7-a0f5b28d3226
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ba761389-71f3-4194-91c7-a0f5b28d3226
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
correlation: qa-03ca16a9-90b8-450b-a56d-1e5a06d2ea0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03ca16a9-90b8-450b-a56d-1e5a06d2ea0f
Content-Type: application/json

--- request body ---
{"handle":"qa-8ab680b4029d","password":"****"}

--- response: 401 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03ca16a9-90b8-450b-a56d-1e5a06d2ea0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 519
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03ca16a9-90b8-450b-a56d-1e5a06d2ea0f"}
```
