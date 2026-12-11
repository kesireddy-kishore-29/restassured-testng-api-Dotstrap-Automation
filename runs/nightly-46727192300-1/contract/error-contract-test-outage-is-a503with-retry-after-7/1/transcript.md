# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 44 | `qa-f7f1ca1f-21ac-418c-bb58-364d3dbc9754` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-0d9b2939-da75-48d8-9bed-9164a0f0c3b2` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-a1879209-43fd-412c-ba0a-c01779a23160` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-091c048b-8e6f-457e-810d-361b9bac4d5d` |
| 5 | `GET /v1/conversations` | 503 | 39 | `qa-e24a2d65-7752-41f5-b217-ab5c22990737` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-93573e87-cd94-45c3-bfde-a227c832efae` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-20c4ef83-c378-4856-bcbc-42ef127c0529` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-6181346b-5f15-40d2-8754-fc0d35deea51` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-23de6ded-f2ab-48f7-a1da-cf6dc8d46420` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-7d882a4c-d6c6-461f-b34d-b070c69f81a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f7f1ca1f-21ac-418c-bb58-364d3dbc9754

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7f1ca1f-21ac-418c-bb58-364d3dbc9754
Content-Type: application/json

--- request body ---
{"handle":"qa-b21c44926a33","displayName":"QA b21c44926a33","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7f1ca1f-21ac-418c-bb58-364d3dbc9754
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 7
Location: /v1/accounts/qa-b21c44926a33
X-Served-Region: eu
Content-Length: 181

{"id":"acc_78ff23ce-ac97-4303-860b-4a6ead5d3a83","handle":"qa-b21c44926a33","displayName":"QA b21c44926a33","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.895088230Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0d9b2939-da75-48d8-9bed-9164a0f0c3b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d9b2939-da75-48d8-9bed-9164a0f0c3b2
Content-Type: application/json

--- request body ---
{"handle":"qa-62d43238569f","displayName":"QA 62d43238569f","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d9b2939-da75-48d8-9bed-9164a0f0c3b2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 7
Location: /v1/accounts/qa-62d43238569f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_91a3fdbc-4197-4bc3-bd8f-a7ef746a0e84","handle":"qa-62d43238569f","displayName":"QA 62d43238569f","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.956531842Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a1879209-43fd-412c-ba0a-c01779a23160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1879209-43fd-412c-ba0a-c01779a23160
Content-Type: application/json

--- request body ---
{"handle":"qa-b21c44926a33","password":"****"}

--- response: 200 in 52 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1879209-43fd-412c-ba0a-c01779a23160
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_78ff23ce-ac97-4303-860b-4a6ead5d3a83"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-091c048b-8e6f-457e-810d-361b9bac4d5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-091c048b-8e6f-457e-810d-361b9bac4d5d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-62d43238569f","subject":"Error contract","message":"Hi"}

--- response: 201 in 41 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-091c048b-8e6f-457e-810d-361b9bac4d5d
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
Location: /v1/conversations/cnv_4e924c42-ecda-4e73-b762-ae51950af9bc
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4e924c42-ecda-4e73-b762-ae51950af9bc","subject":"Error contract","status":"open","region":"eu","participants":["qa-b21c44926a33","qa-62d43238569f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.070947525Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-e24a2d65-7752-41f5-b217-ab5c22990737

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: a6c59204-7275-4c28-a167-888eb08be852
X-Correlation-Id: qa-e24a2d65-7752-41f5-b217-ab5c22990737
Content-Type: application/json

--- response: 503 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e24a2d65-7752-41f5-b217-ab5c22990737
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-e24a2d65-7752-41f5-b217-ab5c22990737"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-93573e87-cd94-45c3-bfde-a227c832efae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93573e87-cd94-45c3-bfde-a227c832efae
Content-Type: application/json

--- request body ---
{"handle":"qa-62d43238569f","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-93573e87-cd94-45c3-bfde-a227c832efae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_91a3fdbc-4197-4bc3-bd8f-a7ef746a0e84"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20c4ef83-c378-4856-bcbc-42ef127c0529

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20c4ef83-c378-4856-bcbc-42ef127c0529
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20c4ef83-c378-4856-bcbc-42ef127c0529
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
correlation: qa-6181346b-5f15-40d2-8754-fc0d35deea51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6181346b-5f15-40d2-8754-fc0d35deea51
Content-Type: application/json

--- request body ---
{"handle":"qa-62d43238569f","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6181346b-5f15-40d2-8754-fc0d35deea51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6181346b-5f15-40d2-8754-fc0d35deea51"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23de6ded-f2ab-48f7-a1da-cf6dc8d46420

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23de6ded-f2ab-48f7-a1da-cf6dc8d46420
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23de6ded-f2ab-48f7-a1da-cf6dc8d46420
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
correlation: qa-7d882a4c-d6c6-461f-b34d-b070c69f81a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d882a4c-d6c6-461f-b34d-b070c69f81a6
Content-Type: application/json

--- request body ---
{"handle":"qa-b21c44926a33","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d882a4c-d6c6-461f-b34d-b070c69f81a6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d882a4c-d6c6-461f-b34d-b070c69f81a6"}
```
