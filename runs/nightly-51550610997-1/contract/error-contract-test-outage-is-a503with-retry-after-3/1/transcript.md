# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 453 | `qa-d600081a-291f-4a54-9735-84229718a9ff` |
| 2 | `POST /v1/accounts` | 201 | 56 | `qa-2519da2b-8c5e-4b2d-823f-bfe842435f51` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-299506fc-a4e5-411a-a1fa-c71eccc795d3` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-996b6f00-451d-4807-b895-cb40ee7618d0` |
| 5 | `PATCH /v1/accounts/me` | 503 | 31 | `qa-8e47095b-a6cb-44db-ae69-f97244d2af22` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-e2cbee79-71e5-4af1-9c77-2021555caccc` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-0b122b6c-aded-407d-a599-a833851ac5b4` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-dabde3b0-48b4-4258-8741-52bfea00d759` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-da565ca8-73df-4498-a849-2cdc9cbbf41c` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-94709993-6a2f-418b-82f5-7a9602ec5647` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d600081a-291f-4a54-9735-84229718a9ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d600081a-291f-4a54-9735-84229718a9ff
Content-Type: application/json

--- request body ---
{"handle":"qa-25ae60da3e18","displayName":"QA 25ae60da3e18","password":"****","region":"eu"}

--- response: 201 in 453 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-d600081a-291f-4a54-9735-84229718a9ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-25ae60da3e18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8c9b7b9b-a665-42bc-8a83-c27398496f84","handle":"qa-25ae60da3e18","displayName":"QA 25ae60da3e18","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.400097125Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2519da2b-8c5e-4b2d-823f-bfe842435f51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2519da2b-8c5e-4b2d-823f-bfe842435f51
Content-Type: application/json

--- request body ---
{"handle":"qa-4cb0edd3c909","displayName":"QA 4cb0edd3c909","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2519da2b-8c5e-4b2d-823f-bfe842435f51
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
Location: /v1/accounts/qa-4cb0edd3c909
X-Served-Region: eu
Content-Length: 181

{"id":"acc_abc878c3-8a26-463d-8826-330e0c8b21c4","handle":"qa-4cb0edd3c909","displayName":"QA 4cb0edd3c909","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.898545092Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-299506fc-a4e5-411a-a1fa-c71eccc795d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-299506fc-a4e5-411a-a1fa-c71eccc795d3
Content-Type: application/json

--- request body ---
{"handle":"qa-25ae60da3e18","password":"****"}

--- response: 200 in 50 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-299506fc-a4e5-411a-a1fa-c71eccc795d3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8c9b7b9b-a665-42bc-8a83-c27398496f84"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-996b6f00-451d-4807-b895-cb40ee7618d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-996b6f00-451d-4807-b895-cb40ee7618d0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4cb0edd3c909","subject":"Error contract","message":"Hi"}

--- response: 201 in 70 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-996b6f00-451d-4807-b895-cb40ee7618d0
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
Location: /v1/conversations/cnv_ad65e06f-6918-4f2a-ab24-ac32c16cefbe
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ad65e06f-6918-4f2a-ab24-ac32c16cefbe","subject":"Error contract","status":"open","region":"eu","participants":["qa-25ae60da3e18","qa-4cb0edd3c909"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.094568526Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-8e47095b-a6cb-44db-ae69-f97244d2af22

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d7d20906-4a89-4ea9-95f7-d0f6e66a4f2b
X-Correlation-Id: qa-8e47095b-a6cb-44db-ae69-f97244d2af22
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e47095b-a6cb-44db-ae69-f97244d2af22
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-8e47095b-a6cb-44db-ae69-f97244d2af22"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e2cbee79-71e5-4af1-9c77-2021555caccc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2cbee79-71e5-4af1-9c77-2021555caccc
Content-Type: application/json

--- request body ---
{"handle":"qa-4cb0edd3c909","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2cbee79-71e5-4af1-9c77-2021555caccc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abc878c3-8a26-463d-8826-330e0c8b21c4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b122b6c-aded-407d-a599-a833851ac5b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b122b6c-aded-407d-a599-a833851ac5b4
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b122b6c-aded-407d-a599-a833851ac5b4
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
correlation: qa-dabde3b0-48b4-4258-8741-52bfea00d759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dabde3b0-48b4-4258-8741-52bfea00d759
Content-Type: application/json

--- request body ---
{"handle":"qa-4cb0edd3c909","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dabde3b0-48b4-4258-8741-52bfea00d759
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dabde3b0-48b4-4258-8741-52bfea00d759"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da565ca8-73df-4498-a849-2cdc9cbbf41c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da565ca8-73df-4498-a849-2cdc9cbbf41c
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da565ca8-73df-4498-a849-2cdc9cbbf41c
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
correlation: qa-94709993-6a2f-418b-82f5-7a9602ec5647

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94709993-6a2f-418b-82f5-7a9602ec5647
Content-Type: application/json

--- request body ---
{"handle":"qa-25ae60da3e18","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94709993-6a2f-418b-82f5-7a9602ec5647
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94709993-6a2f-418b-82f5-7a9602ec5647"}
```
