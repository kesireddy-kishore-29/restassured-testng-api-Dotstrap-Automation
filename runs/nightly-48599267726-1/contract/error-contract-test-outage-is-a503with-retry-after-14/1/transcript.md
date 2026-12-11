# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-2451a9b4-36e3-4de4-9b3e-e85e6ea47c76` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-b66bf980-a844-4f2c-845e-c5bdc4ca8558` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-4dd36da2-e6bf-4ff6-825f-12ce5b9da4b1` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-3978188e-1c24-49a3-9718-5b0382cf307a` |
| 5 | `GET /v1/credits/ledger` | 503 | 26 | `qa-f45eed30-49b9-4420-8324-f962f64f51c9` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-49be25f7-b4d9-44ff-a0ab-d1e737eaf53a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-91a3d232-7001-49dd-8ef2-741b49c8cb86` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-7a19a9f7-74bd-4289-a725-f32c4ccb076e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-d1f84d0d-f1e9-4ec2-8f2b-4430cf21c1d5` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-6759b77a-98b5-4ad5-a07b-e7a77fd97812` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2451a9b4-36e3-4de4-9b3e-e85e6ea47c76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2451a9b4-36e3-4de4-9b3e-e85e6ea47c76
Content-Type: application/json

--- request body ---
{"handle":"qa-107e9a033877","displayName":"QA 107e9a033877","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2451a9b4-36e3-4de4-9b3e-e85e6ea47c76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 6
Location: /v1/accounts/qa-107e9a033877
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0602f19f-bb64-4c53-bec7-d820b763afef","handle":"qa-107e9a033877","displayName":"QA 107e9a033877","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.563532123Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b66bf980-a844-4f2c-845e-c5bdc4ca8558

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b66bf980-a844-4f2c-845e-c5bdc4ca8558
Content-Type: application/json

--- request body ---
{"handle":"qa-9c474c2868d4","displayName":"QA 9c474c2868d4","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b66bf980-a844-4f2c-845e-c5bdc4ca8558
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
Location: /v1/accounts/qa-9c474c2868d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d6894829-dffd-416c-92c9-dfd2e22aad8b","handle":"qa-9c474c2868d4","displayName":"QA 9c474c2868d4","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.611396348Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4dd36da2-e6bf-4ff6-825f-12ce5b9da4b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dd36da2-e6bf-4ff6-825f-12ce5b9da4b1
Content-Type: application/json

--- request body ---
{"handle":"qa-107e9a033877","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dd36da2-e6bf-4ff6-825f-12ce5b9da4b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0602f19f-bb64-4c53-bec7-d820b763afef"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3978188e-1c24-49a3-9718-5b0382cf307a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3978188e-1c24-49a3-9718-5b0382cf307a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9c474c2868d4","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3978188e-1c24-49a3-9718-5b0382cf307a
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
Location: /v1/conversations/cnv_b673b407-1405-41f5-a3ae-90fb8eb3839d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b673b407-1405-41f5-a3ae-90fb8eb3839d","subject":"Error contract","status":"open","region":"eu","participants":["qa-107e9a033877","qa-9c474c2868d4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.677915450Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f45eed30-49b9-4420-8324-f962f64f51c9

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1f633ead-edf5-4773-b33b-f14c427afa32
X-Correlation-Id: qa-f45eed30-49b9-4420-8324-f962f64f51c9
Content-Type: application/json

--- response: 503 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f45eed30-49b9-4420-8324-f962f64f51c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-f45eed30-49b9-4420-8324-f962f64f51c9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-49be25f7-b4d9-44ff-a0ab-d1e737eaf53a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49be25f7-b4d9-44ff-a0ab-d1e737eaf53a
Content-Type: application/json

--- request body ---
{"handle":"qa-9c474c2868d4","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-49be25f7-b4d9-44ff-a0ab-d1e737eaf53a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d6894829-dffd-416c-92c9-dfd2e22aad8b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-91a3d232-7001-49dd-8ef2-741b49c8cb86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91a3d232-7001-49dd-8ef2-741b49c8cb86
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-91a3d232-7001-49dd-8ef2-741b49c8cb86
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
correlation: qa-7a19a9f7-74bd-4289-a725-f32c4ccb076e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a19a9f7-74bd-4289-a725-f32c4ccb076e
Content-Type: application/json

--- request body ---
{"handle":"qa-9c474c2868d4","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a19a9f7-74bd-4289-a725-f32c4ccb076e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a19a9f7-74bd-4289-a725-f32c4ccb076e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1f84d0d-f1e9-4ec2-8f2b-4430cf21c1d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1f84d0d-f1e9-4ec2-8f2b-4430cf21c1d5
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1f84d0d-f1e9-4ec2-8f2b-4430cf21c1d5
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
correlation: qa-6759b77a-98b5-4ad5-a07b-e7a77fd97812

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6759b77a-98b5-4ad5-a07b-e7a77fd97812
Content-Type: application/json

--- request body ---
{"handle":"qa-107e9a033877","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6759b77a-98b5-4ad5-a07b-e7a77fd97812
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6759b77a-98b5-4ad5-a07b-e7a77fd97812"}
```
