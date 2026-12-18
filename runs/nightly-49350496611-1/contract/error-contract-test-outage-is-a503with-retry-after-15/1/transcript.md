# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-917fdc4e-5afe-45d2-871a-868c97872a52` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-2b0794b5-e558-4453-a711-e953a2d5f05b` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-aa010066-fc5c-4a21-ab2f-bbff44e79247` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-1406eb1b-5479-46fe-839c-8da1d6476d3c` |
| 5 | `POST /v1/credits/purchases` | 503 | 11 | `qa-763ce287-3f8a-42b6-9cf4-c59b6e32a7f0` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-24272422-fd1a-4e1f-b9bd-62b09e00587d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-0b9e6739-6a9f-4fff-abff-ed1db92dc41f` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-7de8af23-3744-4b46-86ed-563db81862cf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-466753a6-37da-4c5d-a68a-d8ec81b77d31` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-ef5bcaca-53a7-4c73-802c-48d5e3c139e3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-917fdc4e-5afe-45d2-871a-868c97872a52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-917fdc4e-5afe-45d2-871a-868c97872a52
Content-Type: application/json

--- request body ---
{"handle":"qa-70d8628aae92","displayName":"QA 70d8628aae92","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-917fdc4e-5afe-45d2-871a-868c97872a52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 8
Location: /v1/accounts/qa-70d8628aae92
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46f357f5-63a5-451c-9657-aa9f75bbe1df","handle":"qa-70d8628aae92","displayName":"QA 70d8628aae92","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.839150125Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2b0794b5-e558-4453-a711-e953a2d5f05b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b0794b5-e558-4453-a711-e953a2d5f05b
Content-Type: application/json

--- request body ---
{"handle":"qa-cd3fa45659ef","displayName":"QA cd3fa45659ef","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b0794b5-e558-4453-a711-e953a2d5f05b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 8
Location: /v1/accounts/qa-cd3fa45659ef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c853756-1631-4717-84b7-0f1d676172aa","handle":"qa-cd3fa45659ef","displayName":"QA cd3fa45659ef","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.878878796Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-aa010066-fc5c-4a21-ab2f-bbff44e79247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa010066-fc5c-4a21-ab2f-bbff44e79247
Content-Type: application/json

--- request body ---
{"handle":"qa-70d8628aae92","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa010066-fc5c-4a21-ab2f-bbff44e79247
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46f357f5-63a5-451c-9657-aa9f75bbe1df"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1406eb1b-5479-46fe-839c-8da1d6476d3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1406eb1b-5479-46fe-839c-8da1d6476d3c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cd3fa45659ef","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1406eb1b-5479-46fe-839c-8da1d6476d3c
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
Location: /v1/conversations/cnv_232eb81e-84ca-49fa-aa5e-4b5271f9dfbd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_232eb81e-84ca-49fa-aa5e-4b5271f9dfbd","subject":"Error contract","status":"open","region":"eu","participants":["qa-70d8628aae92","qa-cd3fa45659ef"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.919138958Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-763ce287-3f8a-42b6-9cf4-c59b6e32a7f0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-af017b979aed4f16ab741956ebb1adb5
X-Fault-Key: 982f4543-b9d1-4491-9f1f-4d406bd1f833
X-Fault: unavailable-once
X-Correlation-Id: qa-763ce287-3f8a-42b6-9cf4-c59b6e32a7f0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-763ce287-3f8a-42b6-9cf4-c59b6e32a7f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-763ce287-3f8a-42b6-9cf4-c59b6e32a7f0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-24272422-fd1a-4e1f-b9bd-62b09e00587d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24272422-fd1a-4e1f-b9bd-62b09e00587d
Content-Type: application/json

--- request body ---
{"handle":"qa-cd3fa45659ef","password":"****"}

--- response: 200 in 37 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-24272422-fd1a-4e1f-b9bd-62b09e00587d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c853756-1631-4717-84b7-0f1d676172aa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b9e6739-6a9f-4fff-abff-ed1db92dc41f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b9e6739-6a9f-4fff-abff-ed1db92dc41f
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b9e6739-6a9f-4fff-abff-ed1db92dc41f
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
correlation: qa-7de8af23-3744-4b46-86ed-563db81862cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7de8af23-3744-4b46-86ed-563db81862cf
Content-Type: application/json

--- request body ---
{"handle":"qa-cd3fa45659ef","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7de8af23-3744-4b46-86ed-563db81862cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7de8af23-3744-4b46-86ed-563db81862cf"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-466753a6-37da-4c5d-a68a-d8ec81b77d31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-466753a6-37da-4c5d-a68a-d8ec81b77d31
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-466753a6-37da-4c5d-a68a-d8ec81b77d31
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
correlation: qa-ef5bcaca-53a7-4c73-802c-48d5e3c139e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef5bcaca-53a7-4c73-802c-48d5e3c139e3
Content-Type: application/json

--- request body ---
{"handle":"qa-70d8628aae92","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef5bcaca-53a7-4c73-802c-48d5e3c139e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef5bcaca-53a7-4c73-802c-48d5e3c139e3"}
```
