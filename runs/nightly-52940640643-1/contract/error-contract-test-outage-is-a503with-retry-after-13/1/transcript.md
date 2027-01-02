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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-51509b5f-f9e2-4035-af7c-93f01c4fdd58` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-ce859a4c-38fc-4fa9-a77e-7fb32b737605` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-a41d6505-70ac-4407-8970-cf0871622743` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-cd65ade9-cd3d-4684-bdfa-0ea2a038bdcc` |
| 5 | `GET /v1/credits/balance` | 503 | 29 | `qa-f79eff6a-1c27-49cb-9412-3d46db6a93c1` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-fff539ca-1783-4f90-b592-aef8feee403b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-513a8307-ff27-4bba-be39-298a067cbf96` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-3199b9fd-56ad-4d64-84b6-c3576e71bb0d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-69cfa575-bb8c-49f0-8059-61ec68b073ef` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-5fe8de90-0317-4feb-835c-139c0faadf7e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-51509b5f-f9e2-4035-af7c-93f01c4fdd58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51509b5f-f9e2-4035-af7c-93f01c4fdd58
Content-Type: application/json

--- request body ---
{"handle":"qa-53acf946f360","displayName":"QA 53acf946f360","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-51509b5f-f9e2-4035-af7c-93f01c4fdd58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Location: /v1/accounts/qa-53acf946f360
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9f1ddfe9-b17c-40f2-9952-02c381282a42","handle":"qa-53acf946f360","displayName":"QA 53acf946f360","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.087522410Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ce859a4c-38fc-4fa9-a77e-7fb32b737605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce859a4c-38fc-4fa9-a77e-7fb32b737605
Content-Type: application/json

--- request body ---
{"handle":"qa-e2542b5ed38a","displayName":"QA e2542b5ed38a","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce859a4c-38fc-4fa9-a77e-7fb32b737605
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 7
Location: /v1/accounts/qa-e2542b5ed38a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3d7d92a-0f71-4e6f-b6f5-54e6382a7ae9","handle":"qa-e2542b5ed38a","displayName":"QA e2542b5ed38a","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.123950918Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a41d6505-70ac-4407-8970-cf0871622743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a41d6505-70ac-4407-8970-cf0871622743
Content-Type: application/json

--- request body ---
{"handle":"qa-53acf946f360","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a41d6505-70ac-4407-8970-cf0871622743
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9f1ddfe9-b17c-40f2-9952-02c381282a42"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cd65ade9-cd3d-4684-bdfa-0ea2a038bdcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd65ade9-cd3d-4684-bdfa-0ea2a038bdcc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e2542b5ed38a","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd65ade9-cd3d-4684-bdfa-0ea2a038bdcc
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
Location: /v1/conversations/cnv_a3292252-dc56-4d13-9103-19c8493f278a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a3292252-dc56-4d13-9103-19c8493f278a","subject":"Error contract","status":"open","region":"eu","participants":["qa-53acf946f360","qa-e2542b5ed38a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.196596055Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f79eff6a-1c27-49cb-9412-3d46db6a93c1

--- request headers ---
Accept: application/json
X-Fault-Key: 7b38f79a-5fa2-44e6-936d-ceaa37d63863
X-Fault: unavailable-once
X-Correlation-Id: qa-f79eff6a-1c27-49cb-9412-3d46db6a93c1
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f79eff6a-1c27-49cb-9412-3d46db6a93c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 263

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/balance","correlationId":"qa-f79eff6a-1c27-49cb-9412-3d46db6a93c1"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fff539ca-1783-4f90-b592-aef8feee403b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fff539ca-1783-4f90-b592-aef8feee403b
Content-Type: application/json

--- request body ---
{"handle":"qa-e2542b5ed38a","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fff539ca-1783-4f90-b592-aef8feee403b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3d7d92a-0f71-4e6f-b6f5-54e6382a7ae9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-513a8307-ff27-4bba-be39-298a067cbf96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-513a8307-ff27-4bba-be39-298a067cbf96
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-513a8307-ff27-4bba-be39-298a067cbf96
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
correlation: qa-3199b9fd-56ad-4d64-84b6-c3576e71bb0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3199b9fd-56ad-4d64-84b6-c3576e71bb0d
Content-Type: application/json

--- request body ---
{"handle":"qa-e2542b5ed38a","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3199b9fd-56ad-4d64-84b6-c3576e71bb0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3199b9fd-56ad-4d64-84b6-c3576e71bb0d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69cfa575-bb8c-49f0-8059-61ec68b073ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69cfa575-bb8c-49f0-8059-61ec68b073ef
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69cfa575-bb8c-49f0-8059-61ec68b073ef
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
correlation: qa-5fe8de90-0317-4feb-835c-139c0faadf7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fe8de90-0317-4feb-835c-139c0faadf7e
Content-Type: application/json

--- request body ---
{"handle":"qa-53acf946f360","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fe8de90-0317-4feb-835c-139c0faadf7e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5fe8de90-0317-4feb-835c-139c0faadf7e"}
```
