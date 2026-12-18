# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-8f610632-3e30-4035-94f9-7da54f903e13` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-a9df3bb1-1b63-4ee1-b8b6-135e169c6817` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-e7ebeb3e-83d8-447b-accf-a250928acd59` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-472eed12-9a5b-4f27-ae30-39714e616809` |
| 5 | `POST /v1/accounts` | 503 | 10 | `qa-9a0fad1f-7c6b-4151-8ddf-92e19d79871d` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-790bd4d0-bd47-4134-9846-02843a2b2634` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-f4d8780e-39cb-4697-9dc6-0cde42643804` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-fb95a359-4bb9-4d4d-b379-103be6df7352` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-932f1c8e-7f30-474a-8a1e-d4a35c1ae20d` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-b4e65a65-4fed-4da8-8848-867decfbd887` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8f610632-3e30-4035-94f9-7da54f903e13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f610632-3e30-4035-94f9-7da54f903e13
Content-Type: application/json

--- request body ---
{"handle":"qa-fa5ff5887533","displayName":"QA fa5ff5887533","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f610632-3e30-4035-94f9-7da54f903e13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Location: /v1/accounts/qa-fa5ff5887533
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b198ffe4-064e-40d1-a9dc-f51ce146601e","handle":"qa-fa5ff5887533","displayName":"QA fa5ff5887533","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.609382465Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a9df3bb1-1b63-4ee1-b8b6-135e169c6817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9df3bb1-1b63-4ee1-b8b6-135e169c6817
Content-Type: application/json

--- request body ---
{"handle":"qa-773038f2bb32","displayName":"QA 773038f2bb32","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9df3bb1-1b63-4ee1-b8b6-135e169c6817
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Location: /v1/accounts/qa-773038f2bb32
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5631e54-9060-401c-9605-c7d23acc0c19","handle":"qa-773038f2bb32","displayName":"QA 773038f2bb32","region":"eu","role":"user","createdAt":"2026-12-12T17:00:08.663252805Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e7ebeb3e-83d8-447b-accf-a250928acd59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7ebeb3e-83d8-447b-accf-a250928acd59
Content-Type: application/json

--- request body ---
{"handle":"qa-fa5ff5887533","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7ebeb3e-83d8-447b-accf-a250928acd59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b198ffe4-064e-40d1-a9dc-f51ce146601e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-472eed12-9a5b-4f27-ae30-39714e616809

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-472eed12-9a5b-4f27-ae30-39714e616809
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-773038f2bb32","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-472eed12-9a5b-4f27-ae30-39714e616809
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
Location: /v1/conversations/cnv_179f2c83-cd7e-48a0-baaf-537c44a5d497
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_179f2c83-cd7e-48a0-baaf-537c44a5d497","subject":"Error contract","status":"open","region":"eu","participants":["qa-fa5ff5887533","qa-773038f2bb32"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:08.743657266Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-9a0fad1f-7c6b-4151-8ddf-92e19d79871d

--- request headers ---
Accept: application/json
X-Fault-Key: 2fd9726c-025c-427e-ac37-3b3d02a32d77
X-Fault: unavailable-once
X-Correlation-Id: qa-9a0fad1f-7c6b-4151-8ddf-92e19d79871d
Content-Type: application/json

--- request body ---
{"handle":"qa-799074e1fe96","displayName":"QA 799074e1fe96","password":"****","region":"eu"}

--- response: 503 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a0fad1f-7c6b-4151-8ddf-92e19d79871d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-9a0fad1f-7c6b-4151-8ddf-92e19d79871d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-790bd4d0-bd47-4134-9846-02843a2b2634

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-790bd4d0-bd47-4134-9846-02843a2b2634
Content-Type: application/json

--- request body ---
{"handle":"qa-773038f2bb32","password":"****"}

--- response: 200 in 49 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-790bd4d0-bd47-4134-9846-02843a2b2634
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5631e54-9060-401c-9605-c7d23acc0c19"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4d8780e-39cb-4697-9dc6-0cde42643804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4d8780e-39cb-4697-9dc6-0cde42643804
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4d8780e-39cb-4697-9dc6-0cde42643804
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
correlation: qa-fb95a359-4bb9-4d4d-b379-103be6df7352

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb95a359-4bb9-4d4d-b379-103be6df7352
Content-Type: application/json

--- request body ---
{"handle":"qa-773038f2bb32","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb95a359-4bb9-4d4d-b379-103be6df7352
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fb95a359-4bb9-4d4d-b379-103be6df7352"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-932f1c8e-7f30-474a-8a1e-d4a35c1ae20d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-932f1c8e-7f30-474a-8a1e-d4a35c1ae20d
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-932f1c8e-7f30-474a-8a1e-d4a35c1ae20d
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
correlation: qa-b4e65a65-4fed-4da8-8848-867decfbd887

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4e65a65-4fed-4da8-8848-867decfbd887
Content-Type: application/json

--- request body ---
{"handle":"qa-fa5ff5887533","password":"****"}

--- response: 401 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4e65a65-4fed-4da8-8848-867decfbd887
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b4e65a65-4fed-4da8-8848-867decfbd887"}
```
