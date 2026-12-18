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
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-c24e48cf-32a3-4cfd-b014-aef746d08af8` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-37ca36d8-dfaa-4563-8a7e-98a201e05325` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-3031c739-651c-4a0e-931c-10b6dd564ad2` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-7b65a757-d840-4e1a-9c61-a142fa2de353` |
| 5 | `DELETE /v1/accounts/me` | 503 | 65 | `qa-56e10f83-6b63-46c2-a2c0-8bd606e9bee9` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-90366f9c-b339-44f6-a741-0f406061c765` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-30dbc6fe-0a84-45b0-8289-242cc7aa3d86` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-0c4adafc-f588-4843-b0ae-c1f843d6405d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-44280cf2-bd28-46fb-8dd1-32047baa89b1` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-05ffbee9-da8b-4407-99f4-81c21cf0f58b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c24e48cf-32a3-4cfd-b014-aef746d08af8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c24e48cf-32a3-4cfd-b014-aef746d08af8
Content-Type: application/json

--- request body ---
{"handle":"qa-003d4381b200","displayName":"QA 003d4381b200","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c24e48cf-32a3-4cfd-b014-aef746d08af8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Location: /v1/accounts/qa-003d4381b200
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e43aa73e-c3ec-4640-b913-2ae7988943fa","handle":"qa-003d4381b200","displayName":"QA 003d4381b200","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.452051371Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-37ca36d8-dfaa-4563-8a7e-98a201e05325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37ca36d8-dfaa-4563-8a7e-98a201e05325
Content-Type: application/json

--- request body ---
{"handle":"qa-3b3af2528606","displayName":"QA 3b3af2528606","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-37ca36d8-dfaa-4563-8a7e-98a201e05325
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Location: /v1/accounts/qa-3b3af2528606
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8ce82804-d548-43b1-ba51-f84a275cba65","handle":"qa-3b3af2528606","displayName":"QA 3b3af2528606","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.517361682Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3031c739-651c-4a0e-931c-10b6dd564ad2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3031c739-651c-4a0e-931c-10b6dd564ad2
Content-Type: application/json

--- request body ---
{"handle":"qa-003d4381b200","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-3031c739-651c-4a0e-931c-10b6dd564ad2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e43aa73e-c3ec-4640-b913-2ae7988943fa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7b65a757-d840-4e1a-9c61-a142fa2de353

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b65a757-d840-4e1a-9c61-a142fa2de353
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3b3af2528606","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b65a757-d840-4e1a-9c61-a142fa2de353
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
Location: /v1/conversations/cnv_4418dda1-a50a-46e6-8d85-04ae0251a5d6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4418dda1-a50a-46e6-8d85-04ae0251a5d6","subject":"Error contract","status":"open","region":"eu","participants":["qa-003d4381b200","qa-3b3af2528606"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.611017576Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56e10f83-6b63-46c2-a2c0-8bd606e9bee9

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 58f7fe22-1b2e-4167-b432-c1e20a42bdbf
X-Correlation-Id: qa-56e10f83-6b63-46c2-a2c0-8bd606e9bee9
Content-Type: application/json

--- response: 503 in 65 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56e10f83-6b63-46c2-a2c0-8bd606e9bee9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-56e10f83-6b63-46c2-a2c0-8bd606e9bee9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-90366f9c-b339-44f6-a741-0f406061c765

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90366f9c-b339-44f6-a741-0f406061c765
Content-Type: application/json

--- request body ---
{"handle":"qa-3b3af2528606","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-90366f9c-b339-44f6-a741-0f406061c765
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8ce82804-d548-43b1-ba51-f84a275cba65"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30dbc6fe-0a84-45b0-8289-242cc7aa3d86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30dbc6fe-0a84-45b0-8289-242cc7aa3d86
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30dbc6fe-0a84-45b0-8289-242cc7aa3d86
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
correlation: qa-0c4adafc-f588-4843-b0ae-c1f843d6405d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c4adafc-f588-4843-b0ae-c1f843d6405d
Content-Type: application/json

--- request body ---
{"handle":"qa-3b3af2528606","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c4adafc-f588-4843-b0ae-c1f843d6405d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c4adafc-f588-4843-b0ae-c1f843d6405d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44280cf2-bd28-46fb-8dd1-32047baa89b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44280cf2-bd28-46fb-8dd1-32047baa89b1
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44280cf2-bd28-46fb-8dd1-32047baa89b1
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
correlation: qa-05ffbee9-da8b-4407-99f4-81c21cf0f58b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05ffbee9-da8b-4407-99f4-81c21cf0f58b
Content-Type: application/json

--- request body ---
{"handle":"qa-003d4381b200","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05ffbee9-da8b-4407-99f4-81c21cf0f58b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05ffbee9-da8b-4407-99f4-81c21cf0f58b"}
```
